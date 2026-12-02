# Landmark

A portable blueprint for agentic software development.

Landmark is a set of skills, templates, and conventions that tell a coding agent how to work in a repository: how to track work, plan it, implement it, review it, and file it. The same way, in every harness.

Point an agent at this repo and say **"install Landmark"**. That is the whole pitch.

## Why

Every coding harness has its own place for instructions, skills, and rules. Switching between them means rebuilding the same process each time, and the process drifts. Landmark makes the process a dependency instead: install it once per harness, initialize it once per repository, and every agent you run follows the same workflow.

Landmark ships in the [Agent Skills](https://agentskills.io) format (`SKILL.md`), which is read natively by most current harnesses. No per-harness adapters.

## Quick start

**1. Install the skills into your harness** (once per machine):

```sh
npx skills add alexmason/landmark -g
```

Works for any harness that reads the Agent Skills format. Manual install paths and harness notes are in [INSTALL.md](INSTALL.md). You can also just tell your agent: *"Read INSTALL.md in this repo and install Landmark."*

**2. Initialize a repository** (once per repo):

```
/landmark-init
```

Sets up `main` + `dev`, `docs/plans/`, and an `AGENTS.md` with a Landmark settings block and a Landmark process section. The process section is what keeps an agent on the process in every session, even when no skill is named: no code without an approved plan, which skill runs next, the human gates. Safe to run on an existing repo; it appends rather than overwrites.

**3. Do work:**

```
/landmark-issue      capture what and why
/landmark-plan       research, interview, decide, write the plan
/landmark-implement  work the plan, one commit per step
/landmark-review     fresh-context reviewers, three lenses
/landmark-file       tests, PR against dev; "file and merge" ships it
/landmark-status     where am I?
/landmark-release    gitflow: release dev to main (notes, version, PR, tag)
```

Each skill ends by offering the next one. Each one can also be run on its own.

## The process

```
 ┌───────┐    ┌──────┐    ┌───────────┐    ┌────────┐    ┌──────┐
 │ issue │ ─▶ │ plan │ ─▶ │ implement │ ─▶ │ review │ ─▶ │ file │
 └───────┘    └──────┘    └───────────┘    └────────┘    └──────┘
   what &       decide       one commit      3 lenses,     tests,
   why only     everything   per step        reconciled    PR → dev
```

State lives in the plan file's frontmatter, so any agent in any harness can pick up mid-stream:

| `status`       | Meaning                                  | Next action            |
| -------------- | ---------------------------------------- | ---------------------- |
| `draft`        | Plan written, awaiting your approval     | review the plan        |
| `approved`     | You signed off                           | `/landmark-implement`  |
| `implementing` | Steps in progress                        | resume implement       |
| `implemented`  | All steps committed                      | `/landmark-review`     |
| `in-review`    | Reviewers running or findings unresolved | resume review          |
| `reviewed`     | Findings resolved, you've tested locally (or `deployed`: signed off at plan approval) | `/landmark-file` |
| `filed`        | PR open (or local merge accepted)        | merge, or wait         |

### Plan review

Decisions made in planning shape how the software is built, so `/landmark-plan` offers a plan review: once the plan is written, and before you approve it, three fresh-context reviewers check it against the code: is it feasible (do the files, hook points, and step order hold up), is the design and its testing sound, and what are its security and scalability risks. Fixes that leave your decisions alone go straight into the plan. Findings that challenge a decision, the goal, or a non-goal come to you as questions before you approve. Everything is recorded in the plan's Plan review section.

`plan_review` in the settings block decides when it runs: `on` (every plan), `off` (never, though "review the plan" at the approval gate still runs one), or `ask` (asked with the workspace question for each plan). `/landmark-init` asks for it, with `ask` preselected; empty also means `ask`.

### Automated mode

`/landmark-issue` asks two workflow questions: **interactive or automated**, and **when you test by hand**: `local` (the agent brings up a dev server at the hand-over), `deployed` (you test after the merge, in your own environment), or `none` (steps only). `/landmark-plan` asks where the work happens when it creates the branch: a dedicated worktree, or in place in the main checkout. Answer the same way every time? Set `default_mode`, `default_manual_review`, and `default_workspace` in the settings block and those questions are skipped (the agent says which default it applied). `worktree_setup` (e.g. `npm ci`) runs in every new worktree. The agent offers to set a default when you show a standing preference, and only writes it when you say yes.

In automated mode, approving the plan is the last routine decision you make. Implementation, the three-lens review, and the fixes for related findings run back to back with no prompts. You come back at the manual-review hand-over, with a report of what changed, what was fixed, and what was deferred, plus a running dev server if you chose `local`. You still sign off the review and file the PR yourself, and any stop condition (a missing tool, a plan deviation, a failure the agent cannot fix) still stops the run and asks you. The exception is a *minor* deviation, one that changes no decision, scope, designed interface, dependency, or step (say, a scratch tool swapped for another): it is written into the plan's Implementation notes and listed first in your hand-over report instead of stopping the run. To keep the run unattended, the plan phase settles the review mode before you approve.

Before any hand-over, the branch is brought up to date with `dev`, so what you test is what will be merged. The dev server (`local`) is started from the unit's worktree as a full restart, on a free port (`dev_environment` gets `PORT` and `HOST`), seeded with `dev_seed` if you set one, and reachable from your phone over the LAN when you ask. Found something while testing? Fixes within the plan's scope go straight onto the branch, one commit each, and the server restarts; a change that contradicts a plan decision needs your yes first; anything outside the unit becomes a new issue.

With `deployed`, approving the plan also gives the review sign-off and the merge approval, and the plan phase says so before you approve. The run goes on through filing, waits for the PR's checks, merges, cleans up, and then reports, with the steps to test in your deployed environment. Stop conditions still stop it before the merge. Anything you find afterwards is a new issue.

### Shipping

At the hand-over, "lgtm, file and merge" is one instruction: it signs off the review, files the PR, waits for its checks, merges it, removes the worktree, deletes the branch locally and remotely, and runs your `post_merge` command if you set one. Set `ship: merge` and your sign-off alone does the same. Without either, the PR waits for you. The integration → production merge stays yours.

### Quick lane

When you explicitly tell the agent to commit a change straight to a branch ("commit it straight to main"), it does, without a confirmation question: it says what is skipped (issue, plan, review, PR), runs your tests, commits only that change with a `Landmark: quick lane (user override)` trailer, and pushes only if you asked. The agent never takes the quick lane on its own. Any other change request with no issue starts `/landmark-issue` immediately, with the issue drafted from what you said.

### Releasing (gitflow)

`/landmark-release` promotes `dev` to `main`: it drafts release notes from the commits since the last tag (breaking changes first), proposes a version, and waits for you to confirm both. It then bumps the version (`version_command`, or the version files), opens the `dev` → `main` PR, merges it with a merge commit only on your yes, tags it unless your release workflow already did, and merges `main` back into `dev`.

The full specification is in [docs/process.md](docs/process.md).

## Ground rules

These are the non-negotiables the skills enforce:

- **Everything is versioned.** `main` is production. `dev` is integration. Work happens on `feature/`, `fix/`, `chore/`, or `docs/` branches off `dev`. PRs target `dev`. `dev → main` is a human decision.
- **Work happens in a workspace you choose.** `landmark-plan` asks, when it creates the branch, whether to work in a dedicated Git worktree (recommended: `../<repo>.worktrees/<branch>`, used by every later phase, so the main checkout stays on `dev`) or in place in the main checkout. The answer is recorded in the plan.
- **Every unit of work has an issue,** except a change you explicitly send through the quick lane. GitHub Issues when there is a GitHub remote; `docs/ISSUES.md` otherwise. If a remote exists, all GitHub work goes through the `gh` CLI, and `landmark-init` tests `gh` access (install, auth, repository) up front and stops if it fails. With no remote and `gh` logged in, `landmark-init` offers to create the GitHub repository (you pick the account, owner, name, and visibility) and never creates one without your yes. Decided at init.
- **Decisions are made in planning,** not discovered during implementation. If implementation reveals the plan is wrong, the plan is amended first.
- **The agent stops when a tool is missing.** It names what is missing and the documented alternative. It does not improvise a workaround without explicit approval.
- **State lives in the repository** (`docs/`), never in the harness.

## What Landmark puts in your repo

```
AGENTS.md            project instructions + Landmark settings block + Landmark process section
CLAUDE.md            one line: @AGENTS.md  (Claude Code shim; other harnesses read AGENTS.md directly)
docs/
  plans/             YYYYMMDD-<issue>-<slug>.md, one per unit of work
  ISSUES.md          only when issue_tracker is file
  reviews/           only while a user-driven review (of a plan or a branch) is in progress
```

Nothing else. Landmark does not add CI, hooks, or tooling to your project.

## Repository layout

```
skills/
  landmark-init/       bootstrap a repo
  landmark-issue/      capture an issue (+ ISSUES.md template)
  landmark-plan/       research → interview → plan (+ plan template)
  landmark-implement/  work the plan
  landmark-review/     fresh-context review (+ lens prompts)
  landmark-file/       tests → PR
  landmark-status/     read plan frontmatter, report state
  landmark-release/    gitflow release: notes, version, dev → main, tag
docs/
  process.md           the canonical specification
scripts/
  check.sh             validates skills; the repo's own test_command
INSTALL.md             agent-facing install instructions
AGENTS.md              instructions for agents working on Landmark itself
```

## Customizing

Fork it. The process is yours to change; the skills are plain markdown. Keep each skill self-contained (they are installed individually), and keep project-specific configuration in the target repo's `AGENTS.md` settings block rather than in the skills.

Before publishing your fork, replace `alexmason` with your GitHub handle in `README.md`, `INSTALL.md`, and `skills/landmark-init/assets/AGENTS.md`. `./scripts/check.sh` validates the skills.

## Versioning

Tagged releases. `landmark-init` records the version it installed in the settings block so you can tell which repos are behind, and re-running it refreshes the process section. To update a harness, re-run the install command.

## License

MIT. See [LICENSE](LICENSE).
