[← Table of Contents](https://github.com/digitalgroundgame/pragmatic-papers/wiki#table-of-contents)

> [!NOTE]
> This page describes the repo once [#1210](https://github.com/digitalgroundgame/pragmatic-papers/pull/1210) is on `dev`. A branch cut before it still has screenshot baselines; `tests/e2e/README.md` on that branch says how they work.

## Overview

The E2E suite no longer takes screenshots. There are no committed baselines, no `pnpm test:e2e:update-snapshots`, no **Update snapshot baselines** workflow and no `needs screenshots` label. This page keeps its old name so existing links still land here.

Playwright E2E tests in `tests/e2e/*.spec.ts` are **functional only**: each spec loads a seeded page and asserts what a reader can see and do on it. `tests/e2e/README.md` in the main repo is the source of truth; this page is a summary.

## Where Visual Changes Are Reviewed

- **Storybook.** Every block and component has a colocated `*.stories.tsx`. CI renders each story in Chromium, runs its `play` function and fails on any axe violation, then publishes the build for the PR. When a PR changes components, CI links each one's story at the top of the PR description. `/storybook` on a PR's site preview redirects to its Storybook.
- **The PR's site preview.** The **Preview** link at the top of the PR description opens the PR's own deployment (`pr-<number>.pragmaticpapers.com`), for checking a change on a real page.

Changed how something looks? Add or update its story, run `pnpm test:storybook`, and look at both links on the PR. There is nothing to regenerate and nothing for a bot to commit.

## What E2E Tests Cover

They are the slowest tests we have, so they cover only what needs the real server and a real browser together: following links between pages, code that loads on first interaction, focus and scrolling, the clipboard, layout, the drilldown's URL state, and structured data on real pages. A component's own markup and states belong in its unit test or Storybook story.

## Running Them

```sh
pnpm test:e2e                          # chromium
pnpm test:e2e:all                      # chromium, firefox, webkit, mobile and tablet
pnpm test:e2e -- tests/e2e/foo.spec.ts # any Playwright arguments after --
```

The script starts a throwaway Postgres in Docker, seeds it with `scripts/seed-e2e.ts`, starts a Next.js server on it and runs Playwright against it. It never touches your dev database. The HTML report lands in `playwright-report/`.

In CI, the **E2E tests** job in `.github/workflows/playwright.yml` runs the suite inside the pinned Playwright image, against the app image the PR's preview deploys.

## Writing a Test

- Assert behaviour a reader depends on: what renders, where links go, what a click opens. Prefer roles and accessible names over CSS selectors.
- Check the component's story and unit test first. When a check needs the page, add it to a test that already loads that page (with `test.step`) rather than paying for another page load.
- Go to a seeded page by its slug from `scripts/seed-e2e.constants.ts`. Wait on a condition (`expect(...)` retries), never on `waitForTimeout`.
- The specs only read the seed. A test that has to write should create its own record rather than change a seeded one, because CI runs them on two workers in no fixed order.

## Bumping the Playwright Version

The Playwright Docker image ships the browsers for one Playwright release, so the image tag and `@playwright/test` move together:

1. Bump `@playwright/test` in `package.json` and run `pnpm install` to update `pnpm-lock.yaml`.
2. Update the image tag (`mcr.microsoft.com/playwright:v<version>-<codename>`) everywhere it's pinned: `.github/workflows/ci.yml` (the Storybook job) and `.github/workflows/playwright.yml`. Match the codename (`noble`/`jammy`/etc.) across them, not just the version.
3. Run `pnpm exec tsx scripts/check-playwright-image-pin.ts` to confirm the tag is in sync everywhere before committing.

The pin check also runs in its own **Playwright pin check** workflow on pushes to `dev`/`main` that touch the lockfile or the pinned files. A drift shows up as a failed Actions run on trunk; it never blocks a PR.

## Further Reading

- [Getting Started](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Getting-Started) — local setup, including private font access
- [Pull Request Checklist](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Pull-Request-Checklist)
- [Creating Pull Requests](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Creating-Pull-Requests)
