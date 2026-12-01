---
name: landmark-issue
description: Capture a unit of work as an issue — current state and desired state only, no design. Creates a GitHub issue when the repo's Landmark settings say issue_tracker is github, otherwise appends to docs/ISSUES.md. Use when the user describes a bug, feature, or task that is not yet tracked, asks for a change that has no issue, or says "create an issue", "track this", "log this".
---

# landmark-issue

Record *what* and *why*. Not *how*. Design belongs in `landmark-plan`.

## Preconditions

1. Read the `## Landmark settings` block in `AGENTS.md`. If absent, **stop** and suggest `landmark-init`.
2. Note `issue_tracker` (`github` | `file`) and `integration_branch`. Do not re-detect; the settings are authoritative.
3. **In flight.** Find the units of work still open: each local branch under `feature/`, `fix/`, `chore/`, `docs/` (`git for-each-ref --format='%(refname:short)' refs/heads/feature refs/heads/fix refs/heads/chore refs/heads/docs`) whose plan, read from the branch tip (the file `git diff --name-only <integration_branch>...<branch> -- docs/plans/` lists), is not `abandoned` and not done. A `filed` plan is done when its PR is merged (`gh pr view <pr> --json state`) or, with `pr: local`, its issue is closed; otherwise label it `PR open`, or `filing interrupted` when `pr: ""`. Show them in one line before anything else, with status and workspace, e.g. `In flight: #1 in-review (main checkout, in-place), #9 implementing (worktree), #7 PR open`. Say nothing when there are none. This is informational; do not stop.

## Rule

If any step cannot be completed as written, stop, say what is missing, and offer the documented alternative. Do not improvise.

## Steps

### 1. Gather the fields

A change request with no matching issue starts here directly. Do not stop to name this phase and offer it; the user asking for the change is the request to start. (If the user explicitly told you to commit the change directly, outside the process, that is the quick lane in the `## Landmark process` section of `AGENTS.md`, not this skill.)

From what the user has said, draft:

- **Title** — one line, imperative or noun phrase.
- **Type** — `feature` | `fix` | `chore` | `docs`.
- **Current state** — what happens today, concretely. For a bug: how to reproduce.
- **Desired state** — what should happen instead, concretely. Acceptance criteria if the user can give them.

And ask for two workflow choices; they are not design, and the plan phase needs them:

- **Mode** — `interactive` (default) or `automated`. In automated mode, once the user approves the plan, implementation, review, and the fixes for related findings run back to back without prompts. The user is next involved at the manual-review hand-over, or earlier if the run hits a stop condition (a missing tool, a plan deviation, a failure it cannot fix). Automated mode never approves a plan or signs off a review by itself; only with manual review `deployed` does the plan approval also give the sign-off and the merge approval.
- **Manual review** — when and where does the user test by hand? `local`: once the review is done, the agent brings up a dev server and waits for the user's sign-off (offer only when `dev_environment` in the settings block is non-empty). `deployed`: the user tests after the change is merged and deployed; approving the plan then also gives the review sign-off and the merge approval, so the run goes all the way through the merge (offer only with `mode: automated`). `none`: no dev server; the user gets manual-test steps at the hand-over and signs off. When `none` is the only option, record it without asking and say why.

**Repo defaults.** If the settings block sets `default_mode`, use it for **Mode** without asking. If it sets `default_manual_review` and that value is offered for this issue (see above), use it for **Manual review** without asking; otherwise ask. State each applied value and that it is the repo default, so the user can override it. A key missing from the settings block counts as empty.

**Proposing a default.** When the user says a choice is standing ("always automated"), or the last three plans in `docs/plans/` record the same `mode` (or `manual_review`) as the answer just given, offer once to set `default_mode` (or `default_manual_review`) to that value. Only on an explicit yes, edit the settings block in `AGENTS.md` on `<integration_branch>` in the main checkout, with the integration-branch procedure in step 3 (its steps 1–2, the edit, then 6–7), committing `chore: set <key> in Landmark settings`. Never change a settings key unasked.

Ask only for what is genuinely missing or ambiguous, in one batch (the workflow choices that are not defaulted included). Do not research the codebase here beyond what is needed to describe current state accurately (e.g. confirming a file or command the user named exists). Do not propose solutions. If the user starts designing, capture a one-line pointer under desired state ("user suggests X; evaluate in planning") and move on.

### 2. Duplicate check

- `github`: `gh issue list --state open --search "<key terms>"`.
- `file`: search `docs/ISSUES.md` for the key terms.

If a likely duplicate exists, show it and ask whether to add to it instead of creating a new one.

### 3. Create

**`issue_tracker: github`**

```
gh label create <type> 2>/dev/null || true
gh issue create --title "<title>" --label "<type>" --body "<body>"
```

Body format:

```
## Current state
...

## Desired state
...

## Workflow
Mode: <interactive | automated>
Manual review: <local | deployed | none>
```

If `gh` fails for auth or permission reasons, **stop** and offer two alternatives: fix auth and retry, or switch this repo to `issue_tracker: file` (edit the settings block, tell the user, then continue below). Use `gh` for every GitHub operation; never fall back to `curl`, raw API calls, or browser steps.

**`issue_tracker: file`**

Use the integration-branch procedure so tracker edits never land on a feature branch. Run it in the main checkout (first entry of `git worktree list`), never inside a linked worktree:

1. `git stash --include-untracked` **only if** the working tree is dirty. Note the branch you are on.
2. `git checkout <integration_branch>`; `git pull --ff-only` only if it has an upstream.
3. If `docs/ISSUES.md` does not exist, create it from `assets/ISSUES.md` in this skill's directory.
4. Read `Next ID: <n>`. Use `<n>` as the issue number; increment the counter.
5. Append an entry under `## Open` in the commented example's format, `Status: open`, today's date, `Plan:` left blank.
6. Commit: `docs: open issue #<n> — <title>`. Push only if the branch has an upstream.
7. `git checkout -` back to the original branch; `git stash pop` if you stashed.

### 4. Report and hand off

Show the issue number and link (or file path). Then offer:

> Plan it now with `landmark-plan`?
