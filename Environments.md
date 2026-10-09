[← Table of Contents](https://github.com/digitalgroundgame/pragmatic-papers/wiki#table-of-contents)

## Development

Most of your time will be spent working on your local development server with Docker and Node.js.

## Preview

Once you submit a Pull Request (PR), CI deploys it at `pr-###.pragmaticpapers.com` and puts a **Preview** link at the top of the PR description.

The preview runs the same image the PR's E2E tests ran against: GitHub Actions builds it once and hands it to Coolify, so previews never wait on the build server staging and production share. Closing the PR removes its preview.

> [!NOTE]
> Only PRs from a branch in this repository, opened by an organization owner, member or collaborator, get a preview. PRs from forks don't.

Each preview starts from a copy of the staging database, meaning your preview deployment will inherit any content that already exists on staging. This is useful to test if your migrations are working properly and that your changes are backwards compatible.

This also means any login credentials you use on staging can also be used on preview deployments, so that you can log in and test your changes in the admin.

`/storybook` on a preview redirects to the Storybook built for that PR (see [Reviewing Visual Changes](https://github.com/digitalgroundgame/pragmatic-papers/wiki/PR-Screenshots)).

## Staging

The `dev` branch deploys to https://staging.pragmaticpapers.com.

Reach out to an organization team member to gain access to the https://staging.pragmaticpapers.com environment.

All previews use staging as their database to copy from. Be sure to create useful mock content on staging so that the entire team can benefit from those mocked pages.

`/storybook` on staging redirects to the Storybook built from `dev`.

## Production

Production is located at https://pragmaticpapers.com. 

Production is only accessible by trusted members on a need-to-have basis.

## Edge Cache

Production, staging and previews all sit behind Cloudflare, which caches public pages for 10 minutes and can serve a stale copy for up to a day while it fetches a fresh one. Saving or publishing content in the admin purges that deployment's own hostname, so readers see the change right away.

How each environment is configured in Coolify is recorded in [`dockerfiles/README.md`](https://github.com/digitalgroundgame/pragmatic-papers/blob/dev/dockerfiles/README.md).

## Further Reading

- [Architecture](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Architecture)
