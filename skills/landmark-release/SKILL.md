---
name: landmark-release
description: Release the integration branch to production under gitflow — draft notes from the commits since the last release, bump the version, open the integration → production PR, merge it with a merge commit on the user's yes, tag it, and sync production back into the integration branch. Use when the user says "release", "cut a release", "ship to production", "merge dev into main", or "tag vX.Y.Z".
---

# landmark-release

Promote `<integration_branch>` to `<default_branch>`. This is the integration → production merge, a human decision: the user starts it, confirms the version and notes, and says yes to the merge. Nothing here runs on an agent's own initiative.

## Preconditions

1. Read the `## Landmark settings` block in `AGENTS.md`. If absent, **stop** and suggest `landmark-init`. Note `branching`, `default_branch`, `integration_branch`, `issue_tracker`, `test_command`, `version_command` (a missing key counts as empty).
2. `branching` must be `gitflow`. Under `trunk` there is nothing to promote: every merge into `<default_branch>` is already a release. **Stop** and say so; if the user wants a tag, they can ask for one explicitly.
3. Work in the main checkout (first entry of `git worktree list`). If it has uncommitted changes, **stop** and ask the user to commit or stash them.
4. Sync both branches: `git fetch` if a remote exists; check out `<default_branch>` and then `<integration_branch>`, each with `git pull --ff-only` only if it has an upstream. A pull that cannot fast-forward is a **stop**.
5. `git log --oneline <default_branch>..<integration_branch>`. Empty → **stop**: there is nothing to release.

## Rule

If any step cannot be completed as written, stop, say what is missing, and offer the documented alternative. Do not improvise. Never force-push, never bypass branch protection, never delete either branch.

## Steps

### 1. Draft the release

- **Last release:** the newest tag reachable from `<default_branch>` (`git describe --tags --abbrev=0 <default_branch>`); none → this is the first release. Note the tag format in use (`v1.2.3` or `1.2.3`) and keep it.
- **Notes:** the commits in `<default_branch>..<integration_branch>`, grouped by type (`feature`, `fix`, `chore`, `docs`; per-step commits of one plan collapse into one line per issue, with the PR or issue number). List breaking changes first: commits with a `BREAKING CHANGE:` footer or `!` after the type, and plan Decisions that removed or changed a public interface.
- **Version:** propose the next semantic version from the last tag: a breaking change → major (minor while the major version is `0`), any `feature` → minor, otherwise patch. Name the files that hold the version (`package.json`, `Cargo.toml`, `pyproject.toml`, …).
- **Checks:** run `test_command` on `<integration_branch>`; a failure is a **stop**. Empty `test_command` → say so.
- **Units in flight** (local `feature/`, `fix/`, `chore/`, `docs/` branches whose plan is not done): list them as *not included*.

### 2. Confirm

Show the version, the notes, and the check results, and ask the user to confirm or edit them, in one question. Nothing is written before this answer. Ask in the same question whether to merge once the release PR's checks pass (merging is a separate yes; "release and merge" in the request already gives it).

### 3. Bump the version

On `<integration_branch>` in the main checkout:

- `version_command` set → run it with `{version}` replaced (for example `npm version {version} --no-git-tag-version`).
- Empty → edit the version in the files named in step 1, and the lockfile if the package manager records the version there. Offer once to record the command that would have done this as `version_command`; only on an explicit yes, add it to the settings block in the same commit.
- A project with no version file: skip the bump and say so; the tag is the version.

Commit `chore: release <tag>`. Push if `<integration_branch>` has an upstream; a rejected push is a **stop**: show the error.

### 4. Open the release PR

`issue_tracker: github`:

```
gh pr create --base <default_branch> --head <integration_branch> --title "release: <tag>" --body-file <notes file>
```

Use a notes file outside the repository. If a PR from `<integration_branch>` to `<default_branch>` is already open, update its title and body instead of opening a second one.

`issue_tracker: file`: there is no PR. Show the notes, `git log --oneline <default_branch>..<integration_branch>`, and `git diff --stat <default_branch>...<integration_branch>` as the release message.

### 5. Merge, on the user's yes

Without that yes from step 2, **stop** here: report the PR and say the merge is theirs to request.

- `github`: wait for the checks (`gh pr checks <pr> --watch`; a failing check is a **stop**). Then `gh pr merge <pr> --merge`. Always a merge commit, whatever `merge_strategy` says: squashing or rebasing would leave `<integration_branch>`'s history outside `<default_branch>`. Never pass `--delete-branch`. If GitHub refuses because mergeability is still being computed, wait briefly and retry once; any other refusal is a **stop**.
- `file`: `git checkout <default_branch>`; `git merge --no-ff <integration_branch> -m "release: <tag>"`; push only if it has an upstream (a rejected push is a **stop**).

### 6. Tag

Fetch, then look for `<tag>` on the merge commit (`git tag --points-at <merge commit>`); a release workflow may have created it. Present → report it. Absent → ask whether to create it; only on yes: `git tag -a <tag> -m "release: <tag>" <merge commit>` and `git push origin <tag>` if a remote exists. Never move an existing tag.

### 7. Sync back

Bring `<default_branch>` into `<integration_branch>` so the next release starts from a shared history: in the main checkout, check out `<integration_branch>`, pull if it has an upstream, then `git merge --ff-only <default_branch>` (`origin/<default_branch>` with a remote). If that cannot fast-forward (`<integration_branch>` moved during the release), `git merge <default_branch> -m "chore: sync <default_branch> into <integration_branch> after <tag>"`; conflicts are a **stop**. Push if it has an upstream.

### 8. Report

The release PR (or local merge) and its merge commit, the tag and whether the workflow or you created it, the workflow runs the merge started on `<default_branch>` (`gh run list --branch <default_branch> --limit 5` with `github`), the sync result, and the units of work not included.
