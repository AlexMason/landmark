---
name: landmark-plan
description: Turn an issue into an approved implementation plan — research the codebase, interview the user Socratically, decide everything significant, and write docs/plans/YYYYMMDD-<issue>-<slug>.md, optionally critiqued by three fresh-context plan reviewers before approval. Creates the feature branch in the workspace the user chooses (a dedicated Git worktree, or in place in the main checkout). Use when the user says "plan this", "plan issue N", or wants to start work on something that has an issue but no plan.
---

# landmark-plan

The most important phase. Every significant decision is made here so that implementation is transcription, not invention.

## Preconditions

1. Read the `## Landmark settings` block in `AGENTS.md`. If absent, **stop** and suggest `landmark-init`.
2. Require an issue number. If the user has not given one and no matching issue exists, **stop**: ask the user to run `landmark-issue` first (invoke it yourself if the harness lets skills call skills), then return here with the number.
3. Load the issue (`gh issue view <n>` or the entry in `docs/ISSUES.md`).
4. If a plan for this issue already exists, in `docs/plans/` on `<integration_branch>` or on a local branch for this issue (`git for-each-ref refs/heads/feature/<n>-* refs/heads/fix/<n>-* refs/heads/chore/<n>-* refs/heads/docs/<n>-*`), show its `status` and ask whether to revise it or start over. Do not silently overwrite. Exception: a `draft` plan with `plan_review: on` whose **Plan review** section's latest run (step 6.5) records a `Mode:` but no `Outcome:` line is a plan review in progress: enter the workspace its `workspace:` field names, as in step 1's paragraph on an existing branch, without asking step 1's questions, and resume at step 6 (in mode (b), waiting for the pasted findings).
5. **In flight.** Find the units of work still open: each local branch under `feature/`, `fix/`, `chore/`, `docs/` (`git for-each-ref --format='%(refname:short)' refs/heads/feature refs/heads/fix refs/heads/chore refs/heads/docs`) whose plan, read from the branch tip (the file `git diff --name-only <integration_branch>...<branch> -- docs/plans/` lists), is not `abandoned` and not done. A `filed` plan is done when its PR is merged (`gh pr view <pr> --json state`) or, with `pr: local`, its issue is closed; otherwise label it `PR open`, or `filing interrupted` when `pr: ""`. Show them in one line before anything else, with status and workspace, e.g. `In flight: #1 in-review (main checkout, in-place), #9 implementing (worktree), #7 PR open`. Say nothing when there are none. This is informational; do not stop.

## Rule

If any step cannot be completed as written, stop, say what is missing, and offer the documented alternative. Do not improvise.

## Steps

### 1. Branch and workspace

Start in the main checkout (first entry of `git worktree list`); if the current directory is a linked worktree, switch to the main checkout. If there are uncommitted changes on its current branch, **stop** and ask the user to commit or stash them. If the main checkout has the branch of an in-flight `in-place` unit checked out (precondition 5), say before switching away: `#<n> (<status>) stays on <its branch>; it is not on <integration_branch>`. Then sync the integration branch:

```
git checkout <integration_branch>
git pull --ff-only          # only if the branch has an upstream; no-remote repos skip this
```

`<branch>` is `<type>/<n>-<slug>`: `<type>` from the issue, `<slug>` a short kebab-case title. `<path>` is `../<repo>.worktrees/<branch with / replaced by ->`, a sibling of the main checkout (`<repo>` is its directory name).

Ask where the work happens unless the settings block sets `default_workspace`: then use it without asking and state that it is the repo default (a missing key counts as empty). In the same batch, ask whether this plan gets a **plan review** (step 6) unless the settings block sets `plan_review` to `on` or `off`: then apply it without asking and state that it is the repo setting. `ask`, empty, or missing means ask: say that three fresh-context reviewers will critique the written plan against the code before you present it, that findings challenging a Decision, the Goal, or a Non-goal come back as questions before approval, and that it is offered every time because decisions made here shape how the software is built.

- **worktree** (recommended): a dedicated Git worktree on `<branch>`; the main checkout stays on `<integration_branch>`, so other work can go on there. A fresh worktree has only tracked files, so untracked dependencies and `.env` may need provisioning.
- **in-place**: `<branch>` checked out in the main checkout. Nothing to create, but the main checkout stays off `<integration_branch>` until the work is merged.

Then create the branch in that workspace:

```
git branch <branch> <integration_branch> && git worktree add <path> <branch>   # worktree
git checkout -b <branch>                                                       # in-place
```

If `git worktree` is unavailable (Git older than 2.5), **stop**; the documented alternative is `in-place`, which the user must choose.

If `<branch>` already exists: when it has a worktree (`git worktree list --porcelain`), that worktree is the workspace; otherwise create a worktree for it (`worktree`) or check it out (`in-place`), and pull if it has an upstream.

For a worktree this step created, run `worktree_setup` in it when the settings block sets one; a failure is a **stop**.

Do the rest of this phase in the workspace: read, write, and commit there. Record the answers as `workspace:` and `plan_review: on | off` when the plan is written (step 5).

When the user says the workspace choice is standing, or the last three plans in `docs/plans/` record the same `workspace` as this answer, offer once to set `default_workspace` to it. Only on an explicit yes, edit the settings block in `AGENTS.md` on `<integration_branch>` in the main checkout (where it is already checked out for a worktree; otherwise stash if dirty, check it out, and return afterwards), commit `chore: set default_workspace in Landmark settings`, and push if it has an upstream. Never change a settings key unasked.

### 2. Research pass 1 — the codebase as it is

Read the parts of the codebase the issue touches:

- entry points and call paths for the affected behavior,
- data models, schemas, migrations,
- existing patterns the change should follow (how similar things are done here),
- existing tests for the area, and how tests are run (`test_command`),
- configuration and environment the change depends on.

In large repositories, fan out to sub-agents if the harness supports them; otherwise read directly. Write down what you found as you go; it becomes the plan's **Context** section.

### 3. Interview

Goal: surface assumptions, not confirm them. Ask Socratic questions in batches of 3–5. Use the harness's structured-question tool when one exists; otherwise ask in prose. Keep going until the big decisions are made; do not leave them "to be figured out during implementation."

Cover at minimum:

- **Scope** — what is in, what is explicitly out (becomes **Non-goals**).
- **Shape** — data, interfaces, API surface, naming.
- **Failure modes** — what happens on bad input, timeouts, partial failure, concurrency.
- **Compatibility** — migrations, existing data, existing callers, rollback.
- **Testing** — what level, what cases, what is hard to test and how to handle it.
- **Done** — how the user will know it works; manual test steps if `dev_environment` applies.
- **Workflow** — `mode` and `manual_review` come from the issue (its `## Workflow` section or `Mode` / `Manual review` fields). Ask for them here only if the issue lacks them (an older issue), with the same rules as `landmark-issue`: offer `local` only when `dev_environment` is set and `deployed` only with `mode: automated`; record `none` without asking when it is the only option. An older issue's `yes` / `no` reads as `local` / `none`.

Where the user's answer conflicts with what the research found, say so and resolve it now. Record each decision with the alternative considered and the reason; this becomes the **Decisions** table.

### 4. Research pass 2 — verify the decisions

Go back to the code with the decisions in hand. Check that each one is actually implementable as agreed: the hook point exists, the type supports it, the test harness can express the case. Anything that does not hold goes back to the user before writing the plan.

### 5. Write the plan

Copy `assets/plan-template.md` from this skill's directory to:

```
docs/plans/YYYYMMDD-<n>-<slug>.md
```

Fill every section. Standards:

- **Steps** are the contract with `landmark-implement`. Each is one committable unit that leaves the branch working. Tests come before or alongside the code they cover. Typical range is 3–12 steps; more than that suggests the issue should be split.
- **Testing** is not optional. If there is no `test_command`, the plan must say how correctness will be checked anyway, naming the commands to run (implementation and filing run them in place of `test_command`), and the first step may be to add a test runner.
- **Risks & open questions** must be empty or each item marked *accepted*.
- Frontmatter: `issue`, `title`, `type`, `branch`, `status: draft`, `created`, `mode`, `manual_review` (from the issue; `local` | `deployed` | `none`), `workspace` (from step 1: `worktree` | `in-place`), `plan_review` (from step 1: `on` | `off`), `pr: ""`.

Commit on the feature branch:

```
docs: plan for #<n> — <title>
```

Record the plan path on the issue:

- `github`: `gh issue comment <n> --body "Plan: docs/plans/<file>"`.
- `file`: set the issue's `Plan:` line in `docs/ISSUES.md` using the integration-branch procedure, run in the main checkout — `git stash --include-untracked` only if dirty; `git checkout <integration_branch>`; edit; commit `docs: link plan for #<n>`; push only if upstream; `git checkout -`; `git stash pop` if stashed. Do **not** change `Status:`; phase state lives in the plan's frontmatter.

### 6. Plan review

Skip this step when `plan_review: off` (a plan without the key, written before the setting existed, reads as `off`). Independent eyes on the plan before any code exists; the reviewers must not share context with the planning conversation. The user is present until approval, so this step works the same in both modes.

1. **Capability check.** If the latest run under **Plan review** records a `Mode:` without an `Outcome:` (a resumed review), follow it (for `sub-agents`, confirm the tool exists; if not, **stop** and say so). Otherwise determine honestly whether you can spawn fresh-context sub-agents. Yes → record `Mode: sub-agents` under **Plan review**. No → **stop** and offer these documented alternatives; do not pick one for the user:
   - **(a) Shell-driven.** If the harness has a non-interactive mode invokable from the shell, write each lens prompt to a temp file outside the repo and run three separate invocations.
   - **(b) User-driven.** Write the three filled-in lens prompts to `docs/reviews/<plan-basename>-plan.md` (create the directory), commit it, and ask the user to run each in a fresh session and paste the findings back. End the turn; when they arrive, possibly in a new session, continue at 3.
   - **(c) Same-context self-review.** Only if the user explicitly accepts the lower confidence. Review each lens yourself; label every finding *"self-review, same context"*.
   - **Skip** the plan review for this unit: set `plan_review: off`, record `Skipped: <reason>` under **Plan review**, commit with the plan, and go to step 7.

   Record `Mode: <sub-agents|a|b|c>` and commit `docs: #<n> plan review started` before dispatching anything. If an earlier run already ended with an `Outcome:` (a re-run the user asked for at the gate), first add a `### Run <k> (<date>)` subsection under **Plan review** and record this run's lines there; the earlier runs stay as they are.
2. **Dispatch.** Read `references/plan-lenses.md` in this skill's directory. For each lens (A feasibility, B design & testing, C security & scalability), build the prompt from the common preamble plus that lens, filling in `{plan_path}`, `{issue}` (`#<n>` and how to read it: `gh issue view <n>`, or its entry in `docs/ISSUES.md` on `<integration_branch>`), `{branch}`, and `{base}` (`<integration_branch>`; `origin/<integration_branch>` when a remote exists). Give each reviewer **nothing else**: not the interview, not your opinion of the plan. Run the three in parallel where the harness allows.
3. **Reconcile.** Deduplicate (same location and claim → one finding, noting which lenses raised it); resolve contradictions by reading the code yourself and record the reasoning; verify blockers and majors that cite existing code by reading it, and downgrade or drop those you cannot confirm. Findings about the designed behavior (code the plan will introduce) cannot be confirmed in the code: judge them against the plan text and keep them, labeled *unverified*, when they hold. Classify each finding, judging the reviewer's `challenges` field yourself:
   - *Apply* — it changes no Decision, Goal, or Non-goal (a wrong path, a missing step or test case, an unhandled edge case within the design): fix it in the plan's affected sections.
   - *Ask* — it challenges a Decision, the Goal, or a Non-goal.
   - *Dismissed* — wrong, or already covered by the plan (cite where).
4. **Ask.** Put every *ask* finding to the user in one batch (the structured-question tool when there is one), each with its evidence and two answers: amend the plan as suggested, or keep it. On amend, update the affected sections and the Decision row with the new alternative and reason. On keep, record it as *kept*. Never amend a Decision, the Goal, or a Non-goal without the user's yes.
5. **Record.** Under **Plan review** (in the run's subsection, if it has one): the mode, then every finding (lenses, severity, claim) with its class and what was changed, the user's answer, or why it was dismissed. End with `Outcome: <n> applied, <n> asked (<n> amended, <n> kept), <n> dismissed`, also when there were no findings: this line marks the run complete (precondition 4). Delete `docs/reviews/<plan-basename>-plan.md` if it exists. Commit `docs: #<n> plan review`.

### 7. Present and gate

Show the user the plan (the whole file, or a tight summary with the Decisions table and Steps list in full), stating its `mode` and `manual_review`. When the plan review ran, summarize the latest run: its `Outcome:` counts, the asked findings with the user's answers, and the applied ones. The user may change `mode` or `manual_review` here; update the frontmatter if so. `manual_review: deployed` with `mode: interactive` is not a valid combination: ask the user to change one before offering approval.

If `mode: automated`, settle the review mode **before** offering approval, because the user must not be pulled back in once the run starts. Determine honestly whether the harness can spawn fresh-context sub-agents. Yes → record `Mode: sub-agents` under the plan's **Review** section. No → offer, and let the user choose: (a) shell-driven review through the harness's non-interactive mode, if it has one; (c) same-context self-review, labeled lower-confidence, only on the user's explicit acceptance; or switch the plan to `mode: interactive`. The user-driven alternative (b) needs the human mid-run and is not offered. Record the choice as `Mode: <a|c>` under **Review**.

Commit any of these changes with the plan: `docs: plan for #<n> — workflow settings`. Then say what approval starts: an unattended run of implement → review → fixes, with the next contact at the manual-review hand-over or at a stop condition. With `manual_review: deployed`, say plainly that approval **also** gives the review sign-off and the merge into `<integration_branch>` once its checks pass (and, under trunk branching, that this is the production branch), that the run then cleans up the worktree and branch, and that the next contact is the report after the merge, or a stop condition.

Offer exactly three options:

- **Approve** → set `status: approved`, commit `docs: approve plan for #<n>`. Interactive: offer `landmark-implement`. Automated: continue straight into `landmark-implement` (invoke it if the harness lets skills call skills; otherwise **stop** and tell the user that running `landmark-implement` is the one step left).
- **Revise** → take the changes, update the plan, re-present. A revision does not re-run the plan review; run step 6 again only when the user asks for it.
- **Abandon** → set `status: abandoned`, commit, offer to delete the branch (for `worktree`, remove the worktree first: `git worktree remove <path>`, **stop** and ask if it has uncommitted changes).

With `plan_review: off`, the user may still ask for a plan review here ("review the plan"): set `plan_review: on`, commit, run step 6, and present again.

Do not begin implementing inside this skill, even if the user is enthusiastic; implementation is `landmark-implement`'s job, either offered (interactive) or chained to (automated).
