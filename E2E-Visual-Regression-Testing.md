[← Table of Contents](https://github.com/digitalgroundgame/pragmatic-papers/wiki#table-of-contents)

## Overview

Some Playwright E2E tests in `tests/e2e/*.spec.ts` take screenshots and compare them against committed baselines in `tests/e2e/__screenshots__/`. Font rendering and antialiasing differ per OS, so baselines are only ever generated on Linux Chromium — either by CI, or locally inside a pinned Docker image that mirrors CI exactly. **Never generate or commit baselines from a bare local machine.**

## How Baselines Work

- **Local runs skip screenshot comparison** (`ignoreSnapshots` in `playwright.config.ts`), so `pnpm test:e2e` only runs functional assertions. Set `E2E_SNAPSHOTS=1` to opt in on the host OS for a quick sanity check — expect diffs on non-Linux, this is not for generating baselines.
- **A new screenshot test with no baseline yet** gets one automatically. CI's `playwright.yml` job runs with `--update-snapshots=missing`, so a genuinely new screenshot has nothing to regress against and gets committed straight to your branch — no manual step needed.
- **A mismatch against an existing baseline** fails the run and posts a "Visual regressions detected" PR comment with the actual/diff/expected images. This is never auto-committed — accepting it is a deliberate action (see below).

## Generating/Updating Baselines Locally (Docker)

Regenerating baselines used to require a push-wait-auto-commit round trip through CI. `pnpm test:e2e:update-snapshots` skips that: it runs the suite inside the same `mcr.microsoft.com/playwright:v<version>-<codename>` image CI uses (pinned to the exact `@playwright/test` version resolved in `pnpm-lock.yaml`), so the rendered baselines have the same fonts/antialiasing as CI instead of your host OS's.

Requires Docker with a running daemon (Docker Desktop works — the setup is a plain compose file, no host networking or socket mounts). Postgres and the Playwright image run as sibling services in `docker-compose.e2e.yml`.

```sh
# Update baselines that actually mismatch the current render:
pnpm test:e2e:update-snapshots

# Fill in baselines for brand-new screenshot tests:
pnpm test:e2e:update-snapshots -- --update-snapshots=missing

# Narrow to specific files/projects like any Playwright invocation:
pnpm test:e2e:update-snapshots -- --update-snapshots=changed tests/e2e/foo.spec.ts
```

> [!NOTE]
> Export `GH_FONT_READ` first (see [Private Font Setup](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Getting-Started#private-font-setup)). CI renders with the private `@digitalgroundgame/fonts` package installed, so baselines generated with the fallback font won't match.

Review the resulting PNG diffs before committing, same as you would review any other change.

## Accepting an Intentional Visual Change

When a PR run shows "Visual regressions detected" and the diff is expected (e.g. you redesigned a component), either:

- Run `pnpm test:e2e:update-snapshots` locally and push the result, or
- Run the **Update snapshot baselines** workflow on that branch (`gh workflow run update-snapshots.yml --ref <your-branch>`, or Actions tab → Update snapshot baselines → Run workflow). It runs with `--update-snapshots=changed`, so only baselines that actually differ get rewritten.
- On a PR, add the **`needs screenshots`** label instead — no CLI needed. The label is removed automatically once the run finishes, so re-adding it later triggers another regeneration.

> [!TIP]
> A full `--update-snapshots=all` regen re-renders and rewrites *every* baseline. The freshly-rendered pixels differ slightly from the committed ones due to anti-aliasing/font-hinting jitter — within tolerance, but enough to produce a few noise bytes of diff on each screenshot. Prefer `changed`/`missing` unless you're intentionally bumping the Playwright pin (below).

## Bumping the Playwright Version

The Docker image tag, the `@playwright/test` version, and every committed baseline all have to move together — this is the one time baselines legitimately need a full regeneration, since it's the one thing that changes what CI's Chromium actually renders. Treat it as a single chore:

1. Bump `@playwright/test` in `package.json` and run `pnpm install` to update `pnpm-lock.yaml`.
2. Update the image tag (`mcr.microsoft.com/playwright:v<version>-<codename>`) everywhere it's pinned: `docker-compose.e2e.yml`, `.github/workflows/playwright.yml`, and `.github/workflows/update-snapshots.yml`. Match the codename (`noble`/`jammy`/etc.) across all three, not just the version.
3. Regenerate every baseline against the new image: `pnpm test:e2e:update-snapshots -- --update-snapshots=all`.
4. Run `pnpm exec tsx scripts/check-playwright-image-pin.ts` to confirm the tag is in sync everywhere before committing.

A mismatched image runs a different Chromium build than what's actually installed, defeating the whole point of pinning. Since this only ever happens as a deliberate chore rather than something every feature branch should be gated on, the pin check runs in its own **Playwright pin check** workflow instead of as part of "Static checks" — it fires on pushes to `dev`/`main` that touch the lockfile or the pinned files, and just shows up as a failed Actions run if drift lands on trunk (e.g. an automated dependency-bump PR that has no idea the image tag needs to move too). It never blocks a PR.

## Adding a New Screenshot Test

Write the test, guarding the screenshot on Chromium and stabilizing the render:

```ts
test.skip(testInfo.project.name !== "chromium", "visual baseline captured on chromium only")
await waitForStableRender(page)
await expect(page).toHaveScreenshot("my-feature.png", { clip: shot.clip })
```

`waitForStableRender` (in `tests/e2e/helpers.ts`) waits for web fonts to finish loading, for every `<img>` in the DOM to finish decoding, and for two animation frames to flush in-flight layout/paint — the common sources of flaky screenshot diffs. Prefer clipped component screenshots (the `Screenshot`/`viewportRatioClip` helpers) over `fullPage`, and mask or avoid regions with dynamic content (dates, random ordering, media).

Push, and either let CI auto-generate the baseline, or generate it locally first with `pnpm test:e2e:update-snapshots -- --update-snapshots=missing` and commit it yourself to skip that round-trip.

## Further Reading

- [Getting Started](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Getting-Started) — local setup, including private font access
- [PR Screenshots](https://github.com/digitalgroundgame/pragmatic-papers/wiki/PR-Screenshots) — auto-attaching E2E screenshots to PR descriptions
- [Pull Request Checklist](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Pull-Request-Checklist)
- [Creating Pull Requests](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Creating-Pull-Requests)
