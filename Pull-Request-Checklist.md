[← Table of Contents](https://github.com/digitalgroundgame/pragmatic-papers/wiki#table-of-contents)

## Overview

A ticket or pull request is only considered **done** when every applicable item 
in this checklist is satisfied. If an item doesn't apply to the change you can skip it.

## Checklist

### Code

- [ ] Code is self-reviewed by the author before requesting review
- [ ] Pull request has been reviewed and approved by at least one other developer
- [ ] No commented-out code or debugging artifacts left in
- [ ] No new linter warnings or errors introduced

### Testing

- [ ] The author has manually tested the change locally
- [ ] The reviewer has manually tested the change on the PR branch or staging
- [ ] COMING SOON ~~Unit tests written for new logic (or existing tests updated if behavior changed)~~
- [ ] COMING SOON ~~End-to-end tests written for new user-facing flows where applicable~~
- [ ] All existing tests pass in CI

### Database

- [ ] Any required migrations have been written and tested on the preview deploymen
- [ ] Migrations are safe to run without downtime (non-destructive, backwards compatible where possible)
- [ ] Seed data updated if necessary

### Design & UI

- [ ] Implementation matches the agreed design
- [ ] Tested across relevant breakpoints (mobile, tablet, desktop)
- [ ] No obvious accessibility regressions (keyboard navigation, color contrast, focus states)

### Deployment

- [ ] Change has been deployed to staging and verified working
- [ ] No unexpected errors appearing in logs post-deploy

### Documentation

- [ ] Wiki updated if the change affects architecture, workflows, or setup steps
- [ ] Any new environment variables are documented in the relevant environment guide
- [ ] PR description clearly explains what changed and why

## Notes

- **Unit and end-to-end test coverage is a work in progress.** Until full coverage 
  is established, manual testing by both author and reviewer is required as a 
  compensating control. New code should aim to include tests even while legacy 
  code is being caught up.
- This checklist applies to features, tasks, and bug fixes. Hotfix releases follow a 
  reduced checklist — see [Creating Hotfix Releases](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Creating-Hotfix-Releases).
- When in doubt, ask. A slightly slower review is better than a broken production deploy.

## Further Reading

- [Creating Releases](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Creating-Releases)