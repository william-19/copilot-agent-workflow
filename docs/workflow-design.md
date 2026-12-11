# Spec-Driven Agent Loop with Copilot SDK — Workflow Design

_Last updated: 2026-12-11_

## Overview

A Java orchestrator built on the Copilot SDK (now Microsoft Copilot SDK) turns source material into a merged, CI-green change through six stages, with humans approving only the spec and the final PR.

1. **Ingest** — pull requirements from the knowledge base (Jira, Confluence, standards and policy documents, emails, existing code) into a normalised, searchable store.
2. **Spec** — a Spec agent distils the material into `spec.md` with numbered, testable acceptance criteria. **Human gate 1.**
3. **Plan** — a Planner agent breaks the spec into small tasks in `tasks.json`, each mapped to acceptance-criteria IDs.
4. **Build loop** — a Builder agent implements one task per fresh session; a deterministic verifier (compile, tests, lint, AC coverage) decides pass or retry.
5. **Verify** — a read-only Reviewer agent checks the full diff against the spec and returns pass or a list of gaps.
6. **CI/CD loop** — the orchestrator triggers the pipeline, polls the result, and on failure hands the logs to a Fixer agent, then re-runs. **Human gate 2:** PR review and merge.

**Core principle:** agents propose, code decides. Every pass/fail decision is made by the orchestrator using tool results (exit codes, test reports, pipeline status), never by asking a model whether it is done.

**Out of scope for v1:** auto-merge, production deploys, and write access to any database.

## Architecture

```mermaid
flowchart TD
    SRC[Sources<br/>Jira, Confluence, standards, notes] -->|ingest job| KB[1 · Knowledge base<br/>Normalised Markdown + kb_search tool]
    KB --> SPEC[2 · Spec agent<br/>Writes spec.md with Given/When/Then ACs]
    SPEC --> G1{{Human gate 1<br/>Approve the spec; specs/ is frozen}}
    G1 --> PLAN[3 · Planner<br/>tasks.json, each task mapped to ACs]
    PLAN --> BUILD[4 · Builder<br/>One fresh session per task, own branch]
    BUILD -->|each attempt| VER[Verifier, no LLM<br/>Compile, tests, lint, AC coverage]
    VER -->|fail: retry| BUILD
    BUILD -->|all tasks pass| REV[5 · Reviewer, read-only<br/>Checks the diff against every AC]
    REV -->|changes requested| BUILD
    REV -->|verdict: pass| CI[6 · CI pipeline<br/>Orchestrator triggers and polls the run]
    CI -->|failed run| FIX[Fixer agent<br/>Fixes from the trimmed CI log]
    FIX -->|fixed: re-run| CI
    CI -->|pipeline green| G2{{Human gate 2<br/>Review and merge the PR}}
    VER -->|retry limit hit| ESC[Escalate: BLOCKED<br/>Human gets a summary of what was tried]
    FIX -->|limit or env issue| ESC
```

The main column is the happy path. The side boxes are the loops: the verifier and fixer retry with error output, the reviewer sends findings back to the builder, and any loop that hits its limit escalates to a human.

## Stage 1 — Knowledge base ingestion

The knowledge base is a plain, versioned folder of normalised Markdown plus a search tool, so every spec can cite exactly which source line a requirement came from.

| Source | How it's pulled | Normalised to |
| --- | --- | --- |
| Jira / ticketing | API or MCP server, by epic or label | `kb/tickets/<id>.md` with fields, comments, links |
| Confluence / wiki | API or MCP export | `kb/wiki/<page>.md` |
| Standards, policy and spec PDFs | PDF-to-text job | `kb/docs/<doc>.md` with section numbers kept |
| Emails / meeting notes | Manual drop or mailbox export | `kb/notes/<date>-<topic>.md` |
| Existing code and schemas | Read directly from the repo | Not copied; searched in place |

**Rules**

- Each file keeps front matter: `source`, `url`, `fetched_at`, `owner`. The Spec agent must cite these.
- Ingestion is a deterministic job (no LLM) that runs on a schedule or on demand. The LLM only reads the result.
- Expose it to agents as two custom tools: `kb_search(query)` returning ranked snippets with file and line, and `kb_read(path)`. Start with keyword or BM25 search; add embeddings only if recall is poor.
- Anything classified as confidential or client data stays out of the KB unless your approved model setup permits it.

### Deciding which requirements matter

Importance is decided by scoring each requirement against explicit signals in code, not by asking the LLM what feels important. The LLM only extracts the requirements and tags them; a formula ranks them; a human confirms the top of the list at gate 1.

**Pipeline**

1. **Tag at ingestion (no LLM):** every KB file gets `tier`, `status`, `owner`, `published_at`, `effective_date` and `supersedes` in its front matter.
2. **Extract claims (LLM):** an Extractor agent splits each file into atomic requirement claims in `kb/requirements.jsonl`. Each claim has text, a citation (file and line), the entities it touches (field, table, report, class), and its normative strength: `must`, `should`, `may` or `info`.
3. **Cluster and detect conflicts (code):** group claims that touch the same entity. Flag a conflict when claims in one group give different values, such as two formats for one field.
4. **Score (code):** add up weighted signals from the table below. Weights live in a config file, not in a prompt.
5. **Resolve conflicts by rule:** the higher tier wins; within the same tier, the newer effective date wins; anything still tied goes to *Open questions*.
6. **Classify:** MUST (high score, or any tier-1 `must`), SHOULD, or CONTEXT. The Spec agent turns MUST and SHOULD into REQs and uses CONTEXT only as background.
7. **Human triage at gate 1:** the spec review shows the ranked register. Every human override (promote, demote, drop) is logged, and you tune the weights from those overrides over time.

| Signal | How it is measured | Higher weight when |
| --- | --- | --- |
| Source authority | Tier from the source type | Tier 1 external standard or binding policy, then 2 signed-off BRD or Jira, then 3 design docs, then 4 notes and email |
| Normative language | Extractor's strength tag | must / shall / required |
| Status | Jira status, document approval | Approved, in a fix version |
| Recency and supersession | `effective_date`, `supersedes` | Newest version still in force; superseded claims score zero |
| Who said it | `owner` mapped to a role list | Product owner, business sponsor or domain owner |
| Corroboration | Number of independent sources in the cluster | Stated in 2 or more sources |
| Business impact | Entities matched to a critical-entity list | Touches critical outputs, deadlines or external interfaces |
| Code linkage | Entities that resolve to real tables or classes | Maps to existing code, so it is actionable now |

**Two extra controls**

- **Anchor sources:** for each feature, a human can pin one or two documents (for example an external standard or the signed-off requirements document) as authoritative. Claims from them are always MUST, and nothing may contradict them silently.
- **Requirements register:** `specs/<feature>/register.md` lists ID, claim, sources, tier, score, class and conflicts. Gate 1 approves the spec and its register together, so you can always trace a line of code back to the source that justified it.

## Stage 2 — Spec agent

The Spec agent reads the knowledge base and the codebase, then writes one `specs/<feature>/spec.md` whose acceptance criteria are concrete enough to become tests; a human approves it before any code is written.

**Permissions:** read-only on the repo and KB; write only to `specs/<feature>/`.

**Spec template**

```markdown
# <Feature name>
## Context        - why, with KB citations [kb/docs/x.md#3.2]
## Requirements   - REQ-1, REQ-2 ... each cites its source
## Acceptance criteria
- AC-1: Given <input>, when <action>, then <exact expected output>
- AC-2: ...
## Constraints    - performance, DB, libraries, coding standards
## Out of scope
## Open questions - anything the sources contradict or leave out
```

**Rules**

- Every REQ cites at least one KB file; an uncited requirement is rejected by a validator tool.
- Every AC is written as Given / When / Then with concrete values, so the Builder can turn it into a test.
- Conflicting or missing information goes to *Open questions*, never guessed. If that section is non-empty, the orchestrator stops and asks a human.
- **Human gate 1:** the spec is opened as a PR or review item. Approval changes its status to `approved` and freezes `specs/` for later agents (enforced by a hook).

### Gate 1 review: where people read and approve the spec

The spec lives in the repo and is reviewed in a GitHub PR. Jira is the front door for reviewers who don't work in GitHub. The orchestrator moves on only when both say approved.

1. **Jira ticket:** the orchestrator opens "Spec review: \<feature>", assigned to the approvers, with a summary and a link to the spec PR. For non-GitHub reviewers, it also copies the rendered `spec.md` into the ticket (or a Confluence page) each time the spec changes. This copy is read-only; the repo stays the single source of truth.
2. **Spec PR on GitHub:** reviewers open *Files changed*, where `spec.md` and `register.md` render as formatted pages (rich diff), and comment on individual lines.
3. **Revise:** the Spec agent reads the PR comments, updates the spec, and pushes to the same PR.
4. **Approve:** the PR is approved and merged, and the Jira ticket moves to *Approved*. The orchestrator detects both, by webhook or polling, and starts Stage 3.

Only named people can approve: use GitHub CODEOWNERS on `specs/` and Jira workflow permissions on the *Approved* transition.

**When to build a custom review site instead:** only if reviewers need to work interactively with the ranked register, such as re-ranking requirements, resolving conflicts side by side, or jumping to the source line. Keep it thin: it reads `register.md` and `state.json` and writes approvals back to the repo.

### Two PRs per change

| PR | Branch | Contains | Approval means |
| --- | --- | --- | --- |
| Spec PR | `agent/<feature>/spec` | `specs/<feature>/` only | Gate 1: the spec is approved and frozen on `main` |
| Code PR | `agent/<feature>` | `src/`, `test/`; links to the merged spec | Gate 2: the code is approved and merged |

Splitting them gives each approval a single, dated meaning, keeps a fixed baseline for the Builder and Reviewer, and lets a business owner approve the spec without reviewing code. If the spec must change mid-build, the orchestrator pauses and opens a small follow-up spec PR.

### `specs/` as the change log

Each change gets its own dated folder, merged through its spec PR. Over time `specs/` becomes a permanent record of what was asked for, which sources justified it, and who approved it.

```
specs/
  2026-11-order-export-new-field/
    spec.md  register.md  tasks.json  review.json
  2026-12-order-export-new-field-amendment/
    spec.md  ...   # references the earlier folder
```

- **Never edit a merged spec.** A later change gets a new folder that references the earlier one, like an ADR.
- **Name folders by date or Jira key**, so they sort in order and match tickets.
- **Trace every line of code:** code PR, then spec folder, then register, then source document.
- **Current behaviour:** a separate living `docs/current/` page, updated in each code PR, describes how the system works today. `specs/` is the history; `docs/current/` is the present.

## Stage 3 — Plan

A Planner agent turns the approved spec into `tasks.json`: small, ordered tasks that each cover named acceptance criteria and can be checked on their own.

```json
{
  "feature": "order-export-new-field",
  "tasks": [
    {
      "id": "T1",
      "title": "Add field X mapping to export DTO",
      "covers": ["AC-1", "AC-2"],
      "files_hint": ["src/main/java/.../ExportMapper.java"],
      "depends_on": [],
      "verify": ["mvn -q -pl export-core test -Dtest=ExportMapperTest"],
      "status": "todo",
      "attempts": 0
    }
  ]
}
```

- Permissions: read-only, except it may write `tasks.json` and `plan.md`.
- A validator checks that every AC in the spec is covered by at least one task, and that there are no dependency cycles.
- Target size: one task is about one class or one test file, completable in a single session.
- `tasks.json` is the loop's memory. The orchestrator updates `status` and `attempts`; agents never edit it directly.

## Stage 4 — Build-and-test loop

Each task gets a fresh Builder session on its own branch. The orchestrator runs the verifier after every attempt and feeds only the failure output back, up to a fixed retry limit.

**Per-task flow**

1. Create or checkout a worktree on branch `agent/<feature>/<task-id>`.
2. Start a new SDK session with the Builder role, the spec, this task, and the last failure (if any).
3. The Builder writes tests for the task's ACs first, then the code.
4. The orchestrator runs the verifier, outside the agent:
   - compile: `mvn -q compile`
   - the task's `verify` commands, plus the module's full unit tests
   - static checks: Checkstyle, SpotBugs, or whatever the repo already uses
   - AC coverage: each AC ID in `covers` appears in a test name or `@DisplayName`
5. Pass: commit, set `status=done`, go to the next task. Fail: increment `attempts` and retry with the trimmed error output.
6. If `attempts` reaches 3, or the token budget for the task is used up: set `status=blocked` and escalate.

**Why a fresh session per task:** long sessions drift and fill up with stale context. State lives in git and `tasks.json`, not in the conversation.

**Feedback hygiene:** send the first failing test with its assertion message and stack trace trimmed to project frames, not 5,000 lines of Maven log.

**Builder permissions:** write only under `src/` and `test/`. No edits to `specs/`, `tasks.json`, CI config or build files unless the task explicitly allows it. Shell is limited to an allowlist (`mvn`, `git status`, `git diff`).

## Stage 5 — Read-only Reviewer agent

Once all tasks pass, a separate Reviewer session with no write tools compares the full feature diff against the spec and returns a structured verdict that the orchestrator acts on.

**Inputs:** `spec.md`, `git diff main...agent/<feature>`, the test report, and KB access for checking citations.

**Enforced read-only:** register only read tools (`read_file`, `kb_search`, `git_diff`, `run_tests_readonly`). Add a pre-tool-use hook that denies any write, edit or shell call, even if a built-in tool tries one.

**Output contract** (JSON, validated by the orchestrator):

```json
{
  "verdict": "pass | changes_requested",
  "ac_results": [{"ac": "AC-1", "status": "met", "evidence": "ExportMapperTest#ac1_..."}],
  "findings": [{"severity": "high", "file": "...", "line": 42, "issue": "...", "ac": "AC-2"}]
}
```

**Checklist in its system prompt:** every AC met, with evidence that points to a test · no behaviour outside the spec · null handling, timezone and date handling, rounding · SQL injection and hard-coded credentials · logging of sensitive fields.

**Acting on the verdict:** each high or medium finding becomes a new task in `tasks.json`, which goes back to Stage 4. Allow at most 2 review rounds, then escalate. Low findings are listed in the PR description.

## Stage 6 — CI/CD loop

The orchestrator, not an agent, pushes the branch, triggers the pipeline and polls it; only when a run fails does it classify the failure and hand the logs to a Fixer agent, then re-run, up to 3 times.

**Steps**

1. Push `agent/<feature>` and open a draft PR.
2. Trigger the pipeline (GitHub Actions or Jenkins, per the repo's `.agent/ci.yaml`) and store the `run_id`.
3. Poll status every 60 s with a timeout of about 45 min. Use a webhook later if available.
4. On success: mark the PR ready for review and notify the channel. **Human gate 2.**
5. On failure: download the logs of the failed job or step, then classify the failure:

| Class | Example signal | Action |
| --- | --- | --- |
| Code / test | Compile error, assertion failure | Fixer agent with the trimmed log, then back to the verifier, then re-push |
| Lint / quality gate | Checkstyle, Sonar threshold | Fixer agent, style-only change |
| Flaky / infra | Timeout, network, runner lost, known flaky test | Re-run once without changes; if it fails again, escalate |
| Environment / config | Missing secret, DB unreachable, dependency repo down | Escalate immediately; the agent must not touch it |
| Security scan | Vulnerable dependency, secret detected | Escalate; human decides |

**Fixer agent:** same permissions as the Builder, plus the failure log as input. Its fix must pass the local verifier before the orchestrator re-pushes. It may not edit pipeline files, disable tests, add `@Ignore`, or lower quality thresholds; a diff guard rejects such changes automatically.

**Stop conditions:** 3 CI fix attempts, the same failure signature twice in a row, or the total budget used up. Any of these: label the PR `agent-blocked` and post a summary of what was tried.

**One interface, two CI adapters.** Each repo declares its CI in `.agent/ci.yaml` (`provider: github-actions` or `provider: jenkins`, plus the workflow or job name). The orchestrator calls a `CiProvider` interface with `trigger`, `status`, `failedLogs` and `rerun`. The agents only ever see the same four tools, whichever CI is behind them.

| Operation | GitHub Actions adapter | Jenkins adapter |
| --- | --- | --- |
| Trigger | Push the branch, or `workflow_dispatch` for the named workflow | `buildWithParameters` on the job, passing the branch |
| Get the run ID | Look up the latest workflow run for the head commit SHA | Follow the queue item until it gets a build number |
| Status | Poll the run's `status` and `conclusion` | Poll the build's `/api/json` for `building` and `result` |
| Failure logs | Download the failed job's logs | `consoleText`, cut to the failed stage |
| Re-run | Re-run the failed jobs | Rebuild with the same parameters |

Keep each adapter's credentials separate: a GitHub token scoped to the target repos, and a Jenkins API token for a service user that can only build agent branches.

## Guardrails, permissions and escalation

Each agent gets the smallest tool set its stage needs, enforced by SDK permission hooks rather than by prompt wording, and every loop has a hard stop that hands control to a human.

| Agent | Can read | Can write | Shell | Hard stop |
| --- | --- | --- | --- | --- |
| Spec | KB, repo | `specs/<feature>/` | None | Open questions present |
| Planner | Spec, repo | `tasks.json`, `plan.md` | None | Validator fails twice |
| Builder | Spec, task, repo | `src/`, `test/` | `mvn`, `git status/diff` | 3 attempts per task |
| Reviewer | Spec, diff, tests, KB | Nothing | Read-only test run | 2 review rounds |
| Fixer | Spec, CI log, repo | `src/`, `test/` | `mvn`, `git status/diff` | 3 CI attempts or same failure twice |

**Run states** (stored in `runs/<feature>/state.json`): `INGESTED → SPEC_DRAFT → SPEC_APPROVED → PLANNED → BUILDING → REVIEWING → CI_RUNNING → READY_FOR_REVIEW → MERGED`, with `BLOCKED` reachable from any state. The orchestrator can resume from any state after a crash.

**Global guardrails**

- Budget per run: maximum tokens or AI credits, and maximum wall-clock time. If either is exceeded, the run goes to `BLOCKED`.
- Diff guards, run before every commit: no changes to `specs/`, CI files, `pom.xml` dependencies, or test-skip annotations unless the task allows them.
- No production credentials in the agent environment. DB tools point at dev or test schemas and are read-only.
- Every tool call and its result is logged via SDK events and OpenTelemetry. That log is your audit trail.
- Model and provider choice (Copilot-hosted or BYOK) must be approved by your organisation's AI governance before any internal code or data is sent.

## Implementation: layout, SDK mapping, orchestrator

Build the orchestrator as a small Java service using the SDK's Java package. Each stage is a class that opens its own session with its own role, tools and hooks.

**Runtime (decided):** the orchestrator runs on a server, using a Copilot subscription for the model. On a server there is no interactive login, so authenticate the SDK with a token, either an environment token or a GitHub App, both of which the SDK supports. Agent usage then counts against that Copilot seat. Check whether a personal seat may back a shared service, or whether it needs a dedicated service account or organisation seat.

**Repo layout**

```
agent-orchestrator/
  src/main/java/.../orchestrator/
    Orchestrator.java          # state machine + resume
    stages/ SpecStage, PlanStage, BuildStage, ReviewStage, CiStage
    tools/  KbSearchTool, RunTestsTool, GitDiffTool, CiTriggerTool, CiStatusTool, CiLogTool
    hooks/  PathGuardHook, ShellAllowlistHook, ReadOnlyHook, DiffGuardHook
    verify/ Verifier.java      # compile, tests, lint, AC coverage
  prompts/  spec.md, planner.md, builder.md, reviewer.md, fixer.md
  skills/   coding-standards.md, domain-glossary.md
kb/         # Stage 1 output
specs/<feature>/spec.md, tasks.json, plan.md
runs/<feature>/state.json, log.jsonl
```

**Which SDK feature does which job**

| Need | SDK feature |
| --- | --- |
| Agent roles (spec, builder, reviewer...) | Separate sessions with customised system-prompt sections |
| KB, tests, CI access | Custom tools registered per session |
| Jira, Confluence, GitHub | MCP servers attached to the session |
| Read-only and path limits | Pre-tool-use and permission-request hooks |
| Audit and cost tracking | Session events and OpenTelemetry tracing |
| Model choice | Copilot subscription or BYOK provider |

**Orchestrator sketch** (pseudocode; check exact class and method names against the Java SDK docs):

```java
for (Task t : plan.pending()) {
  while (t.attempts() < 3) {
    try (var s = client.createSession(builderConfig(spec, t, lastFailure))) {
      s.sendAndWait(prompts.builder(spec, t, lastFailure));
    }
    VerifyResult r = verifier.run(t);           // deterministic, no LLM
    if (r.ok()) { git.commit(t); plan.done(t); break; }
    lastFailure = r.trimmedErrors(); plan.attempt(t);
  }
  if (!t.done()) { state.block(t, lastFailure); return; }
}
Review rv = reviewStage.run(spec, git.diff());   // read-only session
if (!rv.pass()) { plan.addTasks(rv.findings()); /* loop again, max 2 rounds */ }
ciStage.runUntilGreen(maxAttempts = 3);          // trigger, poll, classify, fix
```

## Alternatives: Claude Code and pstack

Claude Code ships most of this loop as built-in commands, and pstack is the community skill stack closest to this design. The plan is to keep the Copilot SDK orchestrator as the outer loop, because it holds the gates, CI adapters and audit trail, and to borrow pstack's playbooks for the agents inside it.

### Same workflow on Claude Code

| Stage in this design | Copilot SDK (this design) | Claude Code built-in |
| --- | --- | --- |
| Build-and-test loop | Orchestrator retry loop + deterministic verifier | `/goal`: an evaluator model checks the stop condition each turn; works best with deterministic criteria |
| CI fix loop | `CiProvider` adapters, polling, Fixer agent | `/loop 5m check my PR, address review comments, and fix failing CI`; `/schedule` runs it in the cloud |
| Read-only Reviewer | Separate session with write tools blocked by hooks | Fresh-context review via the built-in `/code-review` skill or GitHub Code Review |
| Definition of done | `Verifier.java` | Skills that encode quantitative checks (tests, console errors, scores) |
| Unattended runs | Server + `state.json` state machine | `/schedule` + `/goal` + skills + auto mode |
| Programmatic control | Copilot SDK | Claude Agent SDK, or headless `claude -p` |

**Trade-off:** Claude Code needs far less orchestration code, but more of each decision is judged by a model. The Copilot SDK needs more code, but every gate is deterministic and auditable. Whichever runtime is used, keep the rule *agents propose, code decides*: on Claude Code, put the real test and lint commands in the skill or `/goal` criteria instead of relying on the evaluator's judgement.

### Skill stacks compared

| Stack | Author | Focus | Fit for this design |
| --- | --- | --- | --- |
| gstack | Garry Tan | A whole "virtual team" sprint: office hours, CEO / eng / design plan reviews, review, QA in a real browser, ship | Best for fast product building; heavy and browser-centred |
| pstack | Lauren Tan (Cursor); community port by Michael Denyer | Concise, simple, verified code: reproduce, plan, delegate, independent review, evidence | **Closest match** to the spec → build → verify loop |
| tstack | Theo (t3dotgg) | PR workflow: file, babysit, council review, merge | Useful ideas for Stage 6; small scope; some skills need other providers' models |

### pstack mapped to this design

| pstack skill | What it does | Where it fits |
| --- | --- | --- |
| `poteto-mode` | Entry point; picks a playbook (bug fix, feature, refactor, investigation, PR maintenance, ship) | The pattern for role prompts in `prompts/` |
| `architect` | Plans changes that cross functions before implementation | Planner (Stage 3) |
| `arena`, `swarm` | Delegate work to parallel subagents | Optional: parallel attempts in the build loop |
| `how`, `why` | Investigate behaviour and root cause | Fixer: find the cause before changing code |
| `interrogate` | Independent review | Reviewer checklist (Stage 5) |
| `unslop` | Simplify and clean up generated code | Extra step after a task passes, before review |
| `babysit` | Keep a PR moving through review and CI | CI loop (Stage 6) |
| `show-me-your-work` | Evidence trail of what was done | Feeds the run log and the PR description |
| `create-formal-verification-skill` | Checks concurrency bugs and invariants that tests can't reach | Optional, for high-risk logic |

The principle worth adopting everywhere: a bug fix is done only when there is **failing evidence before and passing evidence after**.

### pstack adoption plan

1. **Sandbox trial.** Install the port in Copilot CLI on a personal sandbox repo: `copilot plugin marketplace add michael-denyer/pstack-claude`, then `copilot plugin install pstack@pstack-claude`. Pin the version and read every `SKILL.md` before running it.
2. **Measure.** Run 3–5 representative tasks with and without pstack. Compare pass rate within 3 attempts, reviewer findings, and premium-request use.
3. **Borrow, don't wrap.** Copy the useful playbooks into `prompts/builder.md`, `reviewer.md` and `fixer.md`, keeping the MIT notice. Skills imported from Cursor's own kits have separate licences, so check before copying them.
4. **Stay explicit in the orchestrator.** Don't enable pstack's session-start routing hook inside the server pipeline. Each stage calls the behaviour it needs, so gates and permissions stay under orchestrator control.

**Caveats**

- It's a community port of a Cursor-owned original, maintained by one person, so updates are not guaranteed.
- The routing hook sends every request through `poteto-mode`, even small ones.
- Multi-agent roles on top-tier models at high reasoning effort use premium requests quickly.
- Everything the skills read, including transcripts, goes to the model provider. Get approval before using it on internal code.

**Sources:** [Claude: Getting started with loops](https://claude.com/blog/getting-started-with-loops) · [pstack-claude](https://github.com/michael-denyer/pstack-claude) · [pstack upstream (Cursor)](https://github.com/cursor/plugins/tree/main/pstack) · [gstack](https://github.com/garrytan/gstack) · [tstack](https://github.com/t3dotgg/tstack)

## Rollout and open questions

Build it inside-out: get the verifier and one task loop working on a sandbox repo before adding the knowledge base, the reviewer or CI.

1. **Phase 1 — Inner loop:** hand-written spec and `tasks.json`, plus Builder and verifier on a sandbox repo. Measure the pass rate within 3 attempts.
2. **Phase 2 — Reviewer:** add the read-only Reviewer and the findings-to-tasks feedback.
3. **Phase 3 — CI loop:** trigger, poll and classify failures, plus the Fixer, against a non-production pipeline.
4. **Phase 4 — Front end:** KB ingestion and the Spec agent, with human gate 1.
5. **Phase 5 — Pilot:** one real, low-risk feature on a real repo. Review the logs, cost and failure modes, then widen.

**Decided:** Copilot subscription for models · orchestrator runs on a server · CI is GitHub Actions or Jenkins, chosen per repository.

**Open questions**

- [ ] Is a personal Copilot seat allowed to back a server-side service, or is a service account or organisation seat needed?
- [ ] Which knowledge sources are in scope for v1, and are any of them restricted?
- [ ] Who are the approvers for gate 1 (spec and register) and gate 2 (PR)?
- [ ] Which documents count as tier 1 or anchor sources for the first feature?
