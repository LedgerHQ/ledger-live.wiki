Here you will find a collection of common and less common error showing up in CI, as well as some ideas on how to fix them.

## Node Action Cache Error (DEPRECATED: we now use our own s3 for cache)
<img width="1055" alt="CleanShot 2022-07-12 at 11 27 46@2x" src="https://user-images.githubusercontent.com/671786/178458935-d5132cee-8539-4e38-b4d6-9ab72f7dcddd.png">

This might happen sometimes, it is usually not related to our runners, nor is it something that we broke ourselves (or at least it shouldn't be). The most probable case is, there is an issue with the `cache` action.

### Possible solution

Temporarily deactivate the pnpm cache in `node-setup` action (which is a pain because it's present on almost all workflows). It might also be present in `./tools/actions/composites/**`.

From:
```yml
- uses: actions/setup-node@v3
  with:
    node-version: 16.x
    cache: pnpm
    cache-dependency-path: "**/pnpm-lock.yaml"
```

To:
```yml
- uses: actions/setup-node@v3
  with:
    node-version: 16.x
    # cache: pnpm
    # cache-dependency-path: "**/pnpm-lock.yaml"
```

