[← Table of Contents](https://github.com/digitalgroundgame/pragmatic-papers/wiki#table-of-contents)

## Overview

Our branch protection rules require a Pull Request (PR) to be reviewed and approved before merging.
When dev is ready to release, we open a PR directly from `dev` into `main`.

The flow is:
```
chore/v1.0.0        →  PR → dev
dev                 →  PR → main
```

## Step by Step

1. Create a new branch from `dev`


```bash
git checkout dev
git pull origin dev
git checkout -b chore/v1.0.0
```

2. Make your changes

Update the `package.json` version number. This version should match the tag in step 7.

```bash
git add .
git commit -m "Chore: Bump package.json to v1.0.0"
git push origin chore/v1.0.0
```

3. Create a pull request from your branch to `dev`

```bash
gh pr create -f -B dev
```

4. Get it reviewed and approved, then merge into `dev`.

5. Create a pull request from `dev` to `main`

```bash
git checkout dev
git pull origin dev
gh pr create -f -B main
```

6. Get it reviewed and approved, then Merge (Regular Merge) into `main`.

7. Tag the release

You will need a GPG Key registered with your GitHub User Account to sign the tag with `-s`. Signed tags get a verified badge on GitHub.com.

```bash
git checkout main
git pull origin main
git tag v1.0.0 -m "v1.0.0" -s
git push origin v1.0.0
```

> [!NOTE]
> We use [semantic versioning](https://semver.org/) for our tags.

8. Create the release
```bash
gh release create v1.0.0 --target main -t "v1.0.0"
```

## Further Reading

- [Creating Hotfix Releases](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Creating-Hotfix-Releases)