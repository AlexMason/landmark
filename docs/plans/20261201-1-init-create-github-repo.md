---
issue: 1
title: "landmark-init: offer to create a GitHub repo when none exists but gh is authorized"
type: feature
branch: feature/1-init-create-github-repo
status: filed
created: 2026-12-01
mode: automated
manual_review: none
workspace: worktree   # chosen when landmark-plan creates the branch
pr: "https://github.com/AlexMason/landmark/pull/3"
---

# landmark-init: offer to create a GitHub repo when none exists but gh is authorized

Issue: #1

## Goal

When a repository has no Git remote and `gh` is logged in to at least one GitHub host, `landmark-init` offers to create the GitHub repository. It asks for the account, owner, name, and visibility, and on an explicit yes creates the repository, adds `origin`, pushes the production and integration branches, and continues with `issue_tracker: github`. If the remote points at a GitHub repository that does not exist, init stops, clarifies which account owns it, and only then offers to create it. A re-run on a `file`-tracker repo that creates the repository also offers a one-time migration of the open `docs/ISSUES.md` issues to GitHub. A GitHub repository is never created without the user's explicit request.

## Non-goals

- Creating repositories on non-GitHub hosts (GitLab, Bitbucket).
- Offering the migration on a re-run where a GitHub remote already existed before this run. Migration is offered only in the run that creates the repository.
- Migrating closed issues, or rewriting issue numbers in plans and branch names.
- Changing the GitHub default branch, branch protection, or any other repository settings beyond visibility.
- Asking for a description, license, `.gitignore` template, or README for the new repository.
- Changing which account `gh` has active without the user's yes.

## Context

- `skills/landmark-init/SKILL.md` (94 lines). Step 3 tests the remote. With no remote it skips the test and sets `issue_tracker: file`. With a GitHub remote it runs `gh --version`, `gh auth status --hostname <host>`, and `gh repo view <owner>/<repo>`, and any failure is a stop. A re-run with a stored `issue_tracker: file` skips the test. Step 6 commits the bootstrap and pushes only `dev` (`git push -u origin dev`) when a remote exists. Step 3 runs **before** the first commit, so a brand-new repo has no commits there.
- `docs/process.md`:
  - §1 "GitHub access" (line 119) and the `issue_tracker` rule (line 121), plus the settings comment on line 85.
  - The `docs/ISSUES.md` format in §3.1 (lines 201–221): `Status: open | done`.
  - The capability table in §4, row `init`.
- `README.md` line 99 describes the init `gh` test.
- `skills/landmark-init/assets/AGENTS.md` line 19 has the settings comment `decided once by landmark-init`.
- `skills/landmark-issue/assets/ISSUES.md` line 14 has the status comment `# open | done`.
- Readers of `docs/ISSUES.md` statuses:
  - `landmark-status` line 44 counts only `Status: open` under `## Open`.
  - `landmark-file` line 82 moves closed issues with `Status: done`.
  - A new `moved` value under `## Closed` affects neither.
- The in-flight procedure appears verbatim in the preconditions of `landmark-issue` and `landmark-plan`. Skills must be self-contained, so init carries its own copy where migration needs it.
- `gh` 2.97 provides the following. All of it is `gh`, with no raw API calls.
  - `gh auth status --json hosts`: per host, a list of `{login, active, state}`.
  - `gh auth switch --hostname <h> --user <u>`.
  - `gh org list`, which lists the active account's orgs; the host is selected with `GH_HOST`.
  - `gh repo create [<owner>/]<name> --private|--public|--internal [--source . --remote origin]`. Without `--push`, `--source` needs no commits.
- `scripts/check.sh` checks:
  - frontmatter;
  - at most 300 lines per `SKILL.md`;
  - that each `assets/` or `references/` path a skill names exists;
  - that no skill references another skill's files;
  - that no email addresses appear.

## Decisions

| # | Decision | Alternative considered | Reason |
| - | -------- | ---------------------- | ------ |
| 1 | Create the repo in step 3, without pushing. Step 6 pushes after the bootstrap commit. | Create with `--push` in step 6 | A brand-new repo has no commits at step 3. Creating it in step 3 lets the three-check `gh` verification run before `issue_tracker` is derived. |
| 2 | Ask for the host only when `gh` is logged in to several hosts. Any logged-in host is eligible. | github.com only | User's choice. |
| 3 | Several accounts on the host: list them and ask which one owns the repo. Run `gh auth switch` only on the user's yes, then re-test. | Tell the user to switch accounts and re-run init | User's choice. Switching changes gh's global active account, so it needs consent. |
| 4 | The creation questions are owner (the account or one of its orgs from `gh org list`), name (default: directory name), and visibility (private preselected; `internal` only for an org owner). | Also ask for a description | User's choice. |
| 5 | The remote is on GitHub but `gh repo view` cannot resolve the repo: **stop**, show the active and other accounts, and ask which account owns it. After the account is confirmed (switched on yes, then re-tested), offer to create `<owner>/<repo>` from the remote URL; only visibility is asked. | Offer creation immediately | User's choice. Several signed-in accounts make "not found" ambiguous. |
| 6 | Step 6: whenever a remote exists, push `default_branch` with `-u` if the remote lacks it (`git ls-remote --exit-code --heads origin <branch>`), then the integration branch as today. | Push `default_branch` only when this run created the repo | User's choice. It also covers a re-run after a stop between creation and push. Pushing `default_branch` first makes it GitHub's default branch. |
| 7 | Every creation offer says that the branch's existing history will be uploaded, which matters most for a public repo. | No warning | The upload cannot be undone, and visibility is the user's call. |
| 8 | A re-run with a stored `issue_tracker: file` and no remote also gets the creation offer. | Never offer when `file` is stored | User's choice. The repo is created only on request. |
| 9 | Migration is offered only in the run that created the repo, only when the stored tracker is `file`, and only when `docs/ISSUES.md` on `<integration_branch>` has open issues. | Offer on any re-run with a GitHub remote | User's choice. |
| 10 | Migration moves open issues only. Each GitHub issue gets the type label and a body with `## Current state` / `## Desired state` / `## Workflow`, plus a `Migrated from docs/ISSUES.md #<n>` footer. Each file entry moves to `## Closed` with `Status: moved` and `Moved to: <url>`. | Migrate closed issues too; reuse `Status: done` | User's choice on scope. `moved` keeps "done" truthful, and no existing reader breaks (see Context). |
| 11 | Migration is not offered while any unit is in flight. Init names those units, and the tracker stays `file`. | Rewrite `issue:` in the in-flight plans | User's choice. GitHub numbers differ from file numbers. |
| 12 | Declining the migration keeps `issue_tracker: file`. The new remote is then used only for pushing, as with any stored `file`. | Switch to `github` and archive ISSUES.md | User's choice. It is coherent with "a stored `file` stands". |
| 13 | An accepted migration switches `issue_tracker` to `github`, the one exception to "existing keys stand" on a re-run. The ISSUES.md changes are committed separately as `docs: migrate open issues to GitHub`. | Fold them into the bootstrap commit | They are tracker state with their own history line. |
| 14 | The migration procedure lives in `skills/landmark-init/references/migrate-issues.md`. Repo creation stays inline in step 3. | Put everything in `SKILL.md` | Keeps `SKILL.md` lean. Migration is a rare path. |
| 15 | A `gh issue create` failure during migration is a **stop**: show the issues created so far. Offer to retry the remaining ones, or abandon: ISSUES.md is left unchanged, the tracker stays `file`, and the user is told which GitHub issues to close. | Continue past failures | Never leave a half-switched tracker. |

## Design

### Step 3 of `landmark-init`, rewritten

Two lines change in the existing flow:
- "No remote" no longer means `file` directly.
- "Not found" becomes its own branch, separate from the other failures.

```mermaid
flowchart TD
  A[git remote -v] -->|no remote| B{gh --version and gh auth status --json hosts:<br/>logged in to any host?}
  B -->|no| F1[issue_tracker: file; say why, naming gh missing / not logged in]
  B -->|yes| C[Offer to create the repo]
  C -->|declined| F1
  C -->|yes| D[host: the only one, or ask<br/>account: the only one, or ask + switch on yes<br/>owner: account or org<br/>name: directory name<br/>visibility: private / public / internal-if-org<br/>warn: existing history will be uploaded]
  D --> E["GH_HOST=host gh repo create owner/name --vis --source . --remote origin"]
  E -->|fails| S1[stop: show output; offer another name/owner, or file]
  E --> V[three checks against origin]
  A -->|GitHub remote| V
  A -->|non-GitHub remote| F2[issue_tracker: file; say why]
  V -->|pass| G[gh verified → github]
  V -->|repo view: Could not resolve to a Repository| N[stop: show active + other accounts;<br/>ask which owns it; switch on yes; re-test]
  N -->|still missing, account confirmed| C2[offer: create owner/repo from URL; ask visibility; warn]
  C2 -->|yes| E2["GH_HOST=host gh repo create owner/repo --vis"] --> V
  C2 -->|no| S2[stop: fix and re-run, or choose file]
  V -->|other failure| S2
```

Re-run rules:
- With a stored `github`: test as today. The not-found branch applies.
- With a stored `file` and no remote: the creation offer applies (Decision 8). After a successful creation, go to the migration (Decision 9).
- With a stored `file` and a remote: unchanged; no test.

### Migration (`references/migrate-issues.md`)

Preconditions:
- The repo was created in this run.
- The stored tracker is `file`.
- `git show <integration_branch>:docs/ISSUES.md` has open entries.

Procedure:
1. **In flight.** Run the same procedure as the other skills' preconditions. If any unit is in flight, name the units, say that migration is not offered while units are in flight, and keep `file`.
2. **Offer.** List the open issues (`#<n> — <title>`) and offer the one-time migration. Declined → keep `file`.
3. **Create.** For each issue in ID order, run `gh label create <type> 2>/dev/null || true` and `gh issue create`. Record the old → new mapping. Failures follow Decision 15.
4. **Record.** Rewrite each migrated entry into `## Closed` with `Status: moved` and `- **Moved to:** <url>`. Set `issue_tracker: github` in step 4's derived values.
5. **Commit.** In step 6, after the bootstrap commit and on the integration branch, commit `docs: migrate open issues to GitHub`.

### Step 4, step 6, and step 7 changes

- **Step 4:** `issue_tracker` is `github` when step 3 verified `gh` access. That includes a repo created this run on a first run, or on a re-run with an accepted migration. It is `file` otherwise.
- **Step 6:** after committing, for a remote: push `default_branch` with `-u` if the remote lacks it; then, under gitflow, the integration branch as today. A rejected push is a **stop**; never force-push.
- **Step 7:** the report adds whether a repository was created (its URL and visibility) and the migration result (the mapping, or why it was not offered or was declined).

### Spec changes (`docs/process.md`)

- **"GitHub access"** gains:
  - the creation offer;
  - the account clarification;
  - the rule that a repo is created only on the user's yes.
- **`issue_tracker` rule:** `file` when there is no remote and the user declined creation (or `gh` is unavailable), and the migration exception.
- **ISSUES.md format:** add the `moved` status and the `Moved to:` field.
- **Settings comment:** `decided by landmark-init`.
- **Capability table, init row:**
  - Required: `git`; `gh` if a GitHub remote exists.
  - Optional: `gh` logged in with no remote → offer to create the repository; otherwise `issue_tracker: file`.

## Testing

There is no test runner for skill behavior. Correctness is checked as follows:

1. `./scripts/check.sh` after every step (`test_command`). It covers frontmatter, the 300-line limit, that `references/migrate-issues.md` exists, and self-containment.
2. Check the `gh` flags with `--help`, without side effects:
   - `gh repo create --help` (`--source`, `--remote`, `--private|--public|--internal`);
   - `gh auth status --help` (`--json hosts`);
   - `gh auth switch --help`;
   - `gh org list --help`.
3. A scenario walk-through in the review. Each branch of the step 3 flowchart is traced against the written `SKILL.md` text:
   - no remote: gh missing, declined, accepted;
   - several hosts;
   - several accounts;
   - not found;
   - stored `file` re-run: blocked by in-flight units, declined, accepted, partial failure.

The implementation does not create a real GitHub repository. Manual test steps for the hand-over (`manual_review: none`):

1. `mkdir /tmp/lm-init-test && cd /tmp/lm-init-test && git init -b main`, then run `landmark-init`.
2. Confirm the offer appears and lists your account(s) and orgs, with `private` preselected and the history warning shown.
3. Accept with private. Confirm:
   - `gh repo view` shows the repo as private;
   - `main` and `dev` are on the remote, with `main` as GitHub's default branch;
   - `issue_tracker: github`.
4. Repeat in a fresh directory and decline. Confirm `issue_tracker: file` and that no repository was created.
5. Migration:
   1. In a fresh directory, `git init -b main`, run `landmark-init`, and decline the creation (`issue_tracker: file`).
   2. Open one issue with `landmark-issue`, with a backtick span such as `` `npm test` `` in its current state.
   3. Re-run `landmark-init`, and accept both the creation and the migration. Confirm:
      - the GitHub issue body has the backtick span verbatim and the `Migrated from docs/ISSUES.md #1` footer;
      - the `docs/ISSUES.md` entry sits under `## Closed` with `Status: moved` and `Moved to:`;
      - a separate `docs: migrate open issues to GitHub` commit exists;
      - `issue_tracker: github`.
6. Not found (only if you have a second account logged in): set `origin` to a private repo owned by the other account, make the first account active, and run `landmark-init`. Confirm that it stops, lists both accounts, and switches only on your yes.
7. Clean up with `gh repo delete <owner>/<name> --yes` for each test repository; this needs the `delete_repo` scope, otherwise delete it in the web UI.

## Steps

- [x] 1. Spec: update `docs/process.md`:
  - "GitHub access" and the `issue_tracker` rule;
  - the settings comment;
  - the ISSUES.md format (`moved`, `Moved to:`);
  - the capability table's init row.

  Update `README.md` line 99 to match. Run `./scripts/check.sh`.
- [x] 2. `landmark-init` repo creation:
  - rewrite step 3 per the flowchart (creation offer, host and account selection, switching on yes, owner/name/visibility, history warning, not-found branch);
  - step 4 `issue_tracker` derivation;
  - step 6 push of `default_branch`;
  - step 7 report lines;
  - the settings comment in `assets/AGENTS.md`.

  Run `./scripts/check.sh`.
- [x] 3. Migration:
  - add `skills/landmark-init/references/migrate-issues.md` (in-flight check, offer, create, record, failure handling);
  - wire it into steps 3, 4, 5, 6, and 7 (re-run with stored `file`, the separate commit);
  - update the status comment in `skills/landmark-issue/assets/ISSUES.md`.

  Run `./scripts/check.sh` and the `gh --help` flag checks.

## Risks & open questions

- *Accepted:* when a migration is blocked by units in flight, the repo stays on `file`. Because of Decision 9, init never offers the migration again; switching later is outside Landmark.
- *Accepted:* `internal` visibility fails for orgs without GitHub Enterprise Cloud. `gh repo create` reports the error, and Decision 1's stop path offers another choice.
- *Accepted:* behavior is verified by walk-through, not execution, because creating real repositories during the automated run is a side effect the user did not authorize.

## Implementation notes

- 2026-12-01 (minor): step 6 pushes the integration branch whenever the remote lacks it, not only when init just created `dev`. Without this, a re-run that creates the repository for an existing `dev` would push `main` but leave `dev` (the PR base) off the remote. Same check (`git ls-remote`) and order as Decision 6.
- 2026-12-01 (minor): the step 1 spec text said an abandoned migration closes the GitHub issues already created; corrected to Decision 15 (init lists them for the user to close).
- 2026-12-01 (minor): migration stops before the offer when `docs/ISSUES.md` has uncommitted changes in the main checkout, because the migration rewrites that file and is offered only in this run.
- 2026-12-01 (minor): `skills/landmark-issue/assets/ISSUES.md` also gained a commented `Moved to:` field; removed again in review (finding 5), because `landmark-issue` copies that example into new issues. The field is documented in `docs/process.md` only.
- 2026-12-01 (minor, review): step 3 names two shared procedures, **Switching account** and **Creating the repository**, which 3a and 3b call by name; the behavior is unchanged (Decision 14 kept: creation stays inline).
- 2026-12-01 (minor, review): migration checks, before creating any issue, that `landmark-init` steps 5–6 will not stop on the marker pair or the integration-branch checkout. Any other stop after the first issue is created is treated as abandon (Decision 15 extended to every stop).
- 2026-12-01 (minor, review): before retry or abandon, migration searches GitHub for issues a failed call created (by the footer line), so retry never duplicates them.

## Review

Mode: sub-agents

Three fresh-context reviewers (A conformance & correctness, B code quality, C security & scalability) on `origin/dev...feature/1-init-create-github-repo`. A found the plan implemented as specified, with no blockers. `./scripts/check.sh` passed for all three.

**Fixed (related):**

| # | Severity | Lenses | Finding | Commit |
| - | -------- | ------ | ------- | ------ |
| 1 | major | C | Migration pasted ISSUES.md text into double-quoted `gh` arguments; backticks would run commands and `$` expand, corrupting the migrated issues. Now single-quoted title and quoted-heredoc `--body-file -`. | fix: pass migrated issue text to gh without shell interpretation |
| 2 | minor | A, B, C | A stop between creating issues (3c) and the step 6 commit orphaned them. Now: foreseeable stops are checked first, and any later stop is treated as abandon. | fix: never leave migrated GitHub issues unrecorded by a foreseeable stop |
| 3 | minor | C | Retry could duplicate an issue a failed call had created. Now it looks the issue up by its footer first. | fix: find issues a failed gh call created before retrying the migration |
| 4 | minor | B | The reference file used "step N" for both its own sections and `landmark-init` steps. | fix: name landmark-init steps explicitly in the migration reference |
| 5 | minor | B | `Moved to:` in the issue template would be copied into new issues. | fix: keep Moved to out of the new-issue template |
| 6 | minor | A | `gh repo view <owner>/<repo>` used gh's default host, which is wrong when several hosts are logged in. Now `GH_HOST=<host>`. | fix: target the remote's host in the gh repo view check |
| 7 | minor | B | Step 3 cross-referenced 3a sub-steps from 3b about eight times. Now two named shared procedures. | fix: share account switching and repo creation between 3a and 3b |
| 8 | minor | B | The manual tests skipped the migration and not-found paths. | fix: cover migration and not-found paths in manual tests |

**Deferred nits (automated mode):**
- `gh org list` lists at most 30 organizations by default; consider `--limit` or accepting a typed owner (C).
- `gh label create` runs once per migrated issue rather than once per type (C).
- Step 3's "any other failure" stop still offers "create the repository on the remote", which 3b now handles (B).
- The 3c condition is stated at the call site, the heading, and the reference intro (B).
- The step 4 `issue_tracker` derivation does not itself say that a stored value wins; step 4's intro does (B).

**Unrelated, deferred:**
- `landmark-issue` step 3 passes `--body "<body>"` in double quotes, the same shell-interpretation risk as finding 1, for issues drafted in conversation (C).
- `scripts/check.sh` checks only `SKILL.md` for cross-skill references, not `references/` files (B).

**Dismissed:** none.

Update from `origin/dev`: already contained; no rebase needed.

Hand-over at: 4cb3ee984c

Sign-off: 2026-12-02, "lgtm, file and merge" (review sign-off and merge request).
