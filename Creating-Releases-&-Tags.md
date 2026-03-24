## Create Release Branch

```bash
git checkout dev
git pull origin dev

git checkout -b release/v2.0.1
```

- [ ] Update version in package.json

```bash
git push origin release/v2.0.1
```

- [ ] make sure it deploys

## Open a Pull Request

Point `release/v2.0.1` to `main`

## Creating the Tag

```bash
git checkout main
git pull origin main
git tag v2.0.1
git push origin v2.0.1
```