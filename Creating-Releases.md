[← Table of Contents](https://github.com/digitalgroundgame/pragmatic-papers/wiki#table-of-contents)

## Overview

Our branch protection rules require a Pull Request (PR) to be reviewed and approved before merging. When `dev` is ready to release, we open a PR from `dev` into `main`. The [`pnpm release`](https://github.com/digitalgroundgame/pragmatic-papers/blob/dev/scripts/release.ts) script assists each step.

The flow is:

```
chore/v1.0.0        →  PR → dev         (bumps package.json)
dev                 →  PR → main        (merge commit)
```

The PRs are created by the **local script** (running with your `gh` credentials), not by a GitHub Action — Actions can't open PRs with the default token. The **tag + GitHub release are created automatically** by the [Release workflow](https://github.com/digitalgroundgame/pragmatic-papers/blob/dev/.github/workflows/release.yml) when the version bump lands on `main`.

> [!NOTE]
> The script requires the [GitHub CLI (`gh`)](https://cli.github.com). We use [semantic versioning](https://semver.org/) for our tags.

## Step by Step

### Phase 1 — branch off `dev`, bump, PR → `dev`

```bash
pnpm release 1.0.0 --phase 1
```

This checks out `dev`, creates `chore/v1.0.0`, bumps `package.json` to `1.0.0`, pushes, and opens a PR to `dev`. **Get it reviewed and merged into `dev`.**

### Phase 2 — PR `dev` → `main`

```bash
pnpm release 1.0.0 --phase 2
```

This opens a PR from `dev` to `main` and enables auto-merge **as a merge commit** so the branches don't diverge — you don't need to remember "merge, not squash" or avoid the **Update branch** button. When it merges, the Release workflow tags `v1.0.0` and creates the GitHub release automatically.

### Phase 3 — tag and release (optional / manual)

Tagging normally happens automatically via the Release workflow. If you need to tag by hand (e.g. the workflow is disabled), run:

```bash
pnpm release 1.0.0 --phase 3
```

This tags `main` with a signed tag and creates the GitHub release. Signing requires a GPG key registered with your GitHub account.

## Manual fallback

If you can't run the script, the equivalent manual steps are:

```bash
# Phase 1
git checkout dev && git pull origin dev
git checkout -b chore/v1.0.0
git commit -am "Chore: Bump package.json to v1.0.0"
git push origin chore/v1.0.0
gh pr create -f -B dev              # review, then merge into dev

# Phase 2
git checkout dev && git pull origin dev
gh pr create -f -B main            # merge with a REGULAR MERGE (not squash); ignore "Update branch"

# Phase 3 (only if not done automatically)
git checkout main && git pull origin main
git tag v1.0.0 -m "v1.0.0" -s && git push origin v1.0.0
gh release create v1.0.0 --target main -t "v1.0.0"
```

## Further Reading

- [Creating Hotfix Releases](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Creating-Hotfix-Releases)
- [Creating Pull Requests](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Creating-Pull-Requests)