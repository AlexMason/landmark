# The Landmark Process

This is the canonical specification. The skills under `skills/` are its executable form; if a skill and this document disagree, fix the skill. Harnesses that cannot load skills can be given this file directly.

## 0. Principles

1. **Everything is versioned.** No work happens outside Git.
2. **Every unit of work has an issue.** Issues record *what* and *why*. Plans record *how*.
3. **Decide in planning.** Big decisions are not left to be discovered during implementation. When implementation reveals the plan is wrong, the plan is amended before the code continues.
4. **Stop, don't improvise.** When a required tool is missing, or a step cannot be done as written, the agent stops, says exactly what is missing, and offers the documented alternative if one exists. The agent does not find its own workaround without the user's explicit approval.
5. **State lives in the repo.** Pipeline state is in `docs/plans/*.md` frontmatter and in Git, never in a harness's memory. Any agent in any harness can resume.
6. **Humans gate the transitions.** Plan approval, review sign-off, and the integration → production merge are human decisions. Automated mode (section 2) removes the routine hand-offs between those gates, not the gates: plan approval starts it, review sign-off ends it, and every stop condition still stops it.

Shell commands in this document and in the skills are illustrative POSIX. Where the harness or OS differs, use the equivalent file and Git tools; the *effect* is the specification, not the command text.

## 1. Repository conventions

### Branches

| Branch                | Role                                                              |
| --------------------- | ----------------------------------------------------------------- |
| `default_branch`      | Production (`main` by default). Only receives merges from the integration branch, unless the user commits to it directly (`existing-branch`, see Workspace). |
| `integration_branch`  | Integration (`dev` by default). All PRs target it, except direct `existing-branch` commits. |
| `<type>/<n>-<slug>`   | One per unit of work, created off the integration branch.         |

`<type>` is one of `feature`, `fix`, `chore`, `docs`. `<n>` is the issue number. `<slug>` is a short kebab-case title. Example: `feature/42-rate-limit-login`.

**Branching models.** `branching: gitflow` (default) uses two branches as above. `branching: trunk` uses one: `integration_branch` is set to the same name as `default_branch`, and every rule below applies unchanged. Skills never special-case trunk; they only ever read `integration_branch`.

**Syncing.** "Sync the integration branch" means: `git checkout <integration_branch>`, then `git pull --ff-only` **only if the branch has an upstream**. Repos with no remote skip the pull. Before starting any new unit of work, sync the integration branch.

**Workspace.** Implementation, review, and filing happen in the unit of work's workspace, which the user chooses when implementation starts (3.3.1) and which is recorded in the plan as `workspace`. Every phase reads that key rather than guessing. The first two values work on the plan's feature branch `<type>/<n>-<slug>`; the third works on an existing branch. The **work branch** is the plan's `branch` for the first two and `work_branch` for the third.

- `worktree` (recommended): a dedicated Git worktree for the branch, so the main checkout stays on the integration branch. `landmark-implement` creates it at `../<repo>.worktrees/<type>-<n>-<slug>`, a sibling of the main checkout and never inside it (`<repo>` is the main checkout's directory name). The main checkout is the first entry of `git worktree list`; planning, issue-tracker edits, and merges run there. Git is the record of where a worktree is (`git worktree list --porcelain`); no path is stored in the plan. A branch can be checked out in only one place, so when creating the worktree for a branch that the main checkout currently has checked out (planning leaves it there), the main checkout is first returned to the integration branch; if it has uncommitted changes, stop and ask. A fresh worktree contains only tracked files: if tests or `dev_environment` fail for missing untracked files (dependencies, `.env`), stop and ask how to provision them. The worktree is removed when the branch is merged. Worktrees need Git 2.5 or newer; if unavailable, stop; the alternatives are `in-place` and `existing-branch`.
- `in-place`: the work happens in the main checkout with the plan's feature branch checked out (planning leaves it there). If the main checkout is on another branch, check out the feature branch; if it has uncommitted changes, stop and ask. Nothing is created, so untracked files (dependencies, `.env`) are already present. The cost is that the main checkout stays off the integration branch until the work is merged, so planning or implementing another unit of work meanwhile needs a clean main checkout and a branch switch. When the branch is merged, return the main checkout to the integration branch before deleting the branch.
- `existing-branch`: no feature branch is worked on (planning creates one only to carry the plan). Commits go directly to a branch that already exists, named by `work_branch` in the plan: `integration_branch` is the suggested default; `default_branch` or any other branch the user names also works. The work happens in the main checkout. The start procedure (run once, by whoever first enters the workspace): stop and ask if the main checkout has uncommitted changes; stop if `work_branch` is checked out in a linked worktree; check out `work_branch` and `git pull --ff-only` only if it has an upstream. If `work_branch` already carries the plan file (`git cat-file -e <work_branch>:docs/plans/<file>`), the procedure has already run: this is a resume, nothing is copied, and the plan on `work_branch` is the authoritative one. Otherwise record the tip as `base`, bring the plan file over from the feature branch (`git checkout <feature branch> -- docs/plans/<file>`), set `workspace`, `work_branch`, and `base` in it, and commit `docs: plan for #<n> — <title>`. The feature branch created by planning is left untouched; filing offers to delete it, and Landmark never deletes it unasked. The trade-offs, which the user is told when choosing: there is no PR and no PR review, and each step lands on the branch as it is committed. When `work_branch` is `default_branch` and differs from `integration_branch`, the work also skips the integration → production gate, so the user confirms that choice by naming the branch, once when choosing and again before the push at filing. Under `branching: trunk` the two are the same branch.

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
docs/reviews/       only in user-driven review mode (see 3.4); removed when the review completes
```

All Landmark documents live under `docs/`. Nothing else goes in `docs/` on Landmark's account. Tools that scan `docs/plans/` treat only files with an `issue:` frontmatter key as plans.

### Settings block

`AGENTS.md` carries a fenced YAML block under `## Landmark settings`. Every skill reads it first. `landmark-init` writes every key; later skills only read.

```yaml
landmark:
  version: "0.1.0"
  branching: gitflow            # gitflow | trunk
  default_branch: main          # production branch (whatever the repo actually uses)
  integration_branch: dev       # under trunk: same value as default_branch
  issue_tracker: github         # github | file  — decided once by landmark-init
  merge_strategy: squash        # squash | merge | rebase
  test_command: ""              # e.g. "npm test"; empty means none configured
  coverage_command: ""          # optional
  dev_environment: ""           # (re)build + start local services, e.g. "docker compose up -d --build"
  manual_test_url: ""           # optional, e.g. http://localhost:3000
```

**GitHub access.** When the repository has a GitHub remote, `gh` is the interface to it: issues, labels, comments, and PRs all go through `gh`, never raw API calls, `curl`, or browser steps. `landmark-init` therefore tests access whenever a remote exists: `gh auth status` for the remote's host, then `gh repo view` for the remote's repository. If either fails, init stops and offers the alternatives: fix it (install `gh`, authenticate, or create the remote repository) and retry, or explicitly choose `issue_tracker: file` with the user's approval. Init never falls back to `file` silently.

`issue_tracker` is `github` when the remote exists and that test passes; it is `file` when there is no remote, or the remote is not on GitHub. Downstream skills key on this value and never re-detect.

### The process section

`AGENTS.md` is the one file every harness loads at session start, so it carries the process itself, not only configuration. Below the settings block, `landmark-init` writes a `## Landmark process` section delimited by `<!-- landmark:process:begin -->` and `<!-- landmark:process:end -->` markers. It states that the process applies to every change, maps plan `status` to the next skill, and restates the non-negotiables: no code without an approved plan, the human gates, the branch and workspace rules, one commit per step, `gh` for GitHub, and stop-don't-improvise. This document is the source; the section in `skills/landmark-init/assets/AGENTS.md` must not drift from it.

Landmark owns everything between the markers. Re-running init replaces it, so project instructions go outside it. Skills still read only the settings block.

### Committing to the integration branch from elsewhere

Two kinds of edit go directly to the integration branch rather than through a PR: the `landmark-init` bootstrap and `docs/ISSUES.md` edits. They are tracker state, not feature work. Run the procedure in the main checkout, never inside a linked worktree (the integration branch is normally checked out in the main checkout, and a branch cannot be checked out twice). The procedure, used whenever the main checkout is not already on the integration branch:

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
| `reviewed`     | review (after user sign-off) | Findings resolved, manually tested            | file                 |
| `filed`        | file                         | PR open, or local "PR" accepted and merged    | merge / done         |
| `abandoned`    | user                         | Dropped; branch may be deleted                | —                    |

Every skill validates the incoming status before acting. A mismatch is a stop-and-ask, not a reason to guess.

### Workflow mode

These plan frontmatter keys record how a unit of work runs. The issue phase asks for `mode` and `manual_review`; implementation asks for `workspace` (see Workspace in section 1). The plan phase copies the issue's answers into the plan and confirms them at the approval gate.

- `mode: interactive | automated` (default `interactive`).
- `manual_review: true | false` — whether the agent brings up a dev server (`dev_environment`) for this unit of work. It is only asked when `dev_environment` is set; otherwise it is `false`. When `false`, the agent never starts `dev_environment` for this unit; it still gives manual-test steps.
- `workspace: worktree | in-place | existing-branch` — empty until chosen, then recorded by whoever asks (3.3.1; in automated mode, the plan approval gate, so that the run is not interrupted). With `existing-branch`, `work_branch` names the branch, and `base` records its tip when the work starts (the review diff base).

**Interactive** is the process as written in section 3: each phase ends by offering the next, and the user decides on each review finding.

**Automated.** After the user approves the plan, implementation, review, and the fixes for related review findings run back to back, with no offers, confirmations, or per-finding questions. The human is next involved at the manual-review hand-over (3.4.6), with the finished, reviewed branch in front of them, or earlier at a stop condition. Automated mode:

- does **not** suppress stop conditions. The deviation rule (3.3.4), a missing required tool, a failing test that cannot be fixed on the branch, a dirty worktree, and every other stop in the skills still stop the run, name what is missing, and wait for the user. The run resumes from plan state.
- never approves a plan, signs off a review, files, or merges. After the hand-over the user signs off (3.4.7) and filing is a separate invocation.
- cannot use the user-driven review alternative (3.4.2b), which needs the human mid-run. The plan phase therefore checks review capability before the user approves (3.2.8), so the user is not pulled back in once the run is under way.
- chains by invoking the next skill. A harness that cannot call skills from skills stops at each hand-off and tells the user the one command left (`landmark-implement`, then `landmark-review`); the run resumes from plan state.

## 3. Phases

### 3.1 Issue

**Purpose:** record current state and desired state. Nothing more.

- Ask only what is needed to fill in: title, type, current state, desired state, and the two workflow choices below.
- Check for duplicates (`gh issue list --search`, or search `docs/ISSUES.md`).
- No codebase research, no architecture, no solutioning. That is planning's job.
- `github` → `gh issue create`, creating the type label if it does not exist. `file` → append to `docs/ISSUES.md` and commit to the integration branch (procedure above).
- **Workflow choices**, asked in the same batch as the fields. *Mode:* `interactive` (default) or `automated` (section 2). *Manual review:* should the agent bring up a dev server for manual review? Asked only when `dev_environment` is set; otherwise recorded as no. The answers are recorded in the issue (GitHub: a `## Workflow` section in the body; file: the `Mode` and `Manual review` fields) and carried into the plan.

`docs/ISSUES.md` format:

```markdown
# Issues

Next ID: 3

## Open

### #2 — <title>
- **Type:** feature
- **Status:** open            # open | done
- **Opened:** YYYY-MM-DD
- **Current state:** ...
- **Desired state:** ...
- **Mode:** interactive       # interactive | automated
- **Manual review:** no       # yes | no — bring up a dev server for manual review
- **Plan:** docs/plans/...    # set by the plan phase

## Closed
```

### 3.2 Plan

**Purpose:** make every significant decision before any code is written.

1. Require an issue number. If none exists, stop and have the issue phase run first.
2. Sync the integration branch. Create `<type>/<n>-<slug>`.
3. **Research pass 1.** Read the parts of the codebase the issue touches: entry points, data model, existing patterns, tests. In large repos, fan out to sub-agents if the harness supports them.
4. **Interview.** Socratic, in small batches (3–5 questions). Surface assumptions rather than confirm them. Cover at minimum: scope boundaries and non-goals; data and interface shape; failure modes and edge cases; migration / backward compatibility; test strategy; definition of done. Mode and manual review come from the issue; ask for them here only if the issue lacks them. Use the harness's structured-question tool when available.
5. **Research pass 2.** Verify the decisions from the interview against the code. Loop back to the user if something does not hold.
6. **Write the plan** from the template to `docs/plans/YYYYMMDD-<n>-<slug>.md`, with `mode` and `manual_review` from the issue and `workspace` empty. Every to-do item must be a single committable step. Testing is part of the plan; if there is no `test_command`, the plan states how correctness will be checked instead. "Risks & open questions" should be empty or explicitly accepted.
7. Commit on the feature branch: `docs: plan for #<n> — <title>`. Record the plan path on the issue (GitHub comment, or the `Plan:` line in `docs/ISSUES.md` via the integration-branch procedure).
8. Present the plan with its `mode` and `manual_review`; the user may change them here. Offer: approve / revise / abandon. In automated mode, two more things are settled before approval, because the user must not be pulled back in once the run starts: (a) `workspace` (and `work_branch`, with the production-branch confirmation, if `existing-branch`), asked as in 3.3.1 and recorded in the plan; the start procedure itself still runs in implementation; (b) the review mode (3.4.2): sub-agents if available, else the shell-driven or same-context alternative with the user's explicit acceptance, else switch the plan to `interactive`; record it as `Mode:` under Review. On approval set `status: approved`, commit. Interactive: offer to start implementation. Automated: continue straight into implementation.

### 3.3 Implement

**Purpose:** execute the plan, one commit per step.

1. Require `status: approved` (or `implementing` to resume). Resolve the workspace: if the plan's `workspace` is empty, ask where the work happens: (a) the plan's feature branch in a dedicated worktree (recommended); (b) the plan's feature branch in place in the main checkout; (c) an existing branch, committed to directly — suggest the integration branch; the default branch or another the user names also works. Tell the user the trade-offs of (c) (Workspace, section 1) and, for a production branch, get the by-name confirmation. Keep the answer until you are in the workspace, then record it as `workspace:` (and `work_branch:` for (c)) in the plan there (committed with step 2), so that recording it never dirties the main checkout before a worktree exists; for (c) the start procedure's commit carries these keys. Entering the workspace is described under Workspace in section 1.
2. Set `status: implementing`.
3. For each unchecked to-do, in order: implement; run relevant tests (or the plan's stated check when `test_command` is empty); tick the box in the plan; commit code + plan together with the step-numbered subject.
4. **Deviation rule.** If a step cannot be done as planned, stop. Propose the amendment, update the plan's "Implementation notes" and affected sections, get agreement, then continue. Never silently diverge.
5. If `manual_review: true`, `dev_environment` is set, and `mode: interactive`, bring services up after meaningful changes and give the user concrete manual-test steps. Seeding a local database for a scenario is fine. When `manual_review` is false, never start `dev_environment`. In automated mode nothing is started mid-run; the environment comes up once, at the review hand-over (3.4.6).
6. When all boxes are ticked: set `status: implemented`, commit. Interactive: summarize what changed, give the manual-test steps, and offer review. Automated: start review immediately. No PR yet.

### 3.4 Review

**Purpose:** independent eyes on the diff before it leaves the branch.

1. Require `status: implemented` (or `in-review` to resume). Work in the plan's workspace. Set `status: in-review`. The reviewed diff is `<integration_branch>...<work branch>` (`origin/<integration_branch>` when a remote exists), or `<base>..<work branch>` for `existing-branch`, where the branch already existed before the work started.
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
   - Automated: fix every related finding that is not a `nit`, each as its own commit, and re-run tests; a fix that needs a plan amendment is a deviation (3.3.4) and stops the run. Nits and unrelated findings are recorded and shown at the hand-over, where the user decides whether to open issues. No per-finding questions.

   Record the reconciled list and resolutions in the plan's "Review" section. Delete `docs/reviews/<plan-basename>.md` if it was created.
6. **Manual review.** If `manual_review: true` and `dev_environment` is set, rebuild and start services. Give the user the manual-test steps and `manual_test_url`. Otherwise give the steps and say the environment is theirs. In automated mode this hand-over is where the human returns: present what changed, the findings fixed (with commits), the deferred nits and unrelated findings, and test results. Wait.
7. On user sign-off: set `status: reviewed`, commit, offer filing. Problems found in manual review are related findings: fix, commit, return to step 6.

### 3.5 File

**Purpose:** prove it and open the PR.

1. Require `status: reviewed` (user may override; note the override in the plan). Work in the plan's workspace.
2. Run `test_command` and `coverage_command`. Any failure is a stop. Empty `test_command` requires the user's explicit confirmation to proceed. Landmark does not enforce a coverage threshold; if the coverage tool itself fails on one, that is a failure like any other.
3. Bring the branch up to date. Feature branch: with the integration branch per `merge_strategy`. `existing-branch`: never rebase, because the history is not Landmark's alone; `git fetch` if a remote exists and merge the branch's upstream if it is behind, and for a branch that is neither the integration nor the default branch also merge the integration branch (never merge integration into production this way). Conflicts are a stop-and-ask. After any such merge, re-run `test_command`.
4. Set `status: filed` in the plan **before** the PR or merge, so the final state travels with the branch. The next two bullets apply to feature branches and to an `existing-branch` other than the integration or default branch (pushing such a branch needs the same by-name confirmation as a direct push); the third to direct work:
   - **`issue_tracker: github`:** set `pr: ""` for now, commit, push, `gh pr create --base <integration_branch>` with a body built from the plan (goal, decisions, testing, review summary) and `Closes #<n>`. Then write the PR URL into `pr:`, commit, push. Link it.
   - **`issue_tracker: file`:** set `pr: local`, commit. The "PR" is a chat message: summary, commit list, diff stat, test results. Wait for the user to accept. On accept, in the main checkout, merge into the integration branch using `merge_strategy`, mark the issue `done` under Closed in `docs/ISSUES.md`, commit, and push if there is an upstream. For an `existing-branch`, merge with `--no-ff` whatever `merge_strategy` says, and limit the commit list and diff stat to `<base>..HEAD`.
   - **Direct** (`existing-branch` on `integration_branch` or `default_branch`): there is no PR and no merge. First, if the branch has an upstream, get the user's confirmation to push it, by naming the branch; declining stops filing with nothing changed. Then set `status: filed` and `pr: direct`, mark the issue done (`file` tracker: `Status: done` under Closed in `docs/ISSUES.md`, committed on this branch, or via the integration-branch procedure when the branch is the default branch and not the integration branch), commit, and push. A rejected push (protected branch, behind the remote) is a stop; never force-push. Once it is resolved, retry the push; the status is already `filed`. `github` tracker: after the push succeeds, `gh issue close <n>` with a comment naming the branch and commit range; with no upstream nothing is pushed and the issue is left open, which is said. Promoting integration → production remains a human decision.
5. Merge a GitHub PR only if the user asks; before `gh pr merge`, remove the branch's worktree (`worktree`) or return the main checkout to the integration branch (`in-place`), and run it from the main checkout. After any merge, including the local one above, remove the worktree if it still exists (`git worktree remove`; stop if it has uncommitted changes) or return the main checkout to the integration branch, then offer to delete the local branch. For an `existing-branch`, the PR merge never deletes the branch, and direct work has nothing to merge or remove; offer to delete the leftover feature branch (it holds only the plan commits, so it needs `git branch -D` and the user's yes). Help create the integration → production PR only if the user asks; never open it unprompted.

## 4. Capability requirements by phase

| Phase     | Required                                      | Optional (with documented fallback)                              |
| --------- | --------------------------------------------- | ---------------------------------------------------------------- |
| init      | `git`; `gh` if a GitHub remote exists         | — (no GitHub remote → `issue_tracker: file`)                     |
| issue     | `git`; `gh` if `issue_tracker: github`        | —                                                                |
| plan      | `git`, read access to codebase                | sub-agents for research; structured questions                    |
| implement | `git` (worktrees only for `workspace: worktree`) | `test_command` (else the plan's stated check); `dev_environment` |
| review    | `git` (worktrees only for `workspace: worktree`) | sub-agents (else alternatives in 3.4.2)                        |
| file      | `git`; `gh` if `issue_tracker: github`        | `test_command` (else user confirms); `coverage_command`          |

Anything required and missing is a stop. Anything optional and missing uses its fallback and says so.
