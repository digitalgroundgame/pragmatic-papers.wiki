[← Table of Contents](https://github.com/digitalgroundgame/pragmatic-papers/wiki#table-of-contents)

## Overview

Our branch protection rules require a Pull Request (PR) to be reviewed and approved before merging.

A hotfix patches production (`main`) directly, then is **back-merged** into `dev` so the branches stay in sync. The [`pnpm hotfix`](https://github.com/digitalgroundgame/pragmatic-papers/blob/dev/scripts/hotfix.ts) script opens the hotfix PR; the [Release workflow](https://github.com/digitalgroundgame/pragmatic-papers/blob/dev/.github/workflows/release.yml) tags it and normally does the back-merge for you.

The flow is:

```
hotfix/v1.0.1           →  PR → main    (branch off main, bumps package.json)
chore/back-merge-v1.0.1 →  PR → dev     (branch at main, merge commit into dev; opened and merged by CI)
```

## Why is this necessary?

Hotfixes on `main` let us ship time-sensitive patches to production without waiting for the weekly [release train](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Creating-Releases). Back-merging ensures `dev` has all production changes, keeping the branches' content in sync.

The back-merge also unblocks the train: a candidate cut before the hotfix would conflict with `main` (on `package.json`'s version, at least), so the train closes that candidate's release PR and cuts nothing until the hotfix is back-merged into `dev`.

> [!NOTE]
> The script requires the [GitHub CLI (`gh`)](https://cli.github.com). Versions use [semantic versioning](https://semver.org/); a hotfix is a patch bump (e.g. `1.0.0` → `1.0.1`).

## Step by Step

### Phase 1 — branch off `main`, bump, PR → `main`

```bash
pnpm hotfix 1.0.1 --phase 1
```

This checks out `main`, creates `hotfix/v1.0.1`, bumps `package.json` to `1.0.1`, pushes, and opens a PR to `main` (which runs CI). Make your fix on the branch before or after the bump, then **get it reviewed and merge it into `main`.**

When it merges, the Release workflow tags `v1.0.1` and creates the GitHub release automatically, so there is no manual tagging step.

> [!TIP]
> The script waits and confirms the PR actually merged before continuing into phase 2 — leave it running, or stop it there and let the Release workflow do the back-merge.

### Phase 2 — back-merge `main` → `dev` (automatic)

After tagging, the Release workflow opens **"Back-merge v1.0.1 into dev"** from a `chore/back-merge-v1.0.1` branch at `main`'s commit, and merges it with a **merge commit** once its checks pass. It merges as the release App, which can bypass `dev`'s merge queue: the queue only squashes, and a squash would leave `dev` diverged from `main`. It doesn't wait for the **Review acknowledged** check, because `main` already reviewed this code.

If the PR is still open afterwards, the workflow left it for a person: a check failed, it conflicts with `dev`, or the checks took too long. Then:

- **Merge it by hand with a merge commit, using the ruleset bypass.** Don't add it to the merge queue or enable auto-merge (the queue squashes), and don't use **Update branch**.
- To resolve conflicts, merge `origin/dev` into the back-merge branch (a merge commit, never a rebase).

### Phase 2 by hand (fallback)

If the workflow couldn't open the PR (it warns and skips when the release token isn't configured), open it yourself:

```bash
pnpm hotfix 1.0.1 --phase 2
```

This branches `chore/back-merge-v1.0.1` off the updated `main`, pushes, opens a PR to `dev`, and waits for you to merge it — by hand, with a merge commit, as above. If the workflow already opened the PR, the script reuses it.

> [!NOTE]
> After the back-merge, `main` will show as "1 behind" `dev`. This is expected — the merge commit exists only on `dev`, but no content has diverged. The branches are in sync.

## Manual fallback

If you can't run the script, the equivalent manual steps are:

```bash
# Phase 1
git checkout main && git pull origin main
git checkout -b hotfix/v1.0.1
# …make the fix and bump package.json to 1.0.1…
git commit -am "Bump package.json to v1.0.1"
git push origin hotfix/v1.0.1
gh pr create -f -B main            # review, then merge (Release workflow tags it and opens the back-merge)

# Phase 2 (only if the Release workflow didn't)
git checkout main && git pull origin main
git checkout -b chore/back-merge-v1.0.1
git push origin chore/back-merge-v1.0.1
gh pr create -f -B dev             # merge with a REGULAR MERGE (not squash); ignore "Update branch"
```

## Further Reading

- [Creating Releases](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Creating-Releases)
- [Creating Pull Requests](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Creating-Pull-Requests)
