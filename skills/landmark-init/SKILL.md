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

When a Git remote exists, `gh` is the interface to it for the rest of the process. Verify that it works now, while the user is present to fix it. On a re-run where `AGENTS.md` already has a settings block: a stored `github` is tested as below; a stored `file` stands and is not tested, except that with no remote the offer in 3a still applies.

- `git remote -v`. Use `origin`; if there is no `origin` but other remotes, ask which one.
- No remote → 3a.
- Remote host is not GitHub (e.g. `gitlab.com`, `bitbucket.org`) → skip the test; `issue_tracker` will be `file`. Tell the user why.
- Otherwise run all three, in order, against the remote's host and `<owner>/<repo>` (`GH_HOST` makes `gh` target that host even when it is logged in to several):
  1. `gh --version`
  2. `gh auth status --hostname <host>`
  3. `GH_HOST=<host> gh repo view <owner>/<repo>`
- All pass → `gh` is verified.
- Checks 1–2 pass and `gh repo view` cannot resolve the repository (`Could not resolve to a Repository`) → 3b.
- Any other failure → **stop**. Show which check failed and its output. Offer: fix it (install `gh`, run `gh auth login`, or create the repository on the remote) and re-run init; or explicitly choose `issue_tracker: file` for this repo. Do not pick for the user and do not continue with `github` unverified.

A GitHub repository is created only on the user's explicit yes, never on your own initiative. 3a and 3b share two procedures:

- **Switching account.** If the account that should own the repository is not the host's active one, ask before running `gh auth switch --hostname <host> --user <account>`: it changes `gh`'s active account for every use on this machine. No → **stop**; offer: switch yourself and re-run init, use the active account, or no repository (`issue_tracker: file`).
- **Creating the repository.** Every offer to create one says that the existing history of the branches init pushes (`default_branch`, and the integration branch under gitflow) will be uploaded, readable by anyone if the repository is public. Once the user accepts, ask for the **visibility**: `private`, preselected; `public`; `internal`, offered only when the owner is an organization. Run `GH_HOST=<host> gh repo create <owner>/<name> --<visibility>`, adding `--source . --remote origin` when there is no remote yet. Never pass `--push`: a new repository may have no commits yet; step 6 pushes. A failure (name taken, no permission on the organization, `internal` unavailable) → **stop**: show the output; offer another owner, name, or visibility, or no repository (`issue_tracker: file`). Then run the three checks above against `origin`; any failure is the stop above.

#### 3a. No remote: offer to create the repository

1. Run `gh --version` and `gh auth status --json hosts`. If `gh` is missing, or no host has an account with `state: success`, there is nothing to offer: `issue_tracker` will be `file`. Tell the user there is no remote and why creating one was not offered (`gh` not installed, or not logged in; `gh auth login` and a re-run would enable it).
2. Offer to create the repository; preselect **no**. With the offer, ask for the host only when several hosts have a logged-in account, and for the account only when that host has several (list them, marking the active one). Declined → `issue_tracker` will be `file`; say so.
3. **Switching account** to the chosen account.
4. **Creating the repository**, asking in the same batch as the visibility for the **owner** (the account, or one of its organizations from `GH_HOST=<host> gh org list`) and the **name** (default: the directory name).
5. On a re-run whose stored `issue_tracker` is `file`, continue with 3c.

#### 3b. The remote's repository cannot be resolved

Several accounts may be logged in, so "not found" can mean the wrong account is active. **Stop**. Show the `gh repo view` output, the host's active account, and its other logged-in accounts (`gh auth status --json hosts`), and ask which account owns `<owner>/<repo>`.

- Another account → **Switching account**, then re-run the three checks. All pass → `gh` is verified.
- The repository still cannot be resolved with the account the user confirmed → offer to create `<owner>/<repo>` from the remote URL; preselect **no**. Yes → **Creating the repository** with that owner and name.
- Declined, or the user does not confirm an account → **stop** with the alternatives above: fix it and re-run init, or explicitly choose `issue_tracker: file`.

#### 3c. Migrate open issues (re-run with a stored `file` only)

Only in the run whose 3a created the repository. Follow `references/migrate-issues.md` in this skill's directory: it decides whether the one-time migration of the open `docs/ISSUES.md` issues is offered, offers it, and creates the GitHub issues. Declined, not offered, or abandoned → the stored `file` stands.

### 4. Determine settings

If `AGENTS.md` already has a `## Landmark settings` block, read it; those values stand and only `version` will change, plus any keys missing from it (an older block), plus `issue_tracker`, which becomes `github` after a migration accepted and completed in 3c. Ask for the missing keys in one batch, using the questions below that apply; an empty answer keeps today's behavior, except for `plan_review`, where empty means `ask`. If `test_command` or `coverage_command` is empty in that block, include it in the batch with the built-in offer from questions 2–3. Otherwise ask the user, in one batch:

1. **Branching** — `gitflow` (`main` + `dev`, the default) or `trunk` (one branch)?
2. **`test_command`** — how to run the test suite. If the project already defines one (a `test` script in `package.json`, a `Makefile` `test` target, …), suggest it. If it has none, offer the runner that ships with the language toolchain the repository already uses, so nothing has to be installed, and preselect it: `node --test` (Node.js), `bun test` (Bun), `deno test` (Deno), `go test ./...` (Go), `cargo test` (Rust), `python -m unittest discover` (Python), `dotnet test` (.NET), or the equivalent built-in for another language. Identify the language from the manifest and source files you see, confirm the toolchain is installed (`<tool> --version`), and run the command once; report the result, and say so plainly when it fails only because there are no tests yet (the first plan can add them). Never offer a runner that needs a new dependency; when the toolchain has no built-in runner, say so and leave the answer empty. The user can accept, change, or clear the suggestion; write it only if they accept.
3. **`coverage_command`** — optional. Offer it the same way, only where the toolchain has coverage built in: `node --test --experimental-test-coverage`, `bun test --coverage`, `deno test --coverage`, `go test -cover ./...`. Where it has none (Rust, Python's standard library, …), say so, name the dependency the usual tool would need, and leave it empty; init does not add dependencies.
4. **`dev_environment`** — the command that rebuilds and starts local services, if any. It should honor `PORT` (and `HOST`) from its environment, because Landmark runs one per worktree and picks a free port; say so if the command the user gives does not. And **`dev_seed`** — optional command that loads test data into the running environment.
5. **`manual_test_url`** — optional; may contain `{port}` and `{host}`, filled in with what was actually used (e.g. `http://localhost:{port}`).
6. **Repo defaults** — optional; each empty value means the question is asked per unit of work. `default_mode` (`interactive` | `automated`), `default_workspace` (`worktree` | `in-place`), and `default_manual_review` (`local` when `dev_environment` is set; `deployed`, meaning the user tests after the merge and plan approval also approves the merge, for automated mode; or `none`).
7. **`plan_review`** — whether `landmark-plan` has three fresh-context reviewers critique each written plan against the code before the approval gate; findings that challenge a decision, the goal, or a non-goal come back to the user as questions before approval. `on` (every plan), `off` (never; the user can still ask for one at the gate), or `ask` (asked per unit of work). Preselect `ask`, and say why: decisions made at the plan stage shape how the software is built. Empty means `ask`.
8. **`worktree_setup`** — optional command run in every new worktree to provision untracked files (dependencies, `.env`). Suggest one from the lockfile you see (`npm ci`, `pnpm install --frozen-lockfile`, `bun install --frozen-lockfile`, …); never invent one without a lockfile or manifest to base it on.
9. **`ship`** — `pr` (default: filing opens the PR and it waits for the user) or `merge` (the user's review sign-off also merges the PR and cleans up the worktree and branches). And **`post_merge`** — optional command run after Landmark merges into the integration branch, e.g. one that waits for the deploy pipeline and prints the published artifact.
10. **`version_command`** — gitflow only, optional: the command `landmark-release` runs to bump the version, with `{version}` in it (e.g. `npm version {version} --no-git-tag-version`). Suggest one from the manifest you see; empty means the release edits the version files directly.

Derive the rest:

- `default_branch` — the repo's existing production branch name. Use `main` if it exists or the repo is new. If the repo uses another name (e.g. `master`), **do not rename it**; ask whether to treat it as production and record that name.
- `integration_branch` — `dev` under gitflow; the same value as `default_branch` under trunk.
- `issue_tracker` — `github` if step 3 verified `gh` access to a GitHub remote, including a repository created in step 3; `file` if there is no remote and no repository was created, the remote is not on GitHub, or the user explicitly chose `file` after a step 3 failure. Tell the user which and why.
- `merge_strategy` — `squash` unless the user says otherwise.

### 5. Write the files

**`docs/plans/`** — create it, with a `.gitkeep` if empty.

**`AGENTS.md`** — read `assets/AGENTS.md` in this skill's directory, then:

- no `AGENTS.md` → copy the asset in full;
- exists without a `## Landmark settings` section → append from that heading to the end of the asset (the settings block and the process section), leaving existing content untouched;
- exists with a settings block → update `version` in the block and append any missing keys (with the answers from step 4, empty when unanswered) at the end of the block. Leave existing keys and their values untouched, except an empty `test_command` or `coverage_command` whose built-in offer the user accepted in step 4, which takes the accepted value, and `issue_tracker`, which takes `github` after a completed migration in 3c. Then make sure the process section is current: if the `<!-- landmark:process:begin` and `<!-- landmark:process:end -->` markers both exist, replace everything from the begin marker through the end marker with the asset's; if neither exists, insert the asset's process section (begin marker through end marker) directly after the settings section, before the next heading or at the end of the file. Never touch anything outside the markers. Only one of the two markers present → **stop** and ask; do not guess where the section ends.

Fill every key in the settings block from step 4. Write all keys explicitly, including `branching` and `integration_branch`; downstream skills read them literally. The process section is copied verbatim; do not edit or summarize it.

**`CLAUDE.md`** — if absent, create it containing exactly `@AGENTS.md`. If present without a reference to `AGENTS.md`, append the line and tell the user. Other harnesses read `AGENTS.md` directly; create nothing else harness-specific.

**`docs/ISSUES.md`** — do not create it here. `landmark-issue` creates it on first use in file mode.

### 6. Commit and create branches

1. If the integration branch exists, check it out (sync it first: `git pull --ff-only` only if it has an upstream). Otherwise stay on `default_branch`.
2. Commit the bootstrap: `chore: initialize Landmark <version>`. On a brand-new repo this is the first commit.
3. After a completed migration in 3c, edit `docs/ISSUES.md` and commit `docs: migrate open issues to GitHub`, as `references/migrate-issues.md` step 4 says.
4. Under gitflow, if `dev` does not exist: `git checkout -b dev` from the branch you just committed on.
5. If a remote exists, push each branch it lacks (`git ls-remote --exit-code --heads origin <branch>` fails), in this order: `default_branch`, then the integration branch under gitflow, each with `git push -u origin <branch>`. Pushing `default_branch` first makes it the default branch of a repository created in step 3. A rejected push is a **stop**: show the error; never force-push.
6. Return to the branch the user was on, if it was something else.

### 7. Report

Tell the user:

- whether Git was initialized,
- which branches exist and which is the integration branch,
- the settings block as written,
- whether the `## Landmark process` section was added, replaced, or left as is,
- what `issue_tracker` was chosen and why, including the result of the `gh` access test when a remote exists,
- whether a GitHub repository was created (URL, visibility, and account) and which branches were pushed, or why creating one was not offered or was declined,
- after a repository created on a re-run with a stored `file`: the migration's mapping (`#<n> → <url>`), or why it was not offered, declined, or abandoned (with the GitHub issues to close).

Then offer: "Start with `landmark-issue` to capture the first unit of work?"
