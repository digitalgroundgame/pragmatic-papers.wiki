[← Table of Contents](https://github.com/digitalgroundgame/pragmatic-papers/wiki#table-of-contents)

## Overview

Pull requests targeting `dev` can get an automated review from Claude Code. It's opt-in per PR — add the **`ready for review`** label and the [Claude Code Review workflow](https://github.com/digitalgroundgame/pragmatic-papers/blob/dev/.github/workflows/claude-review.yml) (`claude-review.yml`) runs the repo's [`code-review` skill](https://github.com/digitalgroundgame/pragmatic-papers/blob/dev/.claude/skills/code-review/SKILL.md) against the diff and posts findings directly on the PR.

> [!NOTE]
> Claude never approves a PR or requests changes, and its review is not a required check. What gates merging into `dev` is the **Review acknowledged** check, which only a person can give (see [The Review Gate](#the-review-gate)). The workflow's own check does go red when the review reports a blocker, to mark the commit it reviewed.

## What It Looks For

CI already enforces lint (`pnpm lint:ci`), Prettier, `pnpm check-types`, and the test suite — Claude's review deliberately does not re-flag anything those already catch (no formatting nits, no "this could be more idiomatic TypeScript"). Instead it looks for **consequences a diff-only, pattern-matching read misses** in this specific hosting setup (self-hosted via Coolify, Cloudflare in front, Postgres via Drizzle, Payload CMS 3, Next.js 16):

- HTTP headers / `next.config.ts` `headers()` — caching, security headers, redirects
- New/renamed/removed environment variables and whether every environment (local, CI, staging, preview, production) actually has them defined
- Payload collection `access` functions and hooks — permission changes, side effects, cache-invalidation ordering
- Drizzle migrations — backward compatibility with a live production database and in-flight requests during a rolling deploy
- Caching primitives (`unstable_cache`, `React.cache`, `revalidateTag`/`revalidatePath`, `draftMode()`) — risk of serving stale or incorrectly-scoped data
- Auth/session/cookie logic, Dockerfiles/Coolify-specific env vars, Sentry config, S3/Supabase storage config, and Cloudflare-specific assumptions

Every risk claim it makes has to be backed by an actual verification step (grepping the codebase, tracing where a value is consumed) — it's instructed not to assert something is safe or unsafe from reading the diff alone, and to flag anything it can't verify (e.g. live Cloudflare config) as a manual check for the human reviewer.

It also reasons across the project's four runtime contexts — local dev, CI, preview deployments, and staging/production — since a change safe in one can break in another (e.g. a long-lived security header cached by browsers, or behavior that assumes Vercel-era defaults from before the migration to self-hosted Coolify).

## Triggering It

1. Open your PR against `dev` as usual (see [Creating Pull Requests](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Creating-Pull-Requests)).
2. Add the **`ready for review`** label.
3. The **PR events** workflow (`pr-events.yml`) sees the label and starts `claude-review.yml` on the PR's branch. It checks out the PR, runs the review, and posts a top-level summary comment plus inline comments anchored to specific files/lines for concrete findings.

Drafts are skipped: a labeled draft gets its review when it's marked ready. PRs from forks are skipped too.

The review runs once per labeling. If you push more commits and want another pass, remove and re-add the label; a newer run for the same PR cancels an older one still in progress. You don't need a second review just because you fixed what the first one found (see below).

## The Review Gate

PRs into `dev` need the **Review acknowledged** check on their final commit. A person with write access gives it one of two ways:

- **Approve the PR** with a GitHub review. This is the path for someone else's PR, and needs no Claude review.
- **Reply `/reviewed` or `LGTM`** (any case) in a comment on the PR, once a Claude review is on it and you've read it and dealt with what it found. This is the path for your own PR, which GitHub won't let you approve. The review can be CI's or one you posted locally with `/code-review --comment <pr>`.

Either way the check belongs to one commit, so **a push afterwards needs a new approval or reply** — but not a new Claude review. A reply that doesn't count (no review on the PR yet, or no write access) gets a 😕 reaction and a failed run that says why.

> [!IMPORTANT]
> Both paths record that a person read the change. Don't have an agent post `/reviewed` or `LGTM`, or approve, on your behalf; comments carrying the Claude Code footer are ignored for that reason.

Three workflows implement it: `review-ack.yml` (the reply), `review-approval.yml` (the approval) and `review-queue.yml` (reports the check inside the merge queue).

## Running It Locally

The same skill is available interactively during development:

```
/code-review
```

Run without `--comment`, it just prints the findings to your session — nothing gets posted anywhere. This is useful for self-reviewing before opening a PR (see the "Code is self-reviewed by the author before requesting review" item in the [Pull Request Checklist](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Pull-Request-Checklist)).

To post the review to a PR, which then counts toward the review gate:

```
/code-review --comment <owner>/<repo>/pull/<number>
```

`--pending` instead of `--comment` leaves the findings as an unsubmitted review for you to edit and submit.

## Further Reading

- [Creating Pull Requests](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Creating-Pull-Requests)
- [Pull Request Checklist](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Pull-Request-Checklist)
- [How to Contribute](https://github.com/digitalgroundgame/pragmatic-papers/wiki/How-to-Contribute)
