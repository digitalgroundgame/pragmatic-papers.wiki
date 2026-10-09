[← Table of Contents](https://github.com/digitalgroundgame/pragmatic-papers/wiki#table-of-contents)

## Overview

Releases run on a weekly **release train** ([`release-train.yml`](https://github.com/digitalgroundgame/pragmatic-papers/blob/dev/.github/workflows/release-train.yml), [`scripts/release-train.ts`](https://github.com/digitalgroundgame/pragmatic-papers/blob/dev/scripts/release-train.ts)). It cuts a candidate after Wednesday's dev meeting and puts it live at midnight going into Sunday, leaving a day to check production before Monday's articles. The train opens the PRs; **nothing reaches production without a person**: the bump PR waits on a merge, and the release PR on an approval.

The flow is:

```
release-train/bump-v1.2.0  →  PR → dev    (bumps package.json; this commit is the candidate)
release-train/v1.2.0       →  PR → main   (a branch at the candidate's commit; merge commit)
```

The [`pnpm release`](https://github.com/digitalgroundgame/pragmatic-papers/blob/dev/scripts/release.ts) script remains for cutting a release by hand (see [Releasing by hand](#releasing-by-hand)).

> [!NOTE]
> We use [semantic versioning](https://semver.org/) for our tags. The train works the next version out from the commit subjects on `dev` since the last candidate: a `!` (e.g. `feat!:`) makes it a major bump, any `feat` a minor one, anything else a patch. PRs are squashed, so those subjects are PR titles.

## The Weekly Schedule

| When | What the train does | What a person does |
| --- | --- | --- |
| **Thursday**, midnight Pacific | Opens **"Bump package.json to vX.Y.Z"** into `dev`: the next candidate. PRs merged Wednesday evening make it. | Review and merge it like any PR, by Friday morning for it to go out that weekend. |
| **Saturday**, 16:00 UTC (8am PST / 9am PDT) | Once a merged candidate has spent a day on staging (`SOAK_DAYS`, 1), opens **"Release X.Y.Z"** into `main` from a branch at the candidate's bump commit, not `dev`'s tip. | Check staging and **approve** the release PR during the day. |
| **Sunday**, midnight Pacific | Merges the release PR with a **merge commit**, if a maintainer has approved it and its checks are green. | Check production on Sunday. |

When the release PR merges, production deploys and the [Release workflow](https://github.com/digitalgroundgame/pragmatic-papers/blob/dev/.github/workflows/release.yml) tags `vX.Y.Z` and creates the GitHub release.

Things to know:

- **Cron is UTC.** The midnight runs are at 08:00 UTC: midnight PST, 1am PDT.
- **Unapproved, the release PR waits.** The train doesn't merge it; a person can merge it later, with a merge commit.
- **To hold a release, don't approve it** (or close it). Next week's run offers a newer one.
- **Only one candidate settles at a time**, and the bump lands on `dev` before it reaches `main`, so `main` never holds a commit `dev` lacks and nothing is back-merged.
- **After a hotfix, the train waits.** A candidate cut before a [hotfix](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Creating-Hotfix-Releases) would conflict with `main`, so the train closes its release PR and cuts nothing until the hotfix is back-merged into `dev`.

## Running the Train by Hand

Actions → **Release train** → **Run workflow**, or `gh workflow run release-train.yml`. Its inputs:

- `step` — `cut`, `promote`, `merge`, or `all` (the default: promote the candidate that has settled and cut the next one). `merge` merges an approved release PR now.
- `soak_days` — days a candidate must spend on `dev` before it's promoted (default `1`).
- `dry_run` — report the plan without opening or changing any PR.

To ship a fix that landed after the candidate without waiting a week: run it with `soak_days: 0` to cut a candidate that includes the fix, merge that bump PR, and run it again with `soak_days: 0` to open its release PR (which closes the older one).

## Releasing by Hand

`pnpm release` does the same thing from your machine, with your `gh` credentials. It requires the [GitHub CLI (`gh`)](https://cli.github.com).

### Phase 1 — branch off `dev`, bump, PR → `dev`

```bash
pnpm release 1.0.0 --phase 1
```

This checks out `dev`, creates `chore/v1.0.0`, bumps `package.json` to `1.0.0`, pushes, and opens a PR to `dev`. **Get it reviewed and merged into `dev`**, then press Enter: the script confirms the PR merged and carries on into phase 2.

### Phase 2 — PR `dev` → `main`

```bash
pnpm release 1.0.0 --phase 2
```

This opens a "Release 1.0.0" PR from `dev` to `main` and waits for you to merge it. **Merge it by hand with a merge commit** — not a squash, and don't click **Update branch**; a squash diverges `dev` from `main`. The script doesn't enable auto-merge, because these PRs are merged with a ruleset bypass, which auto-merge can't perform. When it merges, the Release workflow tags `v1.0.0` and creates the GitHub release automatically.

### Phase 3 — tag and release (optional / manual)

Tagging normally happens automatically via the Release workflow. If you need to tag by hand (e.g. the workflow is disabled), run:

```bash
pnpm release 1.0.0 --phase 3
```

This tags `main` with a signed tag and creates the GitHub release. Signing requires a GPG key registered with your GitHub account.

### Without the script

```bash
# Phase 1
git checkout dev && git pull origin dev
git checkout -b chore/v1.0.0
# …bump package.json to 1.0.0…
git commit -am "Bump package.json to v1.0.0"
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
