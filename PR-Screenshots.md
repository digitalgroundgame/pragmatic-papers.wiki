[← Table of Contents](https://github.com/digitalgroundgame/pragmatic-papers/wiki#table-of-contents)

> [!NOTE]
> This page describes the repo once [#1210](https://github.com/digitalgroundgame/pragmatic-papers/pull/1210) is on `dev`.

## Overview

CI no longer attaches E2E screenshots to a PR. E2E tests are functional only, and a `page.screenshot()` call in a spec does nothing for the PR. This page is kept so existing links still land somewhere.

To see what a PR looks like, use the links CI keeps at the top of its description:

- **Storybook links** — one per component the PR changes, opening its stories in the PR's own Storybook build. `/storybook` on the PR's site preview redirects there too.
- **Preview** — the PR's own deployment (`pr-<number>.pragmaticpapers.com`), for checking the change on a real page.

To show a reviewer a new state of a component, add a story for it rather than a screenshot.

## Further Reading

- [E2E Testing](https://github.com/digitalgroundgame/pragmatic-papers/wiki/E2E-Visual-Regression-Testing) — what the E2E suite covers and where visual changes are reviewed
- [Creating Pull Requests](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Creating-Pull-Requests)
- [Pull Request Checklist](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Pull-Request-Checklist)
