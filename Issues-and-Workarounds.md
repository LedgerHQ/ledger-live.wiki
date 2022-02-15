A non-exhaustive list of things we had to do in order to make the monorepo work.

### Global

- #### A lot of packages are not declaring their dependencies properly and we had to add them by hand to make it work.

*Why:* `pnpm` is stricter than `yarn` compared to handling transitive dependencies. 

- #### Eradicate duplicate dependencies by adding custom code in `metro.config.js` (LLM) and `.pnpmfile.cjs` (LLD).

*Why:* `pnpm` hoists dependencies in a workspace context and can duplicate them if they have different peer dependencies version.

### LLM


### LLD

- #### Github action: install all dependencies insteads of a subset.

In the build_app.yml github action workflow, using `pnpm i --filter="live-desktop..." --no-frozen-lockfile --unsafe-perm` to install only the smallest subset of depencencies results in an error while trying to build the app later on.

> ERROR  Cannot read property 'name' of undefined

*Workaround*: Use `pnpm i` while `pnpm` fixes this.
