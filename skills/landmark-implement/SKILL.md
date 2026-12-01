---
name: landmark-implement
description: Execute an approved Landmark plan step by step in a workspace the user chooses (a dedicated Git worktree, or in place on the feature branch) — one commit per step, plan checkboxes ticked as you go, deviations agreed before proceeding. Use when the user says "implement", "build it", "start the plan", or a plan has status approved or implementing.
---

# landmark-implement

Work the plan. Do not redesign it.

## Preconditions

1. Read the `## Landmark settings` block in `AGENTS.md`. If absent, **stop** and suggest `landmark-init`.
2. Locate the plan: the one the user named, or the single plan with `status: approved` or `implementing`. Plans in flight live on their feature branches, so look in `docs/plans/` on `<integration_branch>` and in the plan file each local `feature/`, `fix/`, `chore/`, or `docs/` branch adds (`git diff --name-only <integration_branch>...<branch> -- docs/plans/`, read from the branch tip; the branch copy wins over the integration branch's). If there are several, ask which. If there are none, **stop** and suggest `landmark-plan`.
3. Validate `status`:
   - `approved` → fresh start.
   - `implementing` → resume at the first unchecked step.
   - anything else → **stop** and explain what phase the plan is in.
4. Resolve the workspace. `<branch>` is the plan's feature branch; `<path>` is `../<repo>.worktrees/<branch with / replaced by ->`, a sibling of the main checkout (`<repo>` is its directory name). `workspace` is from the plan's frontmatter.
   - `workspace` is empty → use `default_workspace` from the settings block if it is set (say so); otherwise **ask** the user, with one question:
     - **worktree** (recommended): a dedicated Git worktree on `<branch>`; the main checkout stays on `<integration_branch>`. Needs Git 2.5+; a fresh worktree has only tracked files, so untracked dependencies and `.env` may need provisioning.
     - **in-place**: `<branch>` in the main checkout. Nothing to create and untracked files are already there, but the main checkout stays off `<integration_branch>` until the work is merged.

     Keep the answer until you are in the workspace, then set `workspace:` in the plan there, so the edit never dirties the main checkout before a worktree exists; it is committed in step 1. `landmark-plan` records the workspace when it creates the branch, so this branch applies only to plans that predate it.
   - `workspace: existing-branch` → **stop**: that value comes from Landmark 0.1 and is no longer supported; its current plan copy is on the plan's `work_branch`. Offer the user two ways on: finish it on that branch through the quick lane (on their explicit instruction), or re-plan the remaining work.
   - Any other value than `worktree` or `in-place` → **stop**: say the value is not a Landmark workspace and ask the user to pick one of the two; record the answer as above.
   - `workspace: worktree`:
     - `git worktree list --porcelain` already lists `<branch>` → use that worktree.
     - Otherwise: if `<branch>` does not exist locally, `git fetch` and try again; if still missing, **stop**. If the main checkout (first entry of `git worktree list`) has `<branch>` checked out, **stop** and ask when it has uncommitted changes; otherwise `git checkout <integration_branch>` there, because a branch can be checked out in only one place. Then `git worktree add <path> <branch>`, and run `worktree_setup` in it when the settings block sets one (a failure is a **stop**).
     - If `git worktree` is unavailable (Git older than 2.5), **stop**; the documented alternative is `in-place`, which the user must choose.
   - `workspace: in-place`: the workspace is the main checkout. If `git worktree list --porcelain` shows `<branch>` checked out in a linked worktree, **stop** and ask: the plan says in-place but a worktree exists. If the main checkout is not on `<branch>`: **stop** and ask when it has uncommitted changes; if `<branch>` does not exist locally, `git fetch` and try again, and if still missing **stop**; otherwise `git checkout <branch>`.
5. Do all remaining work in the workspace: run every command with it as the working directory (for `worktree`, never in the main checkout). If it has uncommitted changes, **stop** and ask. If tests or `dev_environment` fail in a fresh worktree because untracked files (dependencies, `.env`) are missing, **stop** and ask how to provision them; `in-place` avoids this. When `worktree_setup` is empty and the user's answer is a command, offer once to record it as `worktree_setup`; only on an explicit yes, edit the settings block in `AGENTS.md` on `<integration_branch>` in the main checkout and commit `chore: set worktree_setup in Landmark settings` there (push if it has an upstream). Never change a settings key unasked.

## Rule

If a step cannot be done as planned, or a required tool is missing, stop and say so. Do not improvise a workaround or quietly change the design.

## Steps

### 1. Mark in progress

Set `status: implementing` in the plan frontmatter (and `workspace:` if it was just chosen and is not already committed). Commit: `docs: start implementing #<n>`.

If `test_command` is empty, say so once now. The plan's **Testing** section then defines how each step is checked; follow it.

### 2. Work each step, in order

For each unchecked item under **Steps**:

1. Re-read the plan's **Design** and **Decisions** for anything that bears on this step.
2. Implement it. Follow the patterns the plan's **Context** identified.
3. Run the relevant tests (`test_command`, scoped to the affected area where the runner allows; or the plan's stated check if there is no runner). A failing test the step was supposed to make pass is a bug in the step, not a reason to skip the test.
4. Tick the checkbox in the plan file.
5. Commit the code **and** the plan edit together:

   ```
   <type>: <summary> (#<n> step <i>/<total>)
   ```

   One step, one commit. Do not batch steps. Do not split a step across commits unless the plan is amended to split the step.

### 3. The deviation rule

If, during a step, the plan turns out to be wrong or incomplete — a hook point does not exist, a decision conflicts with reality, a step is much larger than it looked:

1. **Stop** before writing further code.
2. Explain the problem and propose an amendment: changed design, changed steps, or a decision to revisit.
3. Get the user's agreement.
4. Update the plan: edit the affected sections and add an entry under **Implementation notes** (what changed, why, date).
5. Commit `docs: amend plan for #<n> — <reason>`, then continue.

Never silently diverge from the plan. The plan is what reviewers will check the diff against.

**Minor deviations in automated mode.** In `mode: automated`, a deviation is *minor* when it changes none of these: a **Decision**, the Goal or a **Non-goal**, an interface or data shape the **Design** describes, the project's dependencies (nothing added, removed, or upgraded), and the **Steps** list (no step added, removed, merged, or split). Examples: a scratch tool swapped for another that is not committed to the project; the order of two calls inside a step; a detail the plan left open. A minor deviation does not stop the run: add a dated entry under **Implementation notes** (what differs from the plan, and why), commit it with the step, and continue. Every minor deviation is listed at the top of the hand-over report. When in doubt, it is not minor: stop as above. In `mode: interactive`, every deviation stops.

### 4. Keep the dev environment honest

`manual_review` is `local`, `deployed`, or `none` (a plan written before these values says `true`, read as `local`, or `false`, read as `none`).

- `none` or `deployed` (or `dev_environment` empty): never run `dev_environment`. Give no per-step manual-test instructions beyond what the plan's **Testing** section says.
- `local`, `mode: automated`: do not start it mid-run; nobody is watching. `landmark-review` brings it up once, at the hand-over.
- `local`, `mode: interactive`: run `dev_environment` after any step that changes runtime behavior, so the user can poke at it. Run it from the workspace as a full restart (stop the server already running for this workspace, then start it again, rebuilding; never rely on hot reload), with `PORT` (and `HOST`) set in its environment; pick a free port if the usual one is taken, and use `HOST=0.0.0.0` with the machine's LAN address when the user tests from another device. Run `dev_seed` after it starts when the settings block sets one. After each such step, give short manual-test instructions: the URL actually used (`manual_test_url` with `{port}` and `{host}` filled in, or `http://localhost:<port>`), which data the server uses, what to do, what they should see. Seeding a local database for a specific scenario is fine and should be described; a script for it lives in the workspace or a temporary directory outside the repository, never in `../<repo>.worktrees/` or the main checkout. If the command fails, **stop** and report; do not continue implementing against a broken environment without the user saying so.

### 5. Finish

When every step is ticked:

1. Run the full `test_command` (or the plan's stated check). If it fails, fix on the branch (commit as `fix: ... (#<n>)`) before proceeding.
2. Set `status: implemented`. Commit: `docs: #<n> implemented`.
3. Do **not** open a PR. Do **not** remove the worktree (if any); review and filing use the workspace.
4. **Interactive:** report the workspace (worktree path or "main checkout"), what changed (by step), test results, and manual-test steps; offer "Run `landmark-review`?". **Automated:** do not stop to report or offer; continue straight into `landmark-review` (invoke it if the harness lets skills call skills; otherwise **stop** and tell the user that running `landmark-review` is the one step left). The what-changed report is given at the review hand-over.
