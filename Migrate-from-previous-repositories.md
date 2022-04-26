## Monorepository Migration Guide

This guide aims to ease up the transition between working with the old repositories and this mono-repository.

### Some Differences

#### Package manager

`yarn` has been replaced with `pnpm` for performance (and other) reasons.

Be weary that `pnpm` is stricter and will prevent accessing other packages dependencies if not declared.

A lot of third party packages we use **and** our own code had to be patched in order to work.
Check out the `.pnpmfile.cjs` file for more details.

#### Local packages

As the monorepository is a pnpm [workspace](https://pnpm.io/workspaces) it will use the locally compiled version of packages instead of downloading them from the npm registry.

It means that we should not use `yalc` anymore to use a specific version of a package locally.
Just make sure to build the package before running the dependent (ex: build common before running lld).

Scripts relying on `turborepo` should do that automatically.

### Migration

A tool has been developed to easily pick up a branch that has been started on the old repositories and port it over to the monorepo.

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
