## Monorepository Migration Guide

This guide aims to ease up the transition between working with the old repositories and this mono-repository.

### Highlights

- No more `yarn`, always use `pnpm` instead.
- No more `yalc`, we always use the latest version of everything.
- No need to work from a subfolder, work from the root.

### Migrate work

Place yourself on the target branch, and use the `pnpm migrate-branch` script to migrate any branch from an old repository.

Ex:

```shell
# My old branch was initiated from develop.
git checkout develop
# Migrate my old branch.
pnpm migrate-branch ledger-live-desktop my-branch
# Eventually resolve conflicts and:
# git merge --continue
```
