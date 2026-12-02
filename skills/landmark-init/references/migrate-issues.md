# Migrating file-tracker issues to GitHub

Used by step 3c of `landmark-init`, only in the run that created the GitHub repository, and only when the stored `issue_tracker` is `file`. GitHub assigns its own issue numbers, so a migrated `#3` may become GitHub `#7`; that is why units in flight block the migration.

## 1. Check whether to offer it

Read `docs/ISSUES.md` as it is on `<integration_branch>`: `git show <integration_branch>:docs/ISSUES.md`. Collect the entries under `## Open` with `Status: open`. Skip the migration, and say why in the `landmark-init` step 7 report, when:

- `docs/ISSUES.md` does not exist there, or has no open entries: nothing to migrate;
- any unit of work is in flight (below).

If `docs/ISSUES.md` has uncommitted changes in the main checkout, **stop** before the offer and ask the user to commit or discard them; the migration rewrites that file, and it is offered only in this run. Continue once the file is clean.

**In flight.** Find the units of work still open: each local branch under `feature/`, `fix/`, `chore/`, `docs/` (`git for-each-ref --format='%(refname:short)' refs/heads/feature refs/heads/fix refs/heads/chore refs/heads/docs`) whose plan, read from the branch tip (the file `git diff --name-only <integration_branch>...<branch> -- docs/plans/` lists), is not `abandoned` and not done. A `filed` plan with `pr: local` is done when its issue is under `## Closed`. If any unit is in flight, name each one (`#<n> <status>`), say that the migration is not offered while their plans and branches carry file-tracker numbers, and keep `issue_tracker: file`.

## 2. Offer

List the open issues (`#<n> — <title>`) and offer the one-time migration; preselect **no**. Say what it does:

- each open issue becomes a GitHub issue with a new number;
- its `docs/ISSUES.md` entry moves to `## Closed` with `Status: moved` and a link;
- `issue_tracker` becomes `github`, so from then on issues and PRs live on GitHub;
- closed issues stay in `docs/ISSUES.md` as history;
- it is not offered again.

Declined → keep `issue_tracker: file`; the new remote is used only for pushing. Say so.

## 3. Create

Before creating anything, check that the rest of this run can record the migration, so no GitHub issue is left unrecorded by a stop you could foresee: `AGENTS.md` does not have exactly one of the two `landmark:process` markers (`landmark-init` step 5 would stop), and the main checkout can switch to `<integration_branch>` (`landmark-init` step 6). If either fails, stop as `landmark-init` describes for that step, before any issue exists.

For each open issue, in ID order, pass the text from `docs/ISSUES.md` without letting the shell interpret it: the title in single quotes (each `'` in it written as `'\''`), and the body through a quoted heredoc (`<<'EOF'`), never inside double quotes, where backticks and `$` would run or expand.

```
gh label create <type> 2>/dev/null || true
gh issue create --title '<title>' --label '<type>' --body-file - <<'EOF'
<body>
EOF
```

Body:

```
## Current state
<Current state>

## Desired state
<Desired state>

## Workflow
Mode: <Mode>
Manual review: <Manual review>

Migrated from docs/ISSUES.md #<n>, opened <Opened>.
```

Record each mapping `#<n> → <url>` as it is created.

**A failure is a stop.** A failed call may still have created the issue on GitHub (a timeout after the write), so first look for it: `gh issue list --state all --search '"Migrated from docs/ISSUES.md #<n>" in:body' --json number,url,body` for each issue not yet in the mapping, and add a match only when its body has that exact footer line. Show the `gh` output and the mapping so far. Offer:

- **retry** the remaining issues (only those not in the mapping; never create one twice), or
- **abandon** the migration: `docs/ISSUES.md` is left unchanged, `issue_tracker` stays `file`, and the user gets the list of GitHub issues already created, to close them.

If `landmark-init` stops for any other reason after the first issue is created and before the migration commit in its step 6, treat it as **abandon**: report the mapping and the GitHub issues to close.

## 4. Record

Once every open issue is created:

- `issue_tracker` will be `github` (`landmark-init` step 4), the one existing key a re-run changes (`landmark-init` step 5).
- In `landmark-init` step 6, after the bootstrap commit and on `<integration_branch>`, edit `docs/ISSUES.md`. Move each migrated entry from `## Open` to the top of `## Closed`, with `- **Status:** moved` in place of its status line and `- **Moved to:** <url>` as its last line; leave `Next ID` and every other entry untouched. Commit `docs: migrate open issues to GitHub`, with the mapping (`#<n> → #<github n>`, one per line) as the body. It is pushed with the integration branch in the same step.
- In `landmark-init` step 7, report the mapping.
