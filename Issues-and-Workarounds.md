A non-exhaustive list of things we had to do in order to make the monorepo work.


#### LLD

- In the build_app.yml github action workflow, using `pnpm i --filter="live-desktop..." --no-frozen-lockfile --unsafe-perm` to install only the smallest subset of depencencies results in an error while trying to build the app later on.

> ERROR  Cannot read property 'name' of undefined

**Workaround**: Use `pnpm i` while pnpm is broken.




