---
name: landmark-implement
description: Execute an approved Landmark plan step by step in a workspace the user chooses (a dedicated Git worktree, in place on the feature branch, or directly on an existing branch such as dev) — one commit per step, plan checkboxes ticked as you go, deviations agreed before proceeding. Use when the user says "implement", "build it", "start the plan", or a plan has status approved or implementing.
---

# landmark-implement

Work the plan. Do not redesign it.

## Preconditions

1. Read the `## Landmark settings` block in `AGENTS.md`. If absent, **stop** and suggest `landmark-init`.
2. Locate the plan: the one the user named, or the single plan in `docs/plans/` with `status: approved` or `implementing`. If there are several, ask which. If there are none, **stop** and suggest `landmark-plan`.
3. Validate `status`:
   - `approved` → fresh start.
   - `implementing` → resume at the first unchecked step.
   - anything else → **stop** and explain what phase the plan is in.
4. Resolve the workspace. `<branch>` is the plan's feature branch; `<path>` is `../<repo>.worktrees/<branch with / replaced by ->`, a sibling of the main checkout (`<repo>` is its directory name). `workspace` is from the plan's frontmatter.
   - `workspace` is empty → **ask** the user, with one question:
     - **worktree** (recommended): a dedicated Git worktree on `<branch>`; the main checkout stays on `<integration_branch>`. Needs Git 2.5+; a fresh worktree has only tracked files, so untracked dependencies and `.env` may need provisioning.
     - **in-place**: `<branch>` in the main checkout. Nothing to create and untracked files are already there, but the main checkout stays off `<integration_branch>` until the work is merged.
     - **existing-branch**: commit directly to a branch that already exists, with no feature branch worked on and no PR: `<integration_branch>` (suggest this), `<default_branch>`, or another the user names. Tell the user the trade-offs: no PR review, and each step lands on the branch as it is committed. If it is `<default_branch>` and differs from `<integration_branch>`, it also skips the integration → production gate: require the user to confirm by naming the branch, and ask again if they do not.

     Keep the answer until you are in the workspace, then set `workspace:` (and `work_branch:`) in the plan there, so the edit never dirties the main checkout before a worktree exists. For `worktree` and `in-place` it is committed in step 1; for `existing-branch` it is committed by the start procedure below. In automated mode the plan phase already asked, so this branch applies only to plans that predate it.
   - `workspace: worktree`:
     - `git worktree list --porcelain` already lists `<branch>` → use that worktree.
     - Otherwise: if `<branch>` does not exist locally, `git fetch` and try again; if still missing, **stop**. If the main checkout (first entry of `git worktree list`) has `<branch>` checked out, **stop** and ask when it has uncommitted changes; otherwise `git checkout <integration_branch>` there, because a branch can be checked out in only one place. Then `git worktree add <path> <branch>`.
     - If `git worktree` is unavailable (Git older than 2.5), **stop**; the documented alternatives are `in-place` and `existing-branch`, which the user must choose.
   - `workspace: in-place`: the workspace is the main checkout. If `git worktree list --porcelain` shows `<branch>` checked out in a linked worktree, **stop** and ask: the plan says in-place but a worktree exists. If the main checkout is not on `<branch>`: **stop** and ask when it has uncommitted changes; if `<branch>` does not exist locally, `git fetch` and try again, and if still missing **stop**; otherwise `git checkout <branch>`.
   - `workspace: existing-branch`: the workspace is the main checkout, on `work_branch`. Run the start procedure: (1) **stop** and ask if the main checkout has uncommitted changes; (2) **stop** if `work_branch` is checked out in a linked worktree; (3) if `work_branch` does not exist locally, `git fetch` and try again, and if still missing **stop**; `git checkout <work_branch>`, then `git pull --ff-only` only if it has an upstream; (4) if `git cat-file -e <work_branch>:docs/plans/<plan file>` succeeds, the start procedure has already run: this is a resume, so skip (5) and (6) and read the plan from the copy now on `work_branch`; (5) `base` = `git rev-parse HEAD`; (6) bring the plan over from the feature branch: `git checkout <branch> -- docs/plans/<plan file>`; set `workspace`, `work_branch`, and `base` in that copy and commit `docs: plan for #<n> — <title>`. From here on the plan is the copy on `work_branch`; leave `<branch>` untouched.
5. Do all remaining work in the workspace: run every command with it as the working directory (for `worktree`, never in the main checkout). If it has uncommitted changes, **stop** and ask. If tests or `dev_environment` fail in a fresh worktree because untracked files (dependencies, `.env`) are missing, **stop** and ask how to provision them; `in-place` and `existing-branch` avoid this.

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

### 4. Keep the dev environment honest

- `manual_review: false` (or `dev_environment` empty): never run `dev_environment`. Give no per-step manual-test instructions beyond what the plan's **Testing** section says.
- `manual_review: true`, `mode: automated`: do not start it mid-run; nobody is watching. `landmark-review` brings it up once, at the hand-over.
- `manual_review: true`, `mode: interactive`: run `dev_environment` after any step that changes runtime behavior, so the user can poke at it. After each such step, give short manual-test instructions: what to open (`manual_test_url` if set), what to do, what they should see. Seeding a local database for a specific scenario is fine and should be described. If the command fails, **stop** and report; do not continue implementing against a broken environment without the user saying so.

### 5. Finish

When every step is ticked:

1. Run the full `test_command` (or the plan's stated check). If it fails, fix on the branch (commit as `fix: ... (#<n>)`) before proceeding.
2. Set `status: implemented`. Commit: `docs: #<n> implemented`.
3. Do **not** open a PR. Do **not** remove the worktree (if any); review and filing use the workspace. For `existing-branch`, the plan's feature branch is left as it is; filing offers to delete it.
4. **Interactive:** report the workspace (worktree path or "main checkout"), what changed (by step), test results, and manual-test steps; offer "Run `landmark-review`?". **Automated:** do not stop to report or offer; continue straight into `landmark-review` (invoke it if the harness lets skills call skills; otherwise **stop** and tell the user that running `landmark-review` is the one step left). The what-changed report is given at the review hand-over.
