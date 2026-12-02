---
name: landmark-init
description: Bootstrap a repository for the Landmark process. Initializes Git if needed, ensures the production and integration branches, creates docs/plans/, and adds or updates the Landmark settings block and process section in AGENTS.md. Idempotent; safe on existing repos. Use when the user says "init landmark", "set up landmark here", or a landmark skill reports the repo is not initialized.
---

# landmark-init

Bootstrap the current repository for the Landmark process. Run once per repo; re-run to upgrade the recorded version.

## Rule

If any step cannot be completed as written, stop, say exactly what is missing, and offer the documented alternative. Do not improvise.

## Steps

### 1. Check tools

- `git --version` must succeed and report 2.5 or newer (the recommended workspace is a Git worktree). If not: **stop**. Tell the user that older Git cannot create worktrees and offer the documented alternatives: upgrade Git, or continue and use `workspace: in-place` (work in the main checkout) for every unit of work.
- `gh` is tested in step 3, once the remote is known.

### 2. Ensure a repository

- Not inside a Git repository → `git init -b main`. If `-b` is unsupported (Git < 2.28), run `git init` then `git symbolic-ref HEAD refs/heads/main`. Tell the user you initialized Git and why (Landmark requires all work to be versioned).
- Already inside one → do nothing here. Note the current branch. If there are uncommitted changes, warn the user and proceed without touching them.

### 3. Test the remote and `gh` access

When a Git remote exists, `gh` is the interface to it for the rest of the process. Verify that it works now, while the user is present to fix it. On a re-run where `AGENTS.md` already has a settings block, test only if its `issue_tracker` is `github`; a stored `file` stands.

- `git remote -v`. Use `origin`; if there is no `origin` but other remotes, ask which one.
- No remote → skip the test; `issue_tracker` will be `file`. Tell the user why.
- Remote host is not GitHub (e.g. `gitlab.com`, `bitbucket.org`) → skip the test; `issue_tracker` will be `file`. Tell the user why.
- Otherwise run all three, in order, against the remote's host and `<owner>/<repo>`:
  1. `gh --version`
  2. `gh auth status --hostname <host>`
  3. `gh repo view <owner>/<repo>`
- All pass → `gh` is verified.
- Any fails → **stop**. Show which check failed and its output. Offer: fix it (install `gh`, run `gh auth login`, or create the repository on the remote) and re-run init; or explicitly choose `issue_tracker: file` for this repo. Do not pick for the user and do not continue with `github` unverified.

### 4. Determine settings

If `AGENTS.md` already has a `## Landmark settings` block, read it; those values stand and only `version` will change, plus any keys missing from it (an older block). Ask for the missing keys in one batch, using the questions below that apply; an empty answer keeps today's behavior. If `test_command` or `coverage_command` is empty in that block, include it in the batch with the built-in offer from questions 2–3. Otherwise ask the user, in one batch:

1. **Branching** — `gitflow` (`main` + `dev`, the default) or `trunk` (one branch)?
2. **`test_command`** — how to run the test suite. If the project already defines one (a `test` script in `package.json`, a `Makefile` `test` target, …), suggest it. If it has none, offer the runner that ships with the language toolchain the repository already uses, so nothing has to be installed, and preselect it: `node --test` (Node.js), `bun test` (Bun), `deno test` (Deno), `go test ./...` (Go), `cargo test` (Rust), `python -m unittest discover` (Python), `dotnet test` (.NET), or the equivalent built-in for another language. Identify the language from the manifest and source files you see, confirm the toolchain is installed (`<tool> --version`), and run the command once; report the result, and say so plainly when it fails only because there are no tests yet (the first plan can add them). Never offer a runner that needs a new dependency; when the toolchain has no built-in runner, say so and leave the answer empty. The user can accept, change, or clear the suggestion; write it only if they accept.
3. **`coverage_command`** — optional. Offer it the same way, only where the toolchain has coverage built in: `node --test --experimental-test-coverage`, `bun test --coverage`, `deno test --coverage`, `go test -cover ./...`. Where it has none (Rust, Python's standard library, …), say so, name the dependency the usual tool would need, and leave it empty; init does not add dependencies.
4. **`dev_environment`** — the command that rebuilds and starts local services, if any. It should honor `PORT` (and `HOST`) from its environment, because Landmark runs one per worktree and picks a free port; say so if the command the user gives does not. And **`dev_seed`** — optional command that loads test data into the running environment.
5. **`manual_test_url`** — optional; may contain `{port}` and `{host}`, filled in with what was actually used (e.g. `http://localhost:{port}`).
6. **Repo defaults** — optional; each empty value means the question is asked per unit of work. `default_mode` (`interactive` | `automated`), `default_workspace` (`worktree` | `in-place`), and `default_manual_review` (`local` when `dev_environment` is set; `deployed`, meaning the user tests after the merge and plan approval also approves the merge, for automated mode; or `none`).
7. **`worktree_setup`** — optional command run in every new worktree to provision untracked files (dependencies, `.env`). Suggest one from the lockfile you see (`npm ci`, `pnpm install --frozen-lockfile`, `bun install --frozen-lockfile`, …); never invent one without a lockfile or manifest to base it on.
8. **`ship`** — `pr` (default: filing opens the PR and it waits for the user) or `merge` (the user's review sign-off also merges the PR and cleans up the worktree and branches). And **`post_merge`** — optional command run after Landmark merges into the integration branch, e.g. one that waits for the deploy pipeline and prints the published artifact.
9. **`version_command`** — gitflow only, optional: the command `landmark-release` runs to bump the version, with `{version}` in it (e.g. `npm version {version} --no-git-tag-version`). Suggest one from the manifest you see; empty means the release edits the version files directly.

Derive the rest:

- `default_branch` — the repo's existing production branch name. Use `main` if it exists or the repo is new. If the repo uses another name (e.g. `master`), **do not rename it**; ask whether to treat it as production and record that name.
- `integration_branch` — `dev` under gitflow; the same value as `default_branch` under trunk.
- `issue_tracker` — `github` if step 3 verified `gh` access to a GitHub remote; `file` if there is no remote or it is not on GitHub (or the user explicitly chose `file` after a step 3 failure). Tell the user which and why.
- `merge_strategy` — `squash` unless the user says otherwise.

### 5. Write the files

**`docs/plans/`** — create it, with a `.gitkeep` if empty.

**`AGENTS.md`** — read `assets/AGENTS.md` in this skill's directory, then:

- no `AGENTS.md` → copy the asset in full;
- exists without a `## Landmark settings` section → append from that heading to the end of the asset (the settings block and the process section), leaving existing content untouched;
- exists with a settings block → update `version` in the block and append any missing keys (with the answers from step 4, empty when unanswered) at the end of the block. Leave existing keys and their values untouched, except an empty `test_command` or `coverage_command` whose built-in offer the user accepted in step 4, which takes the accepted value. Then make sure the process section is current: if the `<!-- landmark:process:begin` and `<!-- landmark:process:end -->` markers both exist, replace everything from the begin marker through the end marker with the asset's; if neither exists, insert the asset's process section (begin marker through end marker) directly after the settings section, before the next heading or at the end of the file. Never touch anything outside the markers. Only one of the two markers present → **stop** and ask; do not guess where the section ends.

Fill every key in the settings block from step 4. Write all keys explicitly, including `branching` and `integration_branch`; downstream skills read them literally. The process section is copied verbatim; do not edit or summarize it.

**`CLAUDE.md`** — if absent, create it containing exactly `@AGENTS.md`. If present without a reference to `AGENTS.md`, append the line and tell the user. Other harnesses read `AGENTS.md` directly; create nothing else harness-specific.

**`docs/ISSUES.md`** — do not create it here. `landmark-issue` creates it on first use in file mode.

### 6. Commit and create branches

1. If the integration branch exists, check it out (sync it first: `git pull --ff-only` only if it has an upstream). Otherwise stay on `default_branch`.
2. Commit the bootstrap: `chore: initialize Landmark <version>`. On a brand-new repo this is the first commit.
3. Under gitflow, if `dev` does not exist: `git checkout -b dev` from the branch you just committed on. If a remote exists, `git push -u origin dev`.
4. Return to the branch the user was on, if it was something else.

### 7. Report

Tell the user:

- whether Git was initialized,
- which branches exist and which is the integration branch,
- the settings block as written,
- whether the `## Landmark process` section was added, replaced, or left as is,
- what `issue_tracker` was chosen and why, including the result of the `gh` access test when a remote exists.

Then offer: "Start with `landmark-issue` to capture the first unit of work?"
