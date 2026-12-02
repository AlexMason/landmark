---
name: landmark-status
description: Report where every Landmark unit of work stands — reads plan frontmatter from the integration branch and from every local work branch, the PR state of filed plans, worktrees, and open issues, and names the next skill to run. Use when the user asks "where was I", "what's in progress", "landmark status", or when resuming work in a new session or harness.
---

# landmark-status

Read-only. Tells any agent, in any harness, where things stand and what to do next.

## Steps

### 1. Settings

Read the `## Landmark settings` block in `AGENTS.md`. If absent, report *"Landmark is not initialized here"* and suggest `landmark-init`. Stop.

### 2. Plans

A plan is committed on its feature branch and reaches the integration branch only when that branch is merged, so read plans from two places:

1. `docs/plans/*.md` on `<integration_branch>` (`git show <integration_branch>:docs/plans/<file>`; list them with `git ls-tree --name-only <integration_branch> docs/plans/`).
2. Every local work branch: `git for-each-ref --format='%(refname:short)' refs/heads/feature refs/heads/fix refs/heads/chore refs/heads/docs`. For each, the plan is the `docs/plans/*-<n>-*.md` file the branch adds (`git diff --name-only <integration_branch>...<branch> -- docs/plans/`), read from the branch tip.

When the same plan exists in both, the branch copy is the current one. Treat only files whose frontmatter has an `issue:` key as plans; ignore the rest. For each plan, read `issue`, `title`, `branch`, `status`, `mode`, `manual_review`, `workspace`, `plan_review`, `pr`, and where its workspace is (`git worktree list --porcelain`: the worktree path, or "main checkout"). For plans with `status: implementing`, also count ticked vs. total **Steps**. For `in-review`, note the `Mode:` line under **Review** if present. For `draft` with `plan_review: on`, note whether the latest run in the **Plan review** section (the last `### Run <k>` subsection, or the section itself when it has none) records a `Mode:` but no `Outcome:` line: a plan review in progress, which `landmark-plan` resumes.

Resolve `filed` plans:

- `pr:` is a URL → `gh pr view <url> --json state,mergedAt`. `MERGED` → the unit is **done**. `OPEN` → waiting to be merged. `CLOSED` without a merge → flag it. If `gh` cannot be used, say so and report the plan as `filed (PR state unknown)`.
- `pr: ""` → **filing was interrupted** (the plan was marked filed but no PR was recorded): check `gh pr list --head <branch> --state all` for a PR the plan does not record; either way the next step is `landmark-file`, which resumes.
- `pr: local` → done when the issue is under **Closed** in `docs/ISSUES.md`.

If no plans are found, say so. If `docs/reviews/` contains files, mention them: each is a user-driven review in progress. Classify each against the plan basenames found above: `<plan-basename>-plan.md` is a plan review, `<plan-basename>.md` a code review (a suffix check alone misreads a plan whose slug ends in `plan`).

### 3. Git

- Current branch, and whether it matches any plan's `branch`.
- Leftovers: worktrees under `../<repo>.worktrees/` and local work branches whose plan is **done** or `abandoned`; list them as safe to remove.
- Uncommitted changes (`git status --porcelain`), yes/no.
- Whether the current branch is behind the integration branch (`git rev-list --count HEAD..<integration_branch>`; `git fetch` first only if a remote exists).
- Under `branching: gitflow`: how many commits `<integration_branch>` is ahead of `<default_branch>` (unreleased work; the next step for it is `landmark-release`, when the user wants a release).

### 4. Issues without plans

- `github`: `gh issue list --state open` and subtract issues that have a plan.
- `file`: entries under `## Open` in `docs/ISSUES.md` with `Status: open`.

If the tracker cannot be read (no `gh`, no file), say so and skip; this is informational.

### 5. Report

Two tables. **In flight:** one row per plan that is not done or `abandoned`: issue, title, status, workspace (path or main checkout), and next action. **Done:** a count, with the leftovers from step 3 if any. Then the git facts, then unplanned issues. Highlight the plan matching the current branch, and call out an `in-place` plan whose branch is not checked out in the main checkout: its work is not on `<integration_branch>`, though it may have been seen there earlier. For each plan in flight, name the next action from this map:

| `status`       | Next                                                         |
| -------------- | ------------------------------------------------------------ |
| `draft`        | Plan review in progress (see above): `landmark-plan` resumes it; in user-driven mode (b) it waits for the pasted findings. Otherwise: review the plan; approve it in `landmark-plan`. |
| `approved`     | `landmark-implement`                                         |
| `implementing` | `landmark-implement` (resumes at step *i*/*total*)           |
| `implemented`  | `landmark-review`                                            |
| `in-review`    | `landmark-review` (resume; check the plan's Review section)  |
| `reviewed`     | `landmark-file`                                              |
| `filed`        | PR open: merge it (`landmark-file` ships it: checks, merge, cleanup), or wait. `pr: ""`: filing was interrupted; resume `landmark-file`. Merged: done. |
| `abandoned`    | Nothing. Delete the feature branch if it still exists.       |

For a plan with `mode: automated`, the next action runs unattended: `approved`, `implementing`, `implemented`, and `in-review` continue through implement → review → fixes without prompting, and the next human step is the manual-review hand-over (or a stop condition the run reported). With `manual_review: deployed`, the run also continues through `reviewed` and filing to the merge, and the next human step is testing the deployed change. Say so.

End with one sentence: the single most likely next step for the user, given the current branch.
