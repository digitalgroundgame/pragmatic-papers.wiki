[← Table of Contents](https://github.com/digitalgroundgame/pragmatic-papers/wiki#table-of-contents)

## Overview

Our branch protection rules require a Pull Request (PR) to be reviewed before its commits merge into `dev`, and PRs land through a merge queue that squashes them.

When picking up a new issue, we create a branch from `dev` and open a PR back into `dev` when the work is complete.

The flow is:

```
feature/my-feature    →  PR → merge queue → dev
```

## Step by Step

1. Pick up an issue

Assign the issue to yourself on [GitHub Issues](https://github.com/digitalgroundgame/pragmatic-papers/issues) or the [Project Board](https://github.com/orgs/digitalgroundgame/projects/3), and set the status to **In Progress**.

2. Create a new branch from `dev`

Branch names should communicate the work being done. 

Common naming conventions: 

```
fix/*         - for bug fixes to `dev`, usually correlates with a `PATCH` version bump.
feat/*        - for new features, usually correlates with a `MINOR` version bump.
chore/*       - for updating packages and back-merging from `main`
username/*    - for those who prefer username scoped issues
```

> [!TIP]
> Its easy to search for your own branches if you use username scoped branch names at the downside of losing context such as `feature`, `chore` or `fix`.

```bash
git checkout dev
git pull origin dev
git checkout -b feat/my-feature-branch
```

3. Make your changes

```bash
git add .
git commit -m "feat: my feature message"
git push origin feat/my-feature-branch
```

> [!NOTE]
> We generally follow [Conventional Commits](https://www.conventionalcommits.org/) for our commit messages. PRs are squashed into `dev`, so the discrete commit messages are lost and the **PR title becomes the commit subject**. Give the title a Conventional Commits prefix: the release train reads those subjects to pick the next version (`feat` is a minor bump, a `!` is a major one, anything else a patch).

4. Create a pull request from your branch to `dev`

You can use Github.com to create your PR. You will be provided with a PR template to fill out to assist reviewers in testing your changes: **Context**, **Screenshots** (before and after, for a UI change) and a **Test Plan**.

You can also create a PR using GitHub CLI.

```bash
gh pr create -f -B dev
```

Make sure to link the issue in the PR description (`Closes #123`) so it closes automatically on merge.

CI fills in the top of the description, under the `Closes` line, and keeps it up to date as you push:

- links to the PR's **showcase** articles on its preview, if it has any (see [Seeding the Database](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Seeding-the-Database));
- one line with the **Preview** deployment (see [Environments](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Environments)) and the **Coverage** comment, which also holds the bundle size and Lighthouse reports;
- links to the **Storybook** pages of the components the PR changes.

Leave the hidden `<!-- ... -->` markers around those links where they are; CI rewrites what's between them.

5. Get it reviewed

A PR into `dev` needs the **Review acknowledged** check on its final commit. Someone else approves it, or, on your own PR, you add the **`ready for review`** label to get a Claude review, deal with what it finds and reply `/reviewed`. A push afterwards needs a new approval or reply. See [Claude Code Review](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Claude-Code-Review).

6. Merge it

Use **Merge when ready** to add the PR to the merge queue. The queue tests it on top of everything queued ahead of it, then squashes it into `dev`. `dev` deploys to staging.

## Further Reading

- [Pull Request Checklist](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Pull-Request-Checklist)
- [Claude Code Review](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Claude-Code-Review)
- [Creating Releases](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Creating-Releases)
