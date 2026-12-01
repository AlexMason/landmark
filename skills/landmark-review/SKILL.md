---
name: landmark-review
description: Review an implemented Landmark branch with three fresh-context reviewers (plan conformance & correctness, code quality, security & scalability), reconcile their findings, fix or file them, then hand the user a manual-review package (a running dev environment when the plan asks for one). Runs unattended through the fixes when the plan's mode is automated. Use when the user says "review", "code review", or a plan has status implemented or in-review.
---

# landmark-review

Independent eyes on the diff before it leaves the branch. The reviewers must not share context with the agent that wrote the code.

## Preconditions

1. Read the `## Landmark settings` block in `AGENTS.md`. If absent, **stop** and suggest `landmark-init`.
2. Locate the plan: named by the user, or the single plan with `status: implemented` or `in-review`. Plans in flight live on their feature branches, so look in `docs/plans/` on `<integration_branch>` and in the plan file each local `feature/`, `fix/`, `chore/`, or `docs/` branch adds (`git diff --name-only <integration_branch>...<branch> -- docs/plans/`, read from the branch tip; the branch copy wins). Ask if several; **stop** if none and suggest `landmark-status`.
3. Validate `status`: `implemented` → fresh review; `in-review` → read the plan's **Review** section, which records the mode chosen and how far it got, and resume there (if the section is empty, or holds only a `Mode:` line recorded at plan approval, start at step 2); anything else → **stop** and explain.
4. Enter the workspace named by the plan's `workspace:` field; the *work branch* is the plan's `branch`. `worktree` → find the work branch's worktree with `git worktree list --porcelain`; if there is none, create it at `../<repo>.worktrees/<branch with / replaced by ->` with `git worktree add` (`<repo>` is the main checkout's directory name; if the main checkout has the branch checked out, **stop** and ask when it is dirty, otherwise `git checkout <integration_branch>` there first), then run `worktree_setup` in it when the settings block sets one (a failure is a **stop**). `in-place` → the main checkout (first entry of `git worktree list`); if it is not on the work branch, **stop** and ask when it is dirty, otherwise `git checkout <work branch>`. `workspace` empty → **stop**: the plan was never implemented through `landmark-implement`; suggest it. `existing-branch` → **stop**: that value comes from Landmark 0.1 and is no longer supported; its current plan copy is on the plan's `work_branch`; offer to finish it there through the quick lane (on the user's explicit instruction) or to re-plan. Any other value → **stop** and ask the user to pick `worktree` or `in-place`, and record the answer in the plan. Run every command from the workspace. If it has uncommitted changes, **stop** and ask the user to commit or stash.

## Rule

If a step cannot be completed as written, stop, say what is missing, and offer the documented alternative. Do not improvise.

## Steps

### 1. Mark in review

Set `status: in-review`. Commit: `docs: #<n> in review`.

### 2. Capability check — can this harness spawn fresh-context sub-agents?

Determine honestly whether you have a tool that runs a separate agent with its own context (a sub-agent, task, or worker tool) and returns its output.

If the plan's **Review** section already records a `Mode:` (automated mode records it at plan approval), do not ask: follow that mode's branch below. For `sub-agents`, still confirm the tool exists; if it does not, **stop** and say so.

**Yes →** record `Mode: sub-agents` under the plan's **Review** section, commit `docs: #<n> review started`, and proceed to step 3.

**No →** **stop** and offer these documented alternatives, in order of preference. Do not pick one for the user. Once chosen, record `Mode: <a|b|c>` under **Review** and commit before doing anything else, so a resumed session knows what was started. When the plan's `mode` is `automated` and no review mode was recorded, offer only (a) and (c) (or switching the plan to `interactive`); (b) needs the human mid-run.

- **(a) Shell-driven.** If the harness has a non-interactive mode invokable from the shell (a `-p`/`--prompt` flag or similar), write each lens prompt to a temp file outside the repo and run three separate invocations, collecting their output. Continue at step 4.
- **(b) User-driven.** Write the three filled-in lens prompts to `docs/reviews/<plan-basename>.md` (create the directory), commit it, and ask the user to run each in a fresh session and paste the findings back. End the turn. When the findings arrive — possibly in a new session — resume at step 4; delete the prompts file at step 5.
- **(c) Same-context self-review.** Only if the user explicitly accepts the lower confidence. Review each lens yourself and label every finding *"self-review, same context"* in the plan. Continue at step 4.

### 3. Dispatch three reviewers

Read `references/lenses.md` in this skill's directory. For each lens (A, B, C), build the prompt from the common preamble plus that lens, filling in:

- `{plan_path}` — the plan file
- `{branch}` — the work branch
- `{base}` — `integration_branch` from settings
- `{diff_range}` — `<integration_branch>...<branch>` (use `origin/<integration_branch>` when a remote exists)

Give each reviewer **nothing else**: not the implementation conversation, not your own opinion of the code. Run the three in parallel where the harness allows.

### 4. Reconcile

Merge the three result sets:

1. **Deduplicate.** Same location + same claim → one finding, note which lenses raised it (multi-lens agreement raises confidence).
2. **Resolve contradictions.** If reviewers disagree, read the code yourself and decide; record the reasoning.
3. **Verify blockers and majors** by reading the cited code. Downgrade or drop anything the reviewer marked unverified that you cannot confirm.
4. **Classify** each finding:
   - *Related* — caused by or within the scope of this PR.
   - *Unrelated but important* — pre-existing, discovered incidentally.
   - *Dismissed* — wrong, or a deliberate decision recorded in the plan (cite it).

### 5. Present and act

**Interactive (`mode: interactive`).** Show the user the reconciled list, grouped by classification, ordered by severity.

- For each **related** finding, offer to fix now. Each fix is its own commit: `fix: <summary> (#<n> review)`. Re-run tests after fixes.
- For each **unrelated** finding, offer to open an issue with `landmark-issue` (current state = the finding, desired state = the suggestion). Invoke it if the harness lets skills call skills; otherwise list the issues to open and let the user run it.

**Automated (`mode: automated`).** Do not ask anything.

- Fix every **related** finding except `nit`s, each as its own commit: `fix: <summary> (#<n> review)`. Re-run tests after the fixes. A fix that would need a plan amendment is a deviation. If it is *minor* — it changes no Decision, Goal or Non-goal, interface or data shape the Design describes, dependency, or step — record a dated entry under **Implementation notes** and continue; when in doubt it is not minor. Any other deviation is a **stop**: say what the fix would change in the plan, and wait for the user. A fix whose tests keep failing is a stop too.
- Do not open issues. Record `nit`s and **unrelated** findings as deferred; they are shown at the hand-over.

In both modes, record everything — findings, fixes, issues opened or deferred, dismissals with reasons — under the plan's **Review** section. If `docs/reviews/<plan-basename>.md` exists, delete it. Commit: `docs: #<n> review findings`.

### 6. Hand over for manual review

`manual_review` is `local`, `deployed`, or `none` (a plan written before these values says `true`, read as `local`, or `false`, read as `none`).

**`deployed`:** there is no hand-over here; the user gave the sign-off and merge approval when they approved the plan. Do not start `dev_environment`. Add `Sign-off: given at plan approval (manual_review: deployed)` under the plan's **Review** section, set `status: reviewed`, commit `docs: #<n> reviewed`, and continue straight into `landmark-file`, which ships (invoke it if the harness lets skills call skills; otherwise **stop** and tell the user that running `landmark-file` is the one step left). The full report below is given by `landmark-file` after the merge. Skip step 7.

**`local` and `none`: bring the branch up to date first**, so the user tests what will be merged. `git fetch` if a remote exists; if `<integration_branch>` (`origin/<integration_branch>` with a remote) is not an ancestor of the work branch, `git rebase` onto it (`merge_strategy: squash | rebase`) or `git merge` it (`merge`). Conflicts are a **stop**, in automated mode too: show them, propose resolutions, get agreement, resolve. After any change, re-run `test_command` (or the plan's stated check); a failure is a related finding. Record the update (incoming commits, conflict resolutions) under the plan's **Review** section, then add `Hand-over at: <short SHA of the work branch tip>` there, and commit.

**`local`:**

1. Start `dev_environment` from the workspace as a full restart: stop any server already running for this workspace, then start it again, rebuilding. Never rely on hot reload after the branch has changed.
2. Set `PORT` (and `HOST`) in its environment. If the usual port is taken (another unit's server, anything else), pick a free one. A command that ignores `PORT` while its port is taken is a **stop**: say so and ask. When the user wants to test from another device, use `HOST=0.0.0.0` and give the machine's LAN address; say that features needing HTTPS (installing a PWA, some device APIs) will not work over it.
3. Confirm the services are up (a health check, a curl, a log line — whatever the project offers).
4. If the settings block sets `dev_seed`, run it from the workspace. If the plan's **Testing** section calls for scenario data, load it; a script you write for that lives in the workspace (committed only if the plan includes it) or in a temporary directory outside the repository, never in `../<repo>.worktrees/` or the main checkout.
5. Give the user the manual-test steps from the plan's **Testing** section, the URL actually used (`manual_test_url` with `{port}` and `{host}` filled in, or `http://localhost:<port>`), and which data the server uses (fresh, a copy, or the user's own).

If `dev_environment` is unset (a plan older than the setting), give the steps and say the environment is theirs to bring up. If it fails to start or is unhealthy, report that, still give the manual-test steps, and let the user decide; do not hide it.

**`none`:** do **not** start `dev_environment`: give the manual-test steps and say no environment was started.

In automated mode this is where the user returns, so the hand-over message is the full report: minor deviations from the plan first (from **Implementation notes**), then what changed (by plan step), findings fixed (with commits), the update from `<integration_branch>` (with any conflict resolutions), deferred `nit`s and unrelated findings (offer `landmark-issue` for the ones worth opening), test results, and the environment or manual-test steps above.

Then **wait**. Do not proceed to filing until the user says the manual review is done.

### 7. Sign off

On the user's confirmation: set `status: reviewed`, commit `docs: #<n> reviewed`. A request to file or ship at this point ("file it", "lgtm, file it", "file and merge") **is** the sign-off: record it as such and continue straight into `landmark-file` in the same turn, passing on whether the user asked for the merge (invoke it if the harness lets skills call skills; otherwise tell the user `landmark-file` is the one step left). A plain confirmation without such a request ("lgtm", "looks good"): offer "File it with `landmark-file`?"; when the settings block sets `ship: merge`, say that filing will also merge and clean up.

### Manual-review feedback

While the user is testing, they may report a problem or ask for a change. Sort each item before touching code:

- **Within the plan's scope** (a bug in what the plan delivers, or a small change to how it behaves, within the Goal and not against a Decision or Non-goal): fix it on the branch, one commit per item, `fix: <summary> (#<n> manual review)`. A change to behavior the plan describes also gets a dated entry under **Implementation notes**; the user's request is the agreement. Re-run `test_command` (or the plan's stated check), restart the dev environment as in step 6 (full restart), and re-present only what changed and how to check it. Record each item and its commit under the plan's **Review** section, as *manual review*.
- **Against a Decision or Non-goal, or a new capability:** this is a plan amendment. Say which Decision or Non-goal it touches, propose the amendment, and continue only on the user's yes (update the plan's affected sections and **Implementation notes**, commit `docs: amend plan for #<n> — <reason>`), then fix as above.
- **Outside this unit of work** (a different feature, a pre-existing bug): do not fold it in. Offer `landmark-issue` for it, and keep going with this one.

Do not re-run the three reviewers for these fixes unless the user asks, or a fix is not small and local: it changes a public interface or data shape, touches authentication, authorization, input handling, or data deletion, or spans several modules. Then re-run them on the fixes only: `{base}` is the `Hand-over at:` commit recorded in the **Review** section and `{diff_range}` is `<that commit>..<branch>`. Reconcile and act as in steps 4–5, then update `Hand-over at:` to the new tip.

Then return to the hand-over (step 6) and **wait** again.
