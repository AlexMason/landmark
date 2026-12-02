# Working on Landmark

This repository *is* the process. Agents editing it follow the Landmark process themselves (`docs/process.md`), with these additions.

## What lives where

- `docs/process.md` is the specification. Change it first, then make the skills match.
- `skills/<name>/SKILL.md` is the executable form of one phase. Each skill must stay self-contained: it may read its own `assets/` and `references/`, never another skill's.
- `README.md` is for humans deciding whether to use Landmark. `INSTALL.md` is for agents doing the install.

## Rules for editing skills

- Keep the frontmatter to `name` and `description`. `name` must equal the directory name.
- Every skill opens by reading the target repo's `AGENTS.md` settings block and validating the incoming plan `status`. Do not remove those steps.
- Every stop condition must name what is missing and the documented alternative. Never add a silent fallback.
- Keep skills generic. No references to a specific company, person, or private infrastructure. Harness names are fine only where a harness genuinely differs (the `CLAUDE.md` shim; the install table).
- Under ~300 lines per `SKILL.md`. Move long reference material into `references/`.
- `./scripts/check.sh` must pass before filing.

## Landmark settings

```yaml
landmark:
  version: "0.3.0"
  branching: gitflow
  default_branch: main
  integration_branch: dev
  issue_tracker: github
  merge_strategy: squash
  test_command: "./scripts/check.sh"
  coverage_command: ""
  dev_environment: ""
  manual_test_url: ""
  dev_seed: ""
  default_mode: automated
  default_manual_review: ""
  default_workspace: worktree
  plan_review: ask
  worktree_setup: ""
  ship: ""
  post_merge: ""
  version_command: ""
```

<!-- landmark:process:begin — managed by landmark-init; re-running it replaces everything up to the end marker. Put project instructions above the Landmark sections. -->

## Landmark process

This repository follows the Landmark process (https://github.com/alexmason/landmark). It applies to **every** change, however small, whether or not the user names a skill. The settings block above is authoritative.

**Before touching code**, find out where the work stands: run `landmark-status`, or read the frontmatter of `docs/plans/*.md` on the integration branch and of the plan on each `feature/`, `fix/`, `chore/`, and `docs/` branch. Then follow the phase the work is in:

| State                                    | Do this                                                     |
| ---------------------------------------- | ----------------------------------------------------------- |
| No issue for the request                 | `landmark-issue`: start it at once, drafting the issue from the request |
| Issue, no plan                           | `landmark-plan`                                             |
| Plan `draft`                             | Present it; the user approves in `landmark-plan`            |
| Plan `approved` / `implementing`         | `landmark-implement`                                        |
| Plan `implemented` / `in-review`         | `landmark-review`                                           |
| Plan `reviewed`                          | `landmark-file` (ships when asked, with `ship: merge`, or with `manual_review: deployed`) |
| Plan `filed`                             | Merge the PR with `landmark-file` if the user asks          |
| User asks to release (gitflow)           | `landmark-release`                                          |

Rules that hold in every harness:

- **No code without an approved plan.** If the user asks for a change that has no issue, start `landmark-issue` right away with the issue drafted from the request; do not stop to name the phase and offer it, and do not start coding. Never skip or reorder phases. A plan `status` that does not match the phase you are about to run is a stop-and-ask.
- **Quick lane, on explicit instruction only.** When the user explicitly tells you to commit a change directly to a branch, outside the process ("commit it straight to main"), do it without a confirmation question: (1) say in one sentence what is skipped (issue, plan, review, PR); (2) the target is the branch they named, or the integration branch if they named none; work in the main checkout, stop and ask if it has uncommitted changes that are not part of this change, check out the target and `git pull --ff-only` if it has an upstream; (3) make the change and run `test_command` (when empty, the checks the change warrants, and say which); a failure is a stop; (4) commit only this change, subject `<type>: <summary>`, body trailer `Landmark: quick lane (user override)`; (5) push only if the user asked; a rejected push is a stop, never force-push or push elsewhere. If the change turns out to need decisions the user has not made, stop and offer `landmark-issue`. Never choose the quick lane yourself, and never carry one override over to later changes.
- **Humans gate the transitions:** plan approval, review sign-off, and the integration → production merge. Never approve or sign off on the user's behalf. Merge a PR only when the user asks, or on their review sign-off when the settings block sets `ship: merge` (a request to file or ship at the manual-review hand-over is the sign-off), or when the plan has `manual_review: deployed`, whose approval gave the sign-off and the merge approval in advance. Shipping pushes anything the PR lacks, removes the worktree, waits for the PR's checks, merges without bypassing branch protection, then deletes the feature branch locally and remotely without asking. The integration → production merge happens only through `landmark-release`, started by the user, with a merge commit and their yes to the merge.
- **Modes.** Each plan records `mode: interactive | automated`, `manual_review: local | deployed | none`, and `workspace: worktree | in-place`. The settings block's `default_mode`, `default_manual_review`, and `default_workspace` answer those questions without asking when set; say which default you applied. In automated mode, plan approval starts an unattended run of implement → review → fixes for related findings; the user is next involved at the manual-review hand-over or at a stop condition. With `manual_review: deployed` (automated only), the run continues through filing and the merge, and the hand-over comes after the merge. Every stop-and-ask below still applies. Start `dev_environment` only for `manual_review: local`.
- **Plan review.** The settings block's `plan_review` (`on | off | ask`; empty = `ask`) decides whether `landmark-plan` has three fresh-context reviewers critique each plan before the approval gate; with `ask` the user is asked per unit, and the plan records the answer as `plan_review`. Findings that challenge a Decision, the Goal, or a Non-goal go to the user; the rest are fixed in the plan. Asking "review the plan" at the gate runs it for that unit.
- **Dev environment.** Before a manual-review hand-over, bring the branch up to date with the integration branch, so the user tests what will be merged. Start `dev_environment` from the unit's workspace as a full restart (never rely on hot reload), with `PORT`/`HOST` set and a free port; report the URL actually used and which data it serves; run `dev_seed` when set; keep scenario scripts in the workspace or a temp directory, never in `../<repo>.worktrees/`. Stop it when the unit ships.
- **Manual-review feedback.** A problem or change the user raises while testing is fixed on the branch when it is within the plan's scope (one `fix: ... (#<n> manual review)` commit each, tests re-run, server restarted); a change against a Decision or Non-goal is a plan amendment that needs their yes; anything outside the unit becomes an issue. Re-run the reviewers on such fixes only when asked or when a fix is not small and local.
- **Settings change only with the user's yes.** Run `worktree_setup` in every worktree you create. Propose a settings key (one at a time, at most once per unit of work) only when the user states a standing preference or the last three plans answered the same way; commit it to the integration branch only on an explicit yes.
- **Branches and workspaces.** Work on a `<type>/<n>-<slug>` branch off the integration branch; PRs target the integration branch. The plan's `workspace` says where: `worktree` (recommended) is a dedicated worktree at `../<repo>.worktrees/<type>-<n>-<slug>` and the main checkout stays on the integration branch; `in-place` is the main checkout with the feature branch checked out. `landmark-plan` asks when it creates the branch; plan, implement, review, and file in that workspace.
- **One commit per plan step**, subject `<type>: <summary> (#<n> step <i>/<total>)`, with the ticked plan checkbox in the same commit.
- **The plan is the contract.** If it turns out to be wrong or incomplete, stop, propose an amendment, get agreement, update the plan, then continue. In automated mode only, a *minor* deviation (no change to a Decision, the Goal or a Non-goal, a designed interface or data shape, a dependency, or the step list) is recorded as a dated Implementation notes entry and the run continues; it is listed first at the hand-over. When in doubt, it is not minor.
- **GitHub goes through `gh`** whenever the repo has a GitHub remote (issues, PRs, comments); never `curl`, raw API calls, or browser steps.
- **Stop, don't improvise.** When a required tool is missing or a step cannot be done as written, say exactly what is missing and offer the documented alternative. Do not work around it without explicit approval.
- **State lives in the repository.** Resume from plan frontmatter and Git, never from memory of an earlier session. Plans in flight live on their feature branches, not yet on the integration branch; `landmark-status` reads both. A `filed` plan is done once its PR is merged.
- If the `landmark-*` skills are not installed, read the specification at https://github.com/alexmason/landmark/blob/main/docs/process.md and follow the matching phase there; do not proceed from memory.

<!-- landmark:process:end -->
