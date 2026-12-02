---
issue: 2
title: Optional plan review before implementation, chosen at landmark-init
type: feature
branch: feature/2-plan-review
status: filed
created: 2026-12-01
mode: automated
manual_review: none
workspace: worktree
pr: https://github.com/AlexMason/landmark/pull/4
---

# Optional plan review before implementation, chosen at landmark-init

Issue: #2

## Goal

Every unit of work can get a **plan review**: after `landmark-plan` writes a plan and before the approve / revise / abandon gate, three fresh-context reviewers critique the plan against the codebase. Findings that leave the user's decisions intact are fixed in the plan; findings that challenge a Decision, the Goal, or a Non-goal are put to the user before the gate. `landmark-init` asks for the new `plan_review` setting (`on | off | ask`). Empty means `ask`: plans shape how the software is built, so the option is always offered unless the repo has opted in or out. With `off`, planning behaves exactly as today, except that the user may still ask for a plan review at the gate.

## Non-goals

- No new plan `status` and no new skill. The plan stays `draft` throughout the plan review.
- No change to the code review (`landmark-review`), its lenses, or its `## Review` section.
- No automatic re-run of the plan review after a Revise at the gate; it re-runs only when the user asks.
- No changes to `landmark-implement`, `landmark-file`, `landmark-release`, or `landmark-issue`.
- No tooling beyond `scripts/check.sh`; there is no test runner for skill prose.

## Context

- `docs/process.md`: the specification. Settings block example (lines 79–99, `version: "0.2.0"`), Files Landmark owns (line 70, `docs/reviews/` documented as code review only), section 2 Workflow mode / Automated, section 3.2 Plan (steps 1–8), 3.4 Review (capability check and alternatives a/b/c, the pattern to mirror), section 4 capability table (plan row).
- `skills/landmark-plan/SKILL.md` (129 lines): step 1 asks the workspace question (or applies `default_workspace`), step 5 writes and commits the plan, step 6 presents it and runs the gate. Precondition 4 handles an existing plan for the issue.
- `skills/landmark-plan/assets/plan-template.md`: frontmatter keys and sections; `## Review` is the code review's section.
- `skills/landmark-review/SKILL.md` steps 2–4 and `references/lenses.md`: the fresh-context dispatch, the (a) shell-driven / (b) user-driven / (c) same-context fallbacks, the `Mode:` record, and the reconcile procedure (deduplicate, resolve contradictions, verify, classify). Skills may not read each other's files (`AGENTS.md`, checked by `scripts/check.sh` line 51), so `landmark-plan` needs its own lens file.
- `skills/landmark-init/SKILL.md` step 4: the question batch; re-runs ask only for keys missing from an older block. `skills/landmark-init/assets/AGENTS.md`: settings block (`version: "0.2.0"`) and the process section between markers, which must match `docs/process.md`.
- `skills/landmark-status/SKILL.md` line 31: files in `docs/reviews/` are reported as user-driven reviews in progress.
- `README.md`: workflow prose (lines 71–81) and the `docs/reviews/` line in the layout (line 112).
- This repo's own `AGENTS.md`: settings block `version: "0.2.0"` and a copy of the process section.
- `scripts/check.sh`: frontmatter, ≤ 300 lines per `SKILL.md`, referenced `assets/` and `references/` files exist, no cross-skill references, process markers present.

## Decisions

| # | Decision | Alternative considered | Reason |
| - | -------- | ---------------------- | ------ |
| 1 | The plan review runs inside `landmark-plan`, after the plan is written and committed, before the approval gate | After approval, before `landmark-implement` | The user approves a reviewed plan; findings that change the plan never need a second approval, so automated runs stay unattended after approval |
| 2 | A step of `landmark-plan` with its own `references/plan-lenses.md`; no new status, no new skill | New `landmark-plan-review` skill and a `plan-reviewed` status | Smaller surface: status tables, `landmark-status`, and the process section's state map stay unchanged |
| 3 | Three fresh-context lenses: **A** feasibility (verify Context claims, hook points, step size and order against the code, coverage of the issue's desired state), **B** design & testing (simpler alternatives, missed failure modes, compatibility, whether the Testing section would catch breakage), **C** security & scalability of the design | One combined reviewer; two lenses | Mirrors the code review's three-lens shape; separate lenses keep each reviewer focused |
| 4 | Findings are reconciled as in code review, then classified: *apply* (touches no Decision, Goal or Non-goal: the agent edits the plan), *ask* (challenges a Decision, the Goal or a Non-goal: put to the user in one batch before the gate), *dismissed* (with reason). Everything is recorded in a new `## Plan review` section | Every finding to the user; report only | The user's decisions are never overturned silently, and mechanical fixes don't cost a round trip |
| 5 | Setting `plan_review: on \| off \| ask`, empty = `ask` | Empty = `off`; `on \| off` only | Decisions made at the plan stage shape how the software is built, so the review is always offered unless the repo explicitly opted in (`on`) or out (`off`); `ask` decides per unit |
| 6 | With `ask` or empty, `landmark-plan` asks in step 1, batched with the workspace question (or alone when `default_workspace` applies). `on` / `off` are applied without asking and stated, like other repo defaults | Ask after the plan is written | One batch of workflow questions at the start |
| 7 | The per-unit answer is recorded as plan frontmatter `plan_review: on \| off`; a plan without the key (written before this setting) reads as `off` | Record only in the `## Plan review` section | Parallels `workspace`; the plan alone tells a resumed session whether the review is owed |
| 8 | No fresh-context sub-agents → stop and offer (a) shell-driven, (b) user-driven via `docs/reviews/<plan-basename>-plan.md`, (c) same-context self-review labelled lower-confidence, or skipping the plan review for this unit (`plan_review: off`). Choice recorded as `Mode:` under `## Plan review` | Same without (b) | The user is present during planning, even for automated plans, so (b) does not break an unattended run |
| 9 | Revise at the gate does not re-run the plan review; the user may ask for it | Re-run automatically when Decisions, Design, or Steps change | User's choice; keeps revisions cheap |
| 10 | With `plan_review: off`, "review the plan" at the gate runs it for this unit (sets `plan_review: on` in the plan) | The setting is the only switch | Ad-hoc use without changing repo settings |
| 11 | `landmark-init` asks for `plan_review` in its question batch with `ask` preselected; on a re-run it is asked as a missing key | Preselect `off` or `on` | User's choice |
| 12 | Bump the settings `version` to `"0.3.0"` in the init asset, `docs/process.md`, and this repo's `AGENTS.md` | Leave it to `landmark-release` | User's choice; a new settings key is a new version of the block |
| 13 | This repo's own `AGENTS.md` gets `plan_review: "ask"` and its process section is refreshed from the asset | Leave this repo's settings alone | User asked for it; `ask` matches the init preselection |
| 14 | Resume: a `draft` plan with `plan_review: on` whose `## Plan review` section's latest run records a `Mode:` but no `Outcome:` line resumes the plan review (for (b), waits for the pasted findings) instead of the revise / start-over question. Every completed run ends with `Outcome: <n> applied, <n> asked (<n> amended, <n> kept), <n> dismissed`; a re-run requested at the gate starts a `### Run <k> (<date>)` subsection *(amended 2026-12-02 in review, R1: was "a `Mode:` but no findings", which resumed a completed review with zero findings and never an interrupted re-run)* | Always ask revise / start over | A user-driven review can span sessions; state lives in the plan |

## Design

### Settings key

In the settings block (process.md example, init asset, this repo), after `default_workspace`:

```yaml
  plan_review: ""               # on | off | ask; empty = ask. on: fresh-context reviewers critique each plan before approval
```

### Plan template

Frontmatter gains `plan_review: <on | off>   # from the plan_review setting, or the answer when it is ask`, after `workspace`. A new section between **Risks & open questions** and **Implementation notes**:

```markdown
## Plan review

Filled in by the plan review when `plan_review: on`, before approval. Review mode, then each finding with its lens, how it was handled (applied, asked, dismissed and why), and the user's answers.
```

### `landmark-plan`

- **Precondition 4**: add the resume case from Decision 14.
- **Step 1**: after the workspace question, resolve `plan_review`: `on` / `off` applied and stated as the repo setting; `ask` or empty → asked in the same batch as the workspace question (alone when `default_workspace` applied), describing what it costs (three reviewer runs and possibly a batch of questions before the gate) and why it is offered (plan decisions shape the build). Keep the answer for the frontmatter.
- **Step 5**: frontmatter includes `plan_review`.
- **New step 6, Plan review** (only when `plan_review: on`):
  1. Capability check as in code review; record `Mode: <sub-agents | a | b | c>` under `## Plan review`, commit `docs: #<n> plan review started`. No sub-agents → stop with the four options (Decision 8); skipping sets `plan_review: off` and records `Skipped: <reason>`.
  2. Dispatch three reviewers from `references/plan-lenses.md` with `{plan_path}`, `{issue}` (number and how to read it: `gh issue view <n>` or `docs/ISSUES.md`), `{branch}`, `{base}`; nothing else from the planning conversation.
  3. Reconcile: deduplicate, resolve contradictions by reading the code, verify blockers and majors, classify *apply* / *ask* / *dismissed* (Decision 4).
  4. Apply the *apply* findings to the plan's affected sections. Put the *ask* findings to the user in one batch with the structured-question tool; each answer either amends the plan (the Decision row updated with the new reasoning) or keeps it (recorded as *kept*). Both modes ask: the user is present during planning.
  5. Record everything under `## Plan review` and end the run with its `Outcome:` line (Decision 14); delete `docs/reviews/<plan-basename>-plan.md` if it exists; commit `docs: #<n> plan review`.
- **Step 7, Present and gate** (was 6): the summary includes the plan review outcome (counts per class; asked findings and their answers). Revise does not re-run the plan review unless asked. "Review the plan" with `plan_review: off` sets it `on`, commits, and runs step 6, then returns to the gate. A re-run when a run already has an `Outcome:` starts a `### Run <k> (<date>)` subsection (Decision 14).

### `references/plan-lenses.md`

A common preamble (fresh context; reviewing a plan before any code exists; verify claims by reading code at `{base}`; inputs; output format with severity `blocker | major | minor | nit`, location `plan section` or `path:line`, claim, evidence, suggestion, and whether the finding contradicts a named Decision, the Goal, or a Non-goal), then Lens A, B, C (Decision 3).

### `landmark-init`

Step 4 gains question **plan_review** (`on | off | ask`, `ask` preselected, one-line description); re-runs ask it as a missing key. Step 7's report already prints the block. Asset: new key, `version: "0.3.0"`, and one process-section bullet:

> **Plan review.** The settings block's `plan_review` (`on | off | ask`; empty = `ask`) decides whether `landmark-plan` has three fresh-context reviewers critique each plan before the approval gate; with `ask` the user is asked per unit, and the plan records the answer as `plan_review`. Findings that challenge a Decision, the Goal, or a Non-goal go to the user; the rest are fixed in the plan. Asking "review the plan" at the gate runs it for that unit.

### `docs/process.md`

Settings example (key, version), Files Landmark owns (`docs/reviews/` also during a user-driven plan review), section 2 Workflow mode (`plan_review` frontmatter key), 3.2 Plan (resolution in step 2, new plan-review step before the gate, gate wording), section 4 capability table (plan: sub-agents for the plan review, else the alternatives), and the process-section text it is the source for.

### `landmark-status`

`docs/reviews/*-plan.md` is a user-driven plan review in progress; other files are code reviews.

## Testing

No test runner exists for skill prose; `test_command` is `./scripts/check.sh`, run after every step (frontmatter, ≤ 300 lines, referenced files exist, no cross-skill references, markers). Additionally, after the last step:

- `grep -rn plan_review` shows the key in `docs/process.md`, the init asset, this repo's `AGENTS.md`, `skills/landmark-init/SKILL.md`, `skills/landmark-plan/SKILL.md`, the plan template, and `README.md`.
- `grep -rn '0\.2\.0'` finds nothing outside `docs/plans/`.
- `diff` of the process section between `skills/landmark-init/assets/AGENTS.md` and this repo's `AGENTS.md` (begin marker through end marker) is empty.

Manual test steps (`manual_review: none`, for the hand-over):

1. In a scratch repo, run `landmark-init`: the batch includes `plan_review` with `ask` preselected, and the settings block shows the answer and `version: "0.3.0"`.
2. Re-run `landmark-init` in a repo initialized with 0.2.0: only the missing keys, `plan_review` among them, are asked.
3. With `plan_review: ask`, run `landmark-plan` on an issue: the workspace question and the plan-review question come in one batch; answer `on`: three reviewers run before the gate, `## Plan review` is filled in, and any Decision-challenging finding is asked before approval.
4. With `plan_review` empty (a 0.2.0 block before re-running init), `landmark-plan` asks the plan-review question as with `ask`.
5. With `plan_review: off`, the gate appears with no plan review and no question; "review the plan" runs it.
6. Finish a plan review with zero findings, then run `landmark-plan` for the same issue again: it asks revise / start over instead of re-dispatching reviewers.

## Steps

- [x] 1. Specify the plan review in `docs/process.md`: settings key and `version: "0.3.0"`, Files Landmark owns, section 2 frontmatter key, 3.2 steps, section 4 capability table.
- [x] 2. `landmark-plan`: add `references/plan-lenses.md`; template frontmatter `plan_review` and `## Plan review` section; SKILL.md precondition 4 resume, step 1 resolution, step 5 frontmatter, new step 6 Plan review, step 7 gate changes; `landmark-status` line on `docs/reviews/*-plan.md`.
- [x] 3. `landmark-init`: question in step 4 (with re-run handling); asset settings key, `version: "0.3.0"`, and the process-section bullet.
- [x] 4. `README.md`: the setting and the plan review in the workflow prose; `docs/reviews/` line.
- [x] 5. This repo's `AGENTS.md`: `version: "0.3.0"`, `plan_review: "ask"`, process section refreshed from the asset.

## Risks & open questions

- *Accepted:* three extra reviewer runs per plan when on; `off` lets a repo avoid the cost.
- *Accepted:* repositories that upgrade without setting the key get the plan-review question in every `landmark-plan` run until they set `on` or `off`; this is intended (empty = `ask`).
- *Accepted:* plan reviewers only see the codebase as of `{base}`; claims about code the plan itself introduces cannot be verified, and the lens prompt says to mark those unverified.

## Implementation notes

- 2026-12-01 (minor, automated): `landmark-status` also reads `plan_review`, notes a plan review in progress for `draft` plans, and names it in the `draft` next-action row. The Design listed only the `docs/reviews/*-plan.md` line; this supports Decision 14 and changes no Decision, interface, dependency, or step.

## Plan review

Not run (`plan_review` does not exist yet in this repository's settings).

## Review

Mode: sub-agents

Reviewers: A (plan conformance & correctness), B (code quality), C (security & scalability), fresh-context sub-agents. `./scripts/check.sh` passes.

**Related, fixed**
- R1 (A1 major, B1, C1; all three lenses) A plan review counted as "in progress" when **Plan review** had a `Mode:` and no findings, so a review that finished with zero findings would be resumed (re-dispatching reviewers, or re-asking the user in mode (b)), and an interrupted re-run with earlier findings present would never be resumed. The run stopped here because the fix changes Decision 14. On 2026-12-02 the user approved the amendment (`08d720e`). Each run now ends with `Outcome: <n> applied, <n> asked (<n> amended, <n> kept), <n> dismissed`. "In progress" now means the latest run has a `Mode:` and no `Outcome:`. A re-run requested at the gate gets its own `### Run <k> (<date>)` subsection (`landmark-plan` precondition 4 and steps 6.1, 6.5 and 7; process.md 3.2.8; template; `landmark-status`). `85abb3a`
- R2 (A3, C2; minor) Reconcile dropped unverifiable findings, which would discard design findings about code the plan introduces. Now verifies only claims about existing code and keeps design findings, labeled unverified, when they hold (`landmark-plan` step 6.3, process.md 3.2.8). `bedf26e`
- R3 (A4, B2, C3; minor) `landmark-status` told plan-review prompt files apart by the `-plan.md` suffix, which a slug ending in `plan` also produces. Now classifies against known plan basenames. `a271e64`
- R4 (A2; minor) `landmark-plan` did not say a plan without `plan_review` reads as `off`. `3057411`
- R5 (B3; minor) `landmark-status`'s `draft` next-action row ignored a plan review in progress. `ec01ff1`
- R6 (B4; minor) The resume instruction pointed into step 1, whose questions would be asked again; now enters the workspace from the plan's `workspace:` field without asking. `554627a`

**Deferred nits**
- B5: one `landmark-plan` run can do the sub-agent capability check twice (step 6.1 and, for automated plans, step 7); reuse a recorded `Mode: sub-agents`.
- B6: no commit message named for "Skip" and for "review the plan" at the gate.
- B7: `plan_review` comment in the template frontmatter is two columns off `workspace`'s.
- B8: `scripts/check.sh` could enforce one `version` across the three settings blocks and an identical process section in the asset and `AGENTS.md`.
- C4: the *ask* batch in step 6.4 has no size cap; some question tools take only a few per call.
- A5: `landmark-status` changes beyond the Design (recorded under Implementation notes).

**Dismissed**
- None.

Update before hand-over (2026-12-02): `origin/dev` is already an ancestor; no rebase needed. `./scripts/check.sh`: 0 failures.

Hand-over at: fceaad6

Signed off by the user on 2026-12-02 ("file and merge").

Update at filing (2026-12-02): rebased onto `origin/dev` `b2bf9d9` (#1, GitHub repo creation in `landmark-init`), which the manual review did not cover. One conflict, in `skills/landmark-init/SKILL.md` step 4's first paragraph, resolved with the user's agreement by keeping both changes: the `issue_tracker` migration clause from #1 and the "empty `plan_review` means `ask`" exception from #2. The commit SHAs above are from before the rebase. `./scripts/check.sh`: 0 failures. The process sections in the bundled template and in `AGENTS.md` are still identical.
