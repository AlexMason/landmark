---
name: landmark-file
description: Run tests and coverage, bring the branch up to date, and open the PR against the integration branch (or present a local "PR" for acceptance and merge it when there is no GitHub tracker). Ships when asked, or after sign-off when the repo's ship setting is merge — waits for checks, merges, deletes the worktree and branches, runs post_merge. Never merges integration into production. Use when the user says "file it", "file and merge", "open the PR", "ship it", "merge the PR", or a plan has status reviewed.
---

# landmark-file

Prove it, open the PR, and, when shipping, merge it and clean up. Merging integration into production is never this skill's job.

## Preconditions

1. Read the `## Landmark settings` block in `AGENTS.md`. If absent, **stop** and suggest `landmark-init`. Note `issue_tracker`, `integration_branch`, `default_branch`, `merge_strategy`.
2. Locate the plan: named by the user, or the single plan with `status: reviewed`, or with `status: filed` whose PR is not merged when the user asks to merge or the filing was interrupted (`pr: ""`). Plans in flight live on their feature branches, so look in `docs/plans/` on `<integration_branch>` and in the plan file each local `feature/`, `fix/`, `chore/`, or `docs/` branch adds (`git diff --name-only <integration_branch>...<branch> -- docs/plans/`, read from the branch tip; the branch copy wins). Ask if several; **stop** if none and suggest `landmark-status`.
3. Validate `status`: `reviewed` → proceed. `filed` with a PR URL in `pr:` and the user asking to merge → go straight to step 4. `filed` with `pr: ""` and `issue_tracker: github` → filing was interrupted after the plan was marked filed: say so, run step 1 again; run step 2 only if the branch has no upstream yet (it was never pushed; a pushed branch is not rebased again); then resume step 3 at its first step without re-committing `status: filed`. Anything else → **stop** and explain. The user may override ("file it anyway"); if so, add `Filed without review sign-off at user's request` under the plan's **Review** section before continuing.
4. Enter the workspace named by the plan's `workspace:` field; `<branch>` below means the plan's `branch`. `worktree` → find the branch's worktree with `git worktree list --porcelain`; if there is none, create it at `../<repo>.worktrees/<branch with / replaced by ->` with `git worktree add` (`<repo>` is the main checkout's directory name; if the main checkout has the branch checked out, **stop** and ask when it is dirty, otherwise `git checkout <integration_branch>` there first), then run `worktree_setup` in it when the settings block sets one (a failure is a **stop**). `in-place` → the main checkout (first entry of `git worktree list`); if it is not on the branch, **stop** and ask when it is dirty, otherwise `git checkout <branch>`. `workspace` empty → **stop**: the plan was never implemented through `landmark-implement`; suggest it. `existing-branch` → **stop**: that value comes from Landmark 0.1 and is no longer supported; its current plan copy is on the plan's `work_branch`; offer to finish it there through the quick lane (on the user's explicit instruction) or to re-plan. Any other value → **stop** and ask the user to pick `worktree` or `in-place`, and record the answer in the plan. Run every command from the workspace. If it has uncommitted changes, **stop** and ask.

## Rule

If a step cannot be completed as written, stop, say what is missing, and offer the documented alternative. Do not improvise.

## Steps

### 1. Prove it

Run, in order, and **stop on any failure**:

1. `test_command`. If it is empty, run the check the plan's **Testing** section states instead (the commands it names, e.g. a type check or a test runner the plan added) and say that is what ran. Only when `test_command` is empty **and** the plan states no runnable check, say so and ask the user to confirm filing without automated tests; proceed only on an explicit yes.
2. `coverage_command`, if set. Report the number. Landmark enforces no threshold of its own; if the coverage tool fails because the project configured one, that is a failure like any other.

Do not fix failures here by weakening tests. Fix the code on the branch (`fix: ... (#<n>)`), re-run, or return to review if the fix is non-trivial.

### 2. Bring the branch up to date

```
git fetch                                  # only if a remote exists
git rebase <integration_branch>            # merge_strategy: squash | rebase
git merge  <integration_branch>            # merge_strategy: merge
```

Use `origin/<integration_branch>` when a remote exists.

`landmark-review` already brought the branch up to date before the manual-review hand-over, so this is usually a no-op. If it does change the branch, re-run `test_command` (or the plan's stated check), and in the report list the incoming commits the user's manual review did not cover.

Conflicts are a **stop**: show them, propose resolutions, get agreement, resolve, re-run `test_command`.

### 3. Mark filed, then file

The `filed` state must travel with the branch into the integration branch, so it is committed **before** the PR or merge.

**PR path: `issue_tracker: github`**

1. Set `status: filed` (leave `pr: ""`). Commit `docs: #<n> filed`. `git push -u origin <branch>`. A rejected push is a **stop**: show the error; never force-push. When resuming an interrupted filing, first look for a PR this branch already has (`gh pr list --head <branch> --state all`): an open one → skip to 4 and record it rather than opening a second; a merged one → record it, say the unit is done, and stop; a closed, unmerged one → **stop** and ask whether to reopen it or open a new PR.
2. Build the PR body from the plan:

   ```
   Closes #<n>

   ## Goal
   <plan Goal>

   ## Decisions
   <plan Decisions table>

   ## Testing
   <what was run and results; manual test steps>

   ## Review
   <summary of the Review section: findings fixed, issues opened>

   Plan: docs/plans/<file>
   ```

3. `gh pr create --base <integration_branch> --title "<type>: <title> (#<n>)" --body-file <tmp>`.
4. Write the PR URL into the plan's `pr:` field. Commit `docs: #<n> PR link`. Push.

If `gh` fails (missing, unauthenticated, no permission), **stop** and offer: fix auth and retry, or leave the branch pushed and give the user the compare URL (`https://github.com/<org>/<repo>/compare/<integration_branch>...<branch>`) to open the PR themselves; in that case ask for the URL back and record it. Do not substitute `curl`, raw API calls, or browser automation for `gh`.

**`issue_tracker: file`**

1. Set `status: filed` and `pr: local`. Commit `docs: #<n> filed`.
2. The "PR" is a message to the user: the title, the body above, `git log <integration_branch>..<branch> --oneline`, `git diff <integration_branch>...<branch> --stat`, and the test results. If this invocation is shipping (step 4), the user has already accepted: show the message and continue to 3. Otherwise ask: **accept** or **changes requested**.
3. On **accept**, in the main checkout (first entry of `git worktree list`): leave the workspace first (step 4.1), `git checkout <integration_branch>`; merge per `merge_strategy` (`git merge --squash <branch>` + commit with the PR title | `git merge --no-ff <branch>` | `git rebase` already done → `git merge --ff-only <branch>`). Then move the issue from **Open** to **Closed** in `docs/ISSUES.md` with `Status: done`; commit `docs: close issue #<n>`. Push only if the branch has an upstream. Continue at step 4.4.
4. On **changes requested**: set `status` back to `implemented` or `in-review` as appropriate, commit, and hand off to `landmark-implement` or `landmark-review`.

### 4. Ship: merge and clean up

This invocation **ships** when the user asked for the merge ("file and merge", "ship it"), when the settings block sets `ship: merge` and the user signed off the review (a missing key counts as empty, which means `pr`), or when the plan has `manual_review: deployed` (its Review section records that the sign-off and merge approval were given at plan approval). Otherwise skip to step 5; the PR waits for the user, and asking later to merge it runs this step. An accepted local "PR" (`file` tracker) has already merged in step 3 and continues at 4.4.

1. Stop the dev environment if one is running for this unit, and anything else started only for it (a throwaway database container). `github`: make sure the PR has the branch's last commit: compare `git rev-parse <branch>` with `gh pr view <pr> --json headRefOid --jq .headRefOid`. Equal → continue. The PR head is an ancestor of the local branch → `git push` (never force). Anything else (diverged) → **stop**: show both commits and ask. Then leave the branch's workspace: `worktree` → `git worktree remove <path>` (**stop** and ask if it has uncommitted changes); `in-place` → `git checkout <integration_branch>` in the main checkout. Work from the main checkout from here on.
2. `github`: wait for the PR's checks. Right after a push, `gh pr checks <pr>` reports "no checks" both when the repository has no CI and when CI has not registered yet, so do not read that as "no CI". If the repository has CI workflows (files under `.github/workflows/` on the PR branch, or `gh workflow list` lists any), poll `gh pr checks <pr>` every few seconds until at least one check appears; none after two minutes is a **stop**: say CI did not start and ask. Once checks exist, `gh pr checks <pr> --watch`. With no workflows, continue without waiting. A failing check is a **stop**: show it. The fix is committed on the branch (re-create the worktree as in precondition 4) and pushed, then shipping resumes at 4.1.
3. `github`: `gh pr merge <pr> --<merge_strategy> --delete-branch`. If GitHub refuses because mergeability is still being computed, wait briefly and retry once. Any other refusal (branch protection, a required review) is a **stop**: show the error. Never bypass protection (`--admin`).
4. Clean up, without asking; the merge has landed, so nothing is lost: delete the local branch if it still exists (`git branch -D <branch>`, which a squash merge requires), delete the remote branch if it still exists (`git push origin --delete <branch>`), `git fetch --prune` if a remote exists, and sync the main checkout's `<integration_branch>` (`git pull --ff-only` only if it has an upstream).
5. If the settings block sets `post_merge`, run it from the main checkout and include its output in the report. A failure is reported plainly; the merge stands.
6. If `test_command` is empty and step 1 ran a command from the plan that now works on `<integration_branch>`, offer once, in the report, to set `test_command` to it. Only on an explicit yes, edit the settings block in `AGENTS.md` on `<integration_branch>` in the main checkout, commit `chore: set test_command in Landmark settings`, and push if it has an upstream. Never change a settings key unasked.

### 5. Report

Tell the user: PR link (or merge result), the merge commit when shipped, test and coverage results, check results, `post_merge` output, what was cleaned up, and anything skipped and why.

With `manual_review: deployed`, this is the run's hand-over, so it is the full report as well: minor deviations from the plan first (from **Implementation notes**), then what changed (by plan step), review findings fixed (with commits), deferred `nit`s and unrelated findings (offer `landmark-issue` for the ones worth opening), and the manual-test steps from the plan's **Testing** section, written for the deployed environment. Problems the user then finds are new work: `landmark-issue`, or the quick lane if they say so.

Never open the `<integration_branch>` → `<default_branch>` PR here; that merge is a human decision and belongs to `landmark-release`, which the user starts.

