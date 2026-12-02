# The Landmark Process

This is the canonical specification. The skills under `skills/` are its executable form; if a skill and this document disagree, fix the skill. Harnesses that cannot load skills can be given this file directly.

## 0. Principles

1. **Everything is versioned.** No work happens outside Git.
2. **Every unit of work has an issue.** Issues record *what* and *why*. Plans record *how*. The one exception is the quick lane (section 1): a change the user explicitly tells the agent to commit directly, outside the process.
3. **Decide in planning.** Big decisions are not left to be discovered during implementation. When implementation reveals the plan is wrong, the plan is amended before the code continues.
4. **Stop, don't improvise.** When a required tool is missing, or a step cannot be done as written, the agent stops, says exactly what is missing, and offers the documented alternative if one exists. The agent does not find its own workaround without the user's explicit approval.
5. **State lives in the repo.** Pipeline state is in `docs/plans/*.md` frontmatter and in Git, never in a harness's memory. Any agent in any harness can resume.
6. **Humans gate the transitions.** Plan approval, review sign-off, and the integration → production merge are human decisions. A PR is merged into the integration branch only when the user asks, or on their review sign-off when they have set `ship: merge` (section 1); under trunk branching, where the two branches are one, that is also the production merge and follows the same rule. Automated mode (section 2) removes the routine hand-offs between those gates, not the gates: plan approval starts it, review sign-off ends it, and every stop condition still stops it. The one way to give a gate in advance is `manual_review: deployed` (section 2): approving such a plan also gives the review sign-off and the merge approval, because the user has chosen to test after deployment instead of before the merge.

Shell commands in this document and in the skills are illustrative POSIX. Where the harness or OS differs, use the equivalent file and Git tools; the *effect* is the specification, not the command text.

## 1. Repository conventions

### Branches

| Branch                | Role                                                              |
| --------------------- | ----------------------------------------------------------------- |
| `default_branch`      | Production (`main` by default). Only receives merges from the integration branch, unless the user routes a change to it through the quick lane. |
| `integration_branch`  | Integration (`dev` by default). All PRs target it.                |
| `<type>/<n>-<slug>`   | One per unit of work, created off the integration branch.         |

`<type>` is one of `feature`, `fix`, `chore`, `docs`. `<n>` is the issue number. `<slug>` is a short kebab-case title. Example: `feature/42-rate-limit-login`.

**Branching models.** `branching: gitflow` (default) uses two branches as above. `branching: trunk` uses one: `integration_branch` is set to the same name as `default_branch`, and every rule below applies unchanged. Skills never special-case trunk; they only ever read `integration_branch`.

**Syncing.** "Sync the integration branch" means: `git checkout <integration_branch>`, then `git pull --ff-only` **only if the branch has an upstream**. Repos with no remote skip the pull. Before starting any new unit of work, sync the integration branch.

**Workspace.** Planning, implementation, review, and filing happen in the unit of work's workspace, which the user chooses when planning creates the branch (3.2.2) and which is recorded in the plan as `workspace`. Every phase reads that key rather than guessing. Both values work on the plan's feature branch `<type>/<n>-<slug>`, the **work branch**. A `workspace` value other than these two is a stop-and-ask: the user picks one and it is recorded. A plan written before planning recorded the workspace has it empty; implementation asks then (3.3.1).

- `worktree` (recommended): a dedicated Git worktree for the branch, so the main checkout stays on the integration branch and never has the feature branch checked out. `landmark-plan` creates the branch and the worktree together, at `../<repo>.worktrees/<type>-<n>-<slug>`, a sibling of the main checkout and never inside it (`<repo>` is the main checkout's directory name); later phases re-create it at the same path if it is missing. The main checkout is the first entry of `git worktree list`; issue-tracker edits and merges run there. Git is the record of where a worktree is (`git worktree list --porcelain`); no path is stored in the plan. A branch can be checked out in only one place, so if the main checkout has the branch checked out when a worktree is needed, it is first returned to the integration branch; if it has uncommitted changes, stop and ask. A fresh worktree contains only tracked files: if tests or `dev_environment` fail for missing untracked files (dependencies, `.env`), stop and ask how to provision them. The worktree is removed when the branch is merged. Worktrees need Git 2.5 or newer; if unavailable, stop; the alternative is `in-place`.
- `in-place`: the work happens in the main checkout with the plan's feature branch checked out (planning creates it there). If the main checkout is on another branch, check out the feature branch; if it has uncommitted changes, stop and ask. Nothing is created, so untracked files (dependencies, `.env`) are already present. The cost is that the main checkout stays off the integration branch until the work is merged, so planning or implementing another unit of work meanwhile needs a clean main checkout and a branch switch. When the branch is merged, return the main checkout to the integration branch before deleting the branch.

### Quick lane

When the user explicitly tells the agent to commit a change directly to a branch, outside the process ("commit it straight to main", "commit the fix to dev", "skip the process for this one"), the agent does so. This is the user's override of principle 2 for that one change. The agent never chooses the quick lane on its own, and one override never extends to later changes.

1. Say in one sentence what is skipped: issue, plan, review, and PR. Do not ask for confirmation; the instruction is the confirmation.
2. The target is the branch the user named, or `integration_branch` when they named none. Work in the main checkout. If it has uncommitted changes that are not part of this change, stop and ask. Check out the target; `git pull --ff-only` only if it has an upstream.
3. Make the change. Run `test_command`; when it is empty, run the checks the change warrants and say which. A failure is a stop.
4. Commit only the files of this change, subject `<type>: <summary>`, body trailer `Landmark: quick lane (user override)`.
5. Push only if the user asked for it (or asked for the change to be published). A rejected push (protected branch, behind the remote) is a stop; never force-push and never push somewhere else instead. Otherwise say the commit is local.

Quick-lane changes have no plan and no pipeline state. If the change turns out to need decisions the user has not made, stop, say so, and offer `landmark-issue` instead.

### Commits

One commit per plan step. Subject format:

```
<type>: <summary> (#<n> step <i>/<total>)
```

Example: `feature: add login attempt counter (#42 step 2/6)`. Plan edits use `docs:`. Bootstrap edits use `chore:`.

### Merges

`merge_strategy` (`squash` default, or `merge`, `rebase`) governs both how a branch is brought up to date before filing (`merge` → `git merge`; otherwise `git rebase`) and how the PR is merged. The per-step commits exist to make the PR reviewable; the integration branch history is a separate concern.

### Files Landmark owns

```
AGENTS.md           project instructions + Landmark settings block
CLAUDE.md           "@AGENTS.md" shim for Claude Code
docs/plans/         YYYYMMDD-<n>-<slug>.md — one per unit of work, always with frontmatter
docs/ISSUES.md      only when issue_tracker: file
docs/reviews/       only in user-driven review mode (see 3.2 and 3.4); removed when the review completes
```

All Landmark documents live under `docs/`. Nothing else goes in `docs/` on Landmark's account. Tools that scan `docs/plans/` treat only files with an `issue:` frontmatter key as plans.

### Settings block

`AGENTS.md` carries a fenced YAML block under `## Landmark settings`. Every skill reads it first. `landmark-init` writes every key. Other skills change a key only through a settings amendment (below).

```yaml
landmark:
  version: "0.3.0"
  branching: gitflow            # gitflow | trunk
  default_branch: main          # production branch (whatever the repo actually uses)
  integration_branch: dev       # under trunk: same value as default_branch
  issue_tracker: github         # github | file  — decided by landmark-init
  merge_strategy: squash        # squash | merge | rebase
  test_command: ""              # e.g. "npm test"; empty means none configured
  coverage_command: ""          # optional
  dev_environment: ""           # (re)build + start local services, e.g. "docker compose up -d --build"; should honor PORT and HOST
  dev_seed: ""                  # optional: load test data into the running dev environment
  manual_test_url: ""           # optional, e.g. http://localhost:{port}
  default_mode: ""              # interactive | automated; empty = ask per unit of work
  default_manual_review: ""     # local | deployed | none; empty = ask per unit of work
  default_workspace: ""         # worktree | in-place; empty = ask per unit of work
  plan_review: ""               # on | off | ask; empty = ask. on: fresh-context reviewers critique each plan before approval (3.2.8)
  worktree_setup: ""            # run in every new worktree, e.g. "npm ci"; empty = none
  ship: ""                      # pr | merge; empty = pr: merge only when asked. merge: sign-off ships (3.5.5)
  post_merge: ""                # run after Landmark merges into the integration branch; output reported
  version_command: ""           # gitflow releases: bumps the version, e.g. "npm version {version} --no-git-tag-version"
```

**Missing keys.** A key absent from the block (a block written by an older version) reads as empty. Skills never stop because an optional key is absent.

**Test commands at init.** When the project has no test or coverage command, `landmark-init` offers the runner built into the language toolchain the repository already uses (for example `node --test`, `bun test`, `deno test`, `go test ./...`, `cargo test`, `python -m unittest discover`, `dotnet test`), and that toolchain's built-in coverage where one exists (`node --test --experimental-test-coverage`, `bun test --coverage`, `deno test --coverage`, `go test -cover ./...`). It confirms the toolchain is installed and runs the command once before offering it. It never offers anything that needs a new dependency; where the toolchain has no built-in runner or coverage, it says so and leaves the key empty. The value is written only if the user accepts it. A re-run of init offers the same for a `test_command` or `coverage_command` that is still empty.

**Repo defaults.** `default_mode`, `default_manual_review`, and `default_workspace` answer the matching per-unit question without asking it. The agent states the value it applied and that it came from the repo default ("Mode: automated (repo default)"), and the user can still change it for one unit of work at the plan approval gate. A default that is not available for the unit of work (`local` without `dev_environment`, `deployed` without `mode: automated`) is not applied; the question is asked. Empty means the question is asked, as before.

**Plan review.** `plan_review` decides whether planning runs the plan review (3.2.8) before the approval gate. `on` and `off` are applied without asking and stated ("Plan review: on (repo setting)"). `ask`, and an empty or missing key, mean the question is asked for each unit of work: decisions made at the plan stage shape how the software is built, so the review is always offered unless the repo has opted in or out. The answer is recorded in the plan as `plan_review: on | off`.

**Worktree setup.** Whenever a phase creates a worktree, it runs `worktree_setup` in it (when set) before anything else; a failure is a stop. When it is empty and a check or `dev_environment` fails in a fresh worktree for missing untracked files, the stop-and-ask in Workspace applies, and the agent offers to record the user's answer as `worktree_setup`.

**Dev environment.** Whenever a phase starts `dev_environment` (only for `manual_review: local`, section 2):

- It runs from the unit's workspace, never from another checkout, and always as a full restart: stop any server already running for this workspace, then start it again, rebuilding. Never rely on hot reload after the branch has changed (an update, a merge, a rebase, a fix).
- The agent sets `PORT` (and `HOST`) in the command's environment. It picks a free port when the usual one is taken, for example by another unit's server, and reports the URL actually used: `manual_test_url` with `{port}` and `{host}` filled in, or `http://localhost:<port>`. A command that ignores `PORT` while its port is taken is a stop-and-ask.
- When the user wants to test from another device (a phone on the same network), it starts with `HOST=0.0.0.0` and gives the machine's LAN address. Features that need HTTPS (installing a PWA, some device APIs) do not work over a plain LAN address; say so.
- It says which data the server uses (a fresh database, a copy, or the user's own). When `dev_seed` is set, it runs `dev_seed` from the workspace once the environment is up. Scenario data a plan calls for is described in the plan's Testing section; a script written for it lives in the workspace (committed if the plan includes it) or in a temporary directory outside the repository, never in `../<repo>.worktrees/` or the main checkout.
- The server is stopped when the unit of work ships (3.5.5), together with anything started only for it (a throwaway database container).

**Settings amendments.** A skill other than `landmark-init` may propose setting one key when the user shows a standing preference: they say so ("always use worktrees"), or the last three plans in `docs/plans/` record the same answer to the question the key would answer. Propose it at most once per unit of work, name the key and value, and write it only on an explicit yes. The edit goes to the integration branch through the procedure below, committed as `chore: set <key> in Landmark settings`. A declined proposal changes nothing.

**GitHub access.** When the repository has a GitHub remote, `gh` is the interface to it: issues, labels, comments, and PRs all go through `gh`, never raw API calls, `curl`, or browser steps. `landmark-init` therefore tests access whenever a remote exists: `gh auth status` for the remote's host, then `gh repo view` for the remote's repository. If either fails, init stops and offers the alternatives: fix it (install `gh`, authenticate, or create the remote repository) and retry, or explicitly choose `issue_tracker: file` with the user's approval. Init never falls back to `file` silently.

**Which account.** `gh` can be logged in to several hosts and several accounts per host; only the active account of a host is used. When the account matters (creating a repository, or a remote whose repository `gh repo view` cannot resolve), init lists the logged-in accounts and asks which one owns the repository. It runs `gh auth switch --hostname <host> --user <account>` only on the user's yes, because that changes `gh`'s active account everywhere, and re-tests afterwards.

**Creating the repository.** Init creates a GitHub repository only on the user's explicit yes, never on its own initiative:

- *No remote, `gh` logged in to a host.* Init offers to create the repository. It asks for the host (only when `gh` is logged in to several), the account (only when the host has several), the owner (the account or one of its organizations), the name (default: the directory name), and the visibility (`private` preselected; `public`; `internal` only for an organization). The offer says that the branch's existing history will be uploaded. On a yes it runs `gh repo create <owner>/<name> --<visibility> --source . --remote origin` without pushing, then runs the access test above. The production and integration branches are pushed after the bootstrap commit. Declined, or `gh` missing or not logged in → `issue_tracker: file`, with the reason. This applies on a first run and on a re-run whose stored `issue_tracker` is `file`.
- *GitHub remote whose repository cannot be resolved.* Init stops and clarifies which account owns the repository (above). Only once the user has confirmed the account does it offer to create `<owner>/<repo>` from the remote URL, asking only the visibility, with the same history warning.

**Migrating issues.** A re-run that creates the repository while the stored `issue_tracker` is `file` offers, once, to move the open issues in `docs/ISSUES.md` to GitHub Issues. It is not offered while any unit of work is in flight, because plans and branches carry file-tracker issue numbers and GitHub assigns its own; init names the units, and the tracker stays `file`. Accepted: each open issue is created on GitHub with its type label, current state, desired state, and workflow, and its `docs/ISSUES.md` entry moves to **Closed** with `Status: moved` and a `Moved to:` link; `issue_tracker` becomes `github`, the one key a re-run changes. Declined: `issue_tracker` stays `file`, and the new remote is used only for pushing. A failed `gh issue create` stops the migration: the user retries the remaining issues, or abandons it, leaving `docs/ISSUES.md` and the tracker unchanged; init then lists the GitHub issues already created, for the user to close.

`issue_tracker` is `github` when the remote exists and the access test passes; it is `file` when there is no remote and no repository was created, or the remote is not on GitHub. A re-run keeps a stored value, except that an accepted migration turns `file` into `github`. Downstream skills key on this value and never re-detect.

### The process section

`AGENTS.md` is the one file every harness loads at session start, so it carries the process itself, not only configuration. Below the settings block, `landmark-init` writes a `## Landmark process` section delimited by `<!-- landmark:process:begin -->` and `<!-- landmark:process:end -->` markers. It states that the process applies to every change, maps plan `status` to the next skill, and restates the non-negotiables: no code without an approved plan, the human gates, the branch and workspace rules, the plan review, one commit per step, `gh` for GitHub, and stop-don't-improvise. This document is the source; the section in `skills/landmark-init/assets/AGENTS.md` must not drift from it.

Landmark owns everything between the markers. Re-running init replaces it, so project instructions go outside it. Skills still read only the settings block.

### Committing to the integration branch from elsewhere

Four kinds of edit go directly to the integration branch rather than through a PR: the `landmark-init` bootstrap, settings amendments, `docs/ISSUES.md` edits, and a release's version bump and sync-back merge (3.6). They are configuration, tracker, and release state, not feature work. Run the procedure in the main checkout, never inside a linked worktree (the integration branch is normally checked out in the main checkout, and a branch cannot be checked out twice). The procedure, used whenever the main checkout is not already on the integration branch:

```
git stash --include-untracked        # only if the working tree is dirty
git checkout <integration_branch>
<make the edit>
git commit -m "docs: ..."
git push                             # only if the branch has an upstream
git checkout -                       # back to the previous branch
git stash pop                        # only if stashed
```

Feature branches pick the change up when they are brought up to date at filing.

## 2. Pipeline state

The plan file's frontmatter is the state machine. It is the **only** place phase state lives; `docs/ISSUES.md` records only `open` / `done`.

| `status`       | Set by                       | Meaning                                       | Next                 |
| -------------- | ---------------------------- | --------------------------------------------- | -------------------- |
| `draft`        | plan                         | Written, awaiting approval                    | user reviews plan    |
| `approved`     | plan (after user approves)   | Ready to build                                | implement            |
| `implementing` | implement                    | Steps in progress                             | resume implement     |
| `implemented`  | implement                    | All steps committed                           | review               |
| `in-review`    | review                       | Reviewers running or findings unresolved      | resume review        |
| `reviewed`     | review (after user sign-off) | Findings resolved, manually tested (or, with `manual_review: deployed`, sign-off given at plan approval) | file |
| `filed`        | file                         | PR open or merged, or local "PR" accepted and merged | merge / done |
| `abandoned`    | user                         | Dropped; branch may be deleted                | —                    |

Every skill validates the incoming status before acting. A mismatch is a stop-and-ask, not a reason to guess.

**Where plans live.** A plan is committed on its feature branch and reaches the integration branch only when that branch is merged. Reading state therefore means reading `docs/plans/` on the integration branch **and** the plan each local work branch (`feature/`, `fix/`, `chore/`, `docs/`) adds, where the branch copy is the current one. `filed` is resolved against the tracker: a plan whose PR is merged (`gh pr view`), or whose `file`-tracker issue is closed, is **done**; a `filed` plan with `pr: ""` means filing was interrupted, and `landmark-file` resumes it without opening a second PR.

**In flight.** A unit of work is in flight from planning until it is done or `abandoned`. `landmark-issue` and `landmark-plan` open by listing the units in flight in one line (status and workspace), so unfinished work stays visible when new work starts; `landmark-plan` also says so when it switches the main checkout away from an in-flight `in-place` branch, whose work is then no longer visible in the main checkout. `landmark-status` reports units in flight, done units, and leftover worktrees and branches.

### Workflow mode

These plan frontmatter keys record how a unit of work runs. The issue phase asks for `mode` and `manual_review`; the plan phase asks for `workspace` when it creates the branch (see Workspace in section 1), and for `plan_review` in the same batch (see Plan review in section 1). A repo default or setting (section 1, Settings block) answers any of them without asking. The plan phase copies the issue's answers into the plan and confirms them at the approval gate.

- `mode: interactive | automated` (default `interactive`).
- `manual_review: local | deployed | none` — when and where the user tests by hand.
  - `local`: at the review hand-over, the agent brings up `dev_environment` on the reviewed branch and waits for the user's sign-off. Needs `dev_environment`.
  - `none`: no dev server is started; the hand-over gives manual-test steps and waits for the sign-off.
  - `deployed`: the user tests after the change is merged and deployed, in their own environment. Needs `mode: automated`. There is no hand-over before the merge: approving the plan gives the review sign-off and the merge approval in advance (principle 6), so the run continues through filing and shipping (3.5.5), still stopping at every stop condition, and hands over after the merge with the manual-test steps for the deployed environment. Problems found there are new work: an issue, or the quick lane if the user says so.

  The agent never starts `dev_environment` unless the value is `local`. Plans written before these values existed say `true` (read as `local`) or `false` (read as `none`).
- `workspace: worktree | in-place` — chosen and recorded by the plan phase when it creates the branch (3.2.2). Empty only in plans that predate this; implementation then asks (3.3.1).
- `plan_review: on | off` — whether the plan review (3.2.8) runs before approval. Set by the plan phase from the `plan_review` setting or the user's answer. A plan without the key (written before this setting existed) reads as `off`.

**Interactive** is the process as written in section 3: each phase ends by offering the next, and the user decides on each review finding.

**Automated.** After the user approves the plan, implementation, review, and the fixes for related review findings run back to back, with no offers, confirmations, or per-finding questions. The human is next involved at the manual-review hand-over (3.4.6), with the finished, reviewed branch in front of them, or earlier at a stop condition. Automated mode:

- does **not** suppress stop conditions. The deviation rule (3.3.4; minor deviations, as defined there, are recorded and do not stop), a missing required tool, a failing test that cannot be fixed on the branch, a dirty worktree, and every other stop in the skills still stop the run, name what is missing, and wait for the user. The run resumes from plan state.
- never approves a plan or signs off a review on its own. After the hand-over the user signs off (3.4.7), and filing follows only on their request. The exception is `manual_review: deployed`, whose sign-off and merge approval the user gave with the plan approval: the run files and ships without stopping, and the hand-over comes after the merge.
- cannot use the user-driven review alternative (3.4.2b), which needs the human mid-run. The plan phase therefore checks review capability before the user approves (3.2.9), so the user is not pulled back in once the run is under way. The plan review (3.2.8) is not part of the run: it happens before approval, while the user is present, in both modes.
- chains by invoking the next skill. A harness that cannot call skills from skills stops at each hand-off and tells the user the one command left (`landmark-implement`, then `landmark-review`, and with `manual_review: deployed`, `landmark-file`); the run resumes from plan state.

## 3. Phases

### 3.1 Issue

**Purpose:** record current state and desired state. Nothing more.

- **Entry.** A change request with no matching issue starts this phase directly: draft the fields from the request and ask for what is missing in one batch. Do not stop to name the phase and offer it; the user asking for the change is the request to start.
- Ask only what is needed to fill in: title, type, current state, desired state, and the two workflow choices below.
- Check for duplicates (`gh issue list --search`, or search `docs/ISSUES.md`).
- No codebase research, no architecture, no solutioning. That is planning's job.
- `github` → `gh issue create`, creating the type label if it does not exist. `file` → append to `docs/ISSUES.md` and commit to the integration branch (procedure above).
- **Workflow choices**, asked in the same batch as the fields. *Mode:* `interactive` (default) or `automated` (section 2). *Manual review:* `local` (offered only when `dev_environment` is set), `deployed` (offered only with `mode: automated`), or `none` (section 2). When `none` is the only option, it is recorded without asking. Either is not asked when its repo default (`default_mode`, `default_manual_review`) is set and available; the default is applied and stated. The answers are recorded in the issue (GitHub: a `## Workflow` section in the body; file: the `Mode` and `Manual review` fields) and carried into the plan.

`docs/ISSUES.md` format:

```markdown
# Issues

Next ID: 3

## Open

### #2 — <title>
- **Type:** feature
- **Status:** open            # open | done | moved
- **Opened:** YYYY-MM-DD
- **Current state:** ...
- **Desired state:** ...
- **Mode:** interactive       # interactive | automated
- **Manual review:** none     # local | deployed | none
- **Plan:** docs/plans/...    # set by the plan phase
- **Moved to:** <url>         # only with Status: moved (issues migrated to GitHub)

## Closed
```

### 3.2 Plan

**Purpose:** make every significant decision before any code is written.

1. Require an issue number. If none exists, stop and have the issue phase run first.
2. Sync the integration branch. Ask where the work happens: `worktree` (recommended) or `in-place` (Workspace, section 1), unless `default_workspace` is set, which is applied and stated. In the same batch, ask whether this plan gets a plan review (step 8), unless `plan_review` is `on` or `off`, which is applied and stated (Plan review, section 1). Create `<type>/<n>-<slug>` in that workspace: for `worktree`, create the branch from the integration branch, add its worktree, and run `worktree_setup` in it, so the main checkout stays on the integration branch; for `in-place`, create and check it out in the main checkout. The rest of planning runs in the workspace.
3. **Research pass 1.** Read the parts of the codebase the issue touches: entry points, data model, existing patterns, tests. In large repos, fan out to sub-agents if the harness supports them.
4. **Interview.** Socratic, in small batches (3–5 questions). Surface assumptions rather than confirm them. Cover at minimum: scope boundaries and non-goals; data and interface shape; failure modes and edge cases; migration / backward compatibility; test strategy; definition of done. Mode and manual review come from the issue; ask for them here only if the issue lacks them. Use the harness's structured-question tool when available.
5. **Research pass 2.** Verify the decisions from the interview against the code. Loop back to the user if something does not hold.
6. **Write the plan** from the template to `docs/plans/YYYYMMDD-<n>-<slug>.md`, with `mode` and `manual_review` from the issue and `workspace` and `plan_review` from step 2. Every to-do item must be a single committable step. Testing is part of the plan; if there is no `test_command`, the plan states how correctness will be checked instead. "Risks & open questions" should be empty or explicitly accepted.
7. Commit on the feature branch: `docs: plan for #<n> — <title>`. Record the plan path on the issue (GitHub comment, or the `Plan:` line in `docs/ISSUES.md` via the integration-branch procedure).
8. **Plan review** (only with `plan_review: on`). Independent eyes on the plan before any code exists.
   - *Capability check*, as in 3.4.2: fresh-context sub-agents if the harness has them; otherwise stop and offer (a) shell-driven, (b) user-driven, with the prompts in `docs/reviews/<plan-basename>-plan.md` (available in automated mode too: the user is present during planning), (c) same-context self-review, labeled lower-confidence, only on the user's explicit acceptance, or skipping the plan review for this unit (`plan_review: off`, the reason recorded). Record the choice as `Mode:` under the plan's "Plan review" section and commit before dispatching.
   - *Three lenses* (prompts in `skills/landmark-plan/references/plan-lenses.md`), each reviewer given only the plan path, the issue, the work branch, and the base: **A. Feasibility** — do the Context's claims hold in the code, do the hook points exist, are the steps committable and in a working order, does the plan deliver the issue's desired state. **B. Design & testing** — simpler alternatives, missed failure modes and compatibility concerns, whether the Testing section would catch breakage. **C. Security & scalability** of the design.
   - *Reconcile* as in 3.4.4 (deduplicate, resolve contradictions, verify blockers and majors that cite existing code, downgrading or dropping what cannot be confirmed; findings about the designed, not yet written behavior are judged against the plan text and kept, labeled unverified, when they hold), then classify each finding: *apply* — it touches no Decision, Goal, or Non-goal: fix it in the plan; *ask* — it challenges a Decision, the Goal, or a Non-goal: put it to the user, all such findings in one batch, and amend the plan only on their yes (the Decision row records the new reasoning), otherwise record it as *kept*; *dismissed* — wrong, with the reason.
   - Record the findings, their handling, and the user's answers under "Plan review", ending with `Outcome: <n> applied, <n> asked (<n> amended, <n> kept), <n> dismissed`, also when there were none: this line marks the run complete. A re-run the user asks for at the gate starts a `Run <k> (<date>)` subsection of its own. Delete `docs/reviews/<plan-basename>-plan.md` if it was created; commit `docs: #<n> plan review`.
   - *Resume.* A `draft` plan with `plan_review: on` whose "Plan review" section's latest run records a `Mode:` but no `Outcome:` resumes here (in mode (b), waiting for the pasted findings).
9. Present the plan with its `mode` and `manual_review`, and the outcome of the plan review when it ran (findings per class; the asked ones with the user's answers); the user may change them here. Offer: approve / revise / abandon. A revision does not re-run the plan review unless the user asks. With `plan_review: off`, the user may ask for a plan review here: set `plan_review: on`, commit, run step 8, and return to this step. In automated mode, the review mode (3.4.2) is settled before approval, because the user must not be pulled back in once the run starts: sub-agents if available, else the shell-driven or same-context alternative with the user's explicit acceptance, else switch the plan to `interactive`; record it as `Mode:` under Review. With `manual_review: deployed`, say plainly that approval also gives the review sign-off and the merge into the integration branch once checks pass, and that the user will next hear from the run after the merge or at a stop condition. `deployed` with `mode: interactive` is not a valid combination: ask the user to change one. On approval set `status: approved`, commit. Interactive: offer to start implementation. Automated: continue straight into implementation.

### 3.3 Implement

**Purpose:** execute the plan, one commit per step.

1. Require `status: approved` (or `implementing` to resume). Enter the plan's workspace (Workspace, section 1). If the plan's `workspace` is empty (a plan that predates planning recording it), ask where the work happens: (a) the plan's feature branch in a dedicated worktree (recommended); (b) the plan's feature branch in place in the main checkout. Keep the answer until you are in the workspace, then record it as `workspace:` in the plan there (committed with step 2), so that recording it never dirties the main checkout before a worktree exists.
2. Set `status: implementing`.
3. For each unchecked to-do, in order: implement; run relevant tests (or the plan's stated check when `test_command` is empty); tick the box in the plan; commit code + plan together with the step-numbered subject.
4. **Deviation rule.** If a step cannot be done as planned, stop. Propose the amendment, update the plan's "Implementation notes" and affected sections, get agreement, then continue. Never silently diverge. In automated mode, a *minor* deviation does not stop the run: one that changes no Decision, no Goal or Non-goal, no interface or data shape the Design describes, no project dependency, and no step (none added, removed, merged, or split). It is recorded as a dated Implementation notes entry in the step's commit and listed first at the hand-over. When in doubt, a deviation is not minor. Interactive mode stops for every deviation.
5. If `manual_review: local` and `mode: interactive`, bring services up after meaningful changes and give the user concrete manual-test steps. Seeding a local database for a scenario is fine. With any other value, never start `dev_environment`. In automated mode nothing is started mid-run; with `local`, the environment comes up once, at the review hand-over (3.4.6).
6. When all boxes are ticked: set `status: implemented`, commit. Interactive: summarize what changed, give the manual-test steps, and offer review. Automated: start review immediately. No PR yet.

### 3.4 Review

**Purpose:** independent eyes on the diff before it leaves the branch.

1. Require `status: implemented` (or `in-review` to resume). Work in the plan's workspace. Set `status: in-review`. The reviewed diff is `<integration_branch>...<work branch>` (`origin/<integration_branch>` when a remote exists).
2. **Capability check.** Determine whether the harness can spawn fresh-context sub-agents, and record the chosen mode in the plan's "Review" section before dispatching anything, so a resumed session knows what was started. A mode already recorded there (automated mode, at plan approval) is used without asking.
   - Sub-agents available → spawn three reviewers, one per lens, each given only: the plan path, the work branch, the base, the diff range, and its lens prompt.
   - Not available → stop and offer the documented alternatives: (a) run each lens prompt through the harness's non-interactive mode from the shell, if it has one; (b) write the prompts to `docs/reviews/<plan-basename>.md` and have the user run each in a fresh session and paste results back (not available in automated mode); (c) a same-context self-review, labeled lower-confidence, only if the user explicitly accepts it.
3. **Three lenses** (prompts live in `skills/landmark-review/references/lenses.md`):
   - **A. Plan conformance & correctness** — does the diff do what the plan says, nothing more, nothing less; logic errors; edge cases; do the tests test the behavior.
   - **B. Code quality** — test coverage gaps, cyclomatic complexity hotspots, simplification, logging (presence, level, no secrets), consistency with codebase conventions.
   - **C. Security & scalability** — input validation, authz, secrets, injection, dependency risk; N+1, unbounded growth, hot paths, concurrency, resource cleanup.
4. **Reconcile.** Deduplicate, resolve contradictions between reviewers, and classify each finding as *related to this PR* or *unrelated but important*.
5. **Present and act.**
   - Interactive: related findings → offer to fix now (each fix is a commit); unrelated findings → offer to open issues.
   - Automated: fix every related finding that is not a `nit`, each as its own commit, and re-run tests; a fix that needs a plan amendment is a deviation (3.3.4): a minor one is recorded and the run continues, any other stops the run. Nits and unrelated findings are recorded and shown at the hand-over, where the user decides whether to open issues. No per-finding questions.

   Record the reconciled list and resolutions in the plan's "Review" section. Delete `docs/reviews/<plan-basename>.md` if it was created.
6. **Manual review.** First bring the branch up to date with the integration branch (as in 3.5.3), so that what the user tests is what will be merged: if the integration branch has moved, rebase or merge per `merge_strategy`; conflicts are a stop-and-ask (they stop an automated run too); re-run `test_command` after any change, and record the update, with any conflict resolutions, in the Review section, followed by `Hand-over at: <sha>` (the branch tip the user is about to test). Then: `local`: start the dev environment (section 1: full restart from the workspace, free port, data stated, `dev_seed`); give the user the manual-test steps and the URL actually used. `none`: give the steps and say the environment is theirs. Either way, in automated mode this hand-over is where the human returns: present what changed, the findings fixed (with commits), the update from the integration branch, the deferred nits and unrelated findings, and test results. Wait. `deployed`: no hand-over here; record in the Review section that the sign-off was given at plan approval, set `status: reviewed`, and continue into filing, which ships; the full report, plus the manual-test steps for the deployed environment, comes after the merge.
7. On user sign-off: set `status: reviewed`, commit, offer filing. A request to file or ship at the hand-over ("lgtm, file and merge") is the sign-off: record it and continue straight into filing, carrying whether the user asked for the merge.
8. **Manual-review feedback.** Each problem or change the user raises while testing is sorted before any code is touched:
   - *Within the plan's scope* (a bug in what the plan delivers, or a small behavior change within the Goal that contradicts no Decision or Non-goal): fix on the branch, one commit per item (`fix: ... (#<n> manual review)`); a behavior change also gets an Implementation notes entry, the user's request being the agreement. Re-run tests, restart the dev environment, re-present what changed.
   - *Against a Decision or Non-goal, or a new capability*: a plan amendment, made only on the user's yes (3.3.4), then fixed as above.
   - *Outside the unit of work*: not folded in; offer an issue.

   The three reviewers are not re-run for these fixes unless the user asks or a fix is not small and local (a public interface or data shape, authentication, authorization, input handling, data deletion, or several modules). Then they review only the fixes, from the `Hand-over at:` commit recorded in the Review section at the hand-over. Every item is recorded in the Review section. Then back to step 6's wait.

### 3.5 File

**Purpose:** prove it, open the PR, and, when shipping, merge it and clean up.

1. Require `status: reviewed` (user may override; note the override in the plan). Work in the plan's workspace.
2. Run `test_command` and `coverage_command`. Any failure is a stop. When `test_command` is empty, run the check the plan's Testing section names instead and say so; only when the plan names no runnable check either does filing need the user's explicit confirmation to proceed. Landmark does not enforce a coverage threshold; if the coverage tool itself fails on one, that is a failure like any other. When `test_command` is empty and a command the plan named works on the integration branch after the merge, the agent offers once to set it as `test_command` (a settings amendment, section 1).
3. Bring the branch up to date with the integration branch per `merge_strategy`. After the update at the review hand-over (3.4.6) this is usually a no-op. If it changes anything, re-run `test_command` and tell the user which incoming commits their manual review did not cover. Conflicts are a stop-and-ask; after resolving them, re-run `test_command`.
4. Set `status: filed` in the plan **before** the PR or merge, so the final state travels with the branch.
   - **`issue_tracker: github`:** set `pr: ""` for now, commit, push, `gh pr create --base <integration_branch>` with a body built from the plan (goal, decisions, testing, review summary) and `Closes #<n>`. Then write the PR URL into `pr:`, commit, push. Link it.
   - **`issue_tracker: file`:** set `pr: local`, commit. The "PR" is a chat message: summary, commit list, diff stat, test results. Wait for the user to accept, unless this filing ships (step 5), which is the acceptance. On accept, in the main checkout, merge into the integration branch using `merge_strategy`, mark the issue `done` under Closed in `docs/ISSUES.md`, commit, and push if there is an upstream.
5. **Ship.** Filing ships when the user asks for the merge ("file and merge", "merge the PR"; a plan already `filed` with a PR resumes here), when `ship: merge` is set and the user signed off the review, or when the plan has `manual_review: deployed` (sign-off and merge approval given at plan approval). Otherwise the PR waits for the user. Shipping: stop the dev environment and anything else started only for this unit (section 1); `github`: make sure the PR head is the branch's last commit (push if the local branch is ahead, never force; diverged is a stop); leave the workspace (remove the worktree, stopping if it has uncommitted changes, or return the main checkout to the integration branch); `github`: wait for the PR's checks (when the repository has CI workflows, wait until checks appear, since "no checks" right after a push only means CI has not registered yet; a timeout or a failing check is a stop, and a fix is committed and pushed before shipping resumes), then `gh pr merge --<merge_strategy> --delete-branch` from the main checkout, never bypassing branch protection; then, for any merge Landmark performed (including the local one above), clean up without asking: delete the local branch (`-D`, which a squash merge requires), delete the remote branch if it remains, prune remote-tracking refs, and sync the integration branch in the main checkout. Finally run `post_merge` if set and report its output; its failure does not undo the merge. With `deployed`, the report is the full automated-mode hand-over (3.4.6) plus the manual-test steps for the deployed environment. The integration → production merge is never part of filing; it is a release (3.6), started only by the user.

### 3.6 Release

**Purpose:** promote the integration branch to production under `branching: gitflow`. Under `trunk` there is nothing to promote (every merge is already on production), and the release phase stops and says so.

The user starts it; it never runs on an agent's initiative, and no unit of work chains into it.

1. Work in the main checkout, clean; sync both branches. Resume a release in progress before starting another: an open release PR → step 6; a `chore: release <tag>` commit on the integration branch not yet in production → step 5 (no second bump); one already in production without its tag → steps 7–8; a tag whose merge never came back into the integration branch → step 8 first. Otherwise the integration branch must be ahead of production; if not, stop.
2. Draft: the last release tag on production and its format; notes from the commits since then, grouped by type, one line per issue, breaking changes first (`BREAKING CHANGE:` footers, `!` types, plan Decisions that changed a public interface); a proposed semantic version; `test_command` on the integration branch (a failure stops); units in flight, listed as not included.
3. The user confirms or edits the version and notes, and says whether to merge once checks pass. Nothing is written before that answer.
4. Bump the version on the integration branch (`version_command` with `{version}` filled in, or the version files edited directly; an empty commit when the project has no version file, so the release stays marked), commit `chore: release <tag>`, push (the integration-branch procedure, section 1). Recording a `version_command` is a separate settings amendment. A rejected push (a protected integration branch) is a stop; the documented alternative is moving the bump to a `chore/release-<tag>` branch and a PR into the integration branch, after which the release resumes.
5. `github`: open the integration → production PR with the notes, or update the open one. `file`: present the release message instead.
6. Merge only on the user's yes: after the PR's checks pass (waiting for checks to appear, as in 3.5.5), with a merge commit whatever `merge_strategy` says (squash or rebase would leave the integration history outside production), never deleting either branch, never bypassing protection. `file`: `git merge --no-ff` in the main checkout.
7. Tag the merge commit in the existing format, unless a release workflow already did; ask before creating it; never move a tag.
8. Sync production back into the integration branch (fast-forward when possible, else a merge commit; conflicts stop), push, and report: PR, merge commit, tag, workflow runs started on production, sync result, units not included.

## 4. Capability requirements by phase

| Phase     | Required                                      | Optional (with documented fallback)                              |
| --------- | --------------------------------------------- | ---------------------------------------------------------------- |
| init      | `git`; `gh` if a GitHub remote exists         | `gh` logged in with no remote → offer to create the repository; otherwise `issue_tracker: file` |
| issue     | `git`; `gh` if `issue_tracker: github`        | —                                                                |
| plan      | `git` (worktrees only for `workspace: worktree`), read access to codebase | sub-agents for research; structured questions; sub-agents for the plan review (else alternatives in 3.2.8) |
| implement | `git` (worktrees only for `workspace: worktree`) | `test_command` (else the plan's stated check); `dev_environment` |
| review    | `git` (worktrees only for `workspace: worktree`) | sub-agents (else alternatives in 3.4.2)                        |
| file      | `git`; `gh` if `issue_tracker: github`        | `test_command` (else the plan's stated check; else user confirms); `coverage_command` |
| release   | `git`; `gh` if `issue_tracker: github`; `branching: gitflow` | `version_command` (else edit version files); `test_command` |

Anything required and missing is a stop. Anything optional and missing uses its fallback and says so.
