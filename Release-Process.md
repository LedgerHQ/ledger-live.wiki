# Releasing

**Note: Most of the process defined in this document has been automated using Github Actions.**

### Create Release

Once a release is ready the [Create Release](https://github.com/LedgerHQ/ledger-live/actions/workflows/release-create.yml) workflow is the first thing that needs to be run.

**Here is what happens under the hood:**

First a new branch called `release` is created from the `develop` head.

Then **changesets** is used to enter a pre-release stage:

```bash
pnpm changeset pre enter next
```

_The **prerelease** part of that script is the name of the prerelease **channel**. It can be anything. For a regular release flow, it could be something like **alpha**, **beta**, **pre** or **next**..._

Pushing to this branch will create a prerelease version of all the **affected** packages (the one targeted by a changeset) and publish them to **npm** under the tag `@chosen-prerelease-channel-name` (eg: in this case `@next`) using the [Prerelease](https://github.com/LedgerHQ/ledger-live/actions/workflows/release-prerelease.yml) workflow.

It will also trigger a build and prerelease of [**Ledger Live Desktop**](https://github.com/LedgerHQ/ledger-live/tree/develop/apps/ledger-live-desktop) (again, using the same channel name and only if affected) and publish the binaries for all 3 platforms (mac, windows, linux). They will be available for download on our CDN following this convention:

`http://download.live.ledger.com/{channel}/{os}`

If affected by a changeset [**Ledger Live Mobile**](https://github.com/LedgerHQ/ledger-live/tree/develop/apps/ledger-live-mobile) will also be built and pushed to either Apple Testflight or the Google Play Console.

**Notes:**

- On a production release,**channel** will set to **latest**, otherwise it will be equal to the name of the channel
- The **os** can be one of **mac** | **win** | **linux**
- Those builds will be auto-updatable as long as they have the same prerelease channel name
- The [Prerelease](https://github.com/LedgerHQ/ledger-live/actions/workflows/release-prerelease.yml) workflow is used as well to create different pre-release channels. Refer to Pre Release documentation for more informations

### Stabilisation

If any errors or blocking issues for a particular release is found fixes will be pushed directly on the `release` branch.
Each push will trigger the delivery of pre-release versions and desktop/mobile builds if they were **affected.**

Adding **changelogs** during this step is also very much encouraged.

### Prepare Release

When pre-releases have been validated and ready to go to **production** the next step is to trigger either [Prepare Release Mobile](https://github.com/LedgerHQ/ledger-live/actions/workflows/release-prepare-mobile.yml) or [Prepare Release Desktop](https://github.com/LedgerHQ/ledger-live/actions/workflows/release-prepare-desktop.yml) workflow using the `release` branch as `ref` input.

_We made two different workflow to make sure not to bump both applications at the same time as using changesets automates everything and we needed a way to differentiate_

#### Important for LLD release

This is the last step before the branch gets merged back into `main` and `develop`. Before doing this, make sure the `RELEASE_NOTES.md` have been updated with the latest notes provided by the PO/Delivery Managers.

**Again, here is what happens under the hood:**

- The `release` branch is checked out and becomes the active branch
- Changesets is called to exit the pre-release mode
- Affected packages and versions are bumped
- Chosen app (either Mobile or Desktop) will be bumped as well
- Chosen app is tagged

In other words in terms of shell commands:

```bash
pnpm changeset pre exit
pnpm changeset version
```

- Once this is done the changes are committed to the `release` branch
- `release` is merged into `main` and `develop`
- Changes are persisted and pushed to the git repository

### Release

At this point it is time to actually tag, build and publish libs and apps, which is done by calling the [Release](https://github.com/LedgerHQ/ledger-live/actions/workflows/release-final.yml) workflow. This is the final step in order to make a release.

_As a way to make our lives easier, this workflow will trigger automatically after [Prepare Release](https://github.com/LedgerHQ/ledger-live/actions/workflows/release-prepare.yml)_

**Here is what this workflow accomplishes:**

- The `main` branch is checked out and becomes the active branch
- Libraries (think `./libs`) are built
- **changesets** tags the merge commit and publish those libraries to the **npm** registry

In terms of commands:

```bash
pnpm changeset publish
```

- After that the tags are pushed to the git repository
- Finally production builds are triggered for [**Ledger Live Desktop**](https://github.com/LedgerHQ/ledger-live/tree/develop/apps/ledger-live-desktop) and/or [**Ledger Live Mobile**](https://github.com/LedgerHQ/ledger-live/tree/develop/apps/ledger-live-mobile) depending if their package versions have changed

#### For Ledger Employees

- Production build actions live on the protected **[Ledger Live Build](https://github.com/LedgerHQ/ledger-live-build)** repository.
- On desktop, a Quorum Signature of the binaries is required. Please refer to the [Ledger Live Build wiki](https://github.com/LedgerHQ/ledger-live-build/wiki/Quorum-Signing).
- Mobile releases require manual action respectively on the AppStore Connect and the PlayStore

# Hotfix

If we need to patch something already in production, we have prepared a hotfix flow. 
Use the [Create Hotfix](https://github.com/LedgerHQ/ledger-live/actions/workflows/release-create-hotfix.yml) action.

**Here is what happens under the hood:**

First a new branch called `hotfix` is created from the `main` head.

Then **changesets** is used to enter a pre-release stage:

```bash
pnpm changeset pre enter hotfix
```

From there, pushing to this branch will create a pre-release version of the affected apps and libs under the `hotfix` pre-release channel.
> Don't forget about changelogs !
Once we are done fixing the issue, we can use the [Prepare Hotfix](https://github.com/LedgerHQ/ledger-live/actions/workflows/release-prepare-hotfix.yml) to exit `pre` mode and version the package, then merge it back into `main` and `develop` branches

**Here is what the CI does:**

```bash
pnpm changeset pre exit
pnpm changeset version
```

The changes are now committed and merged to both `main` and `develop`. From there, we can then use the [Release](https://github.com/LedgerHQ/ledger-live/actions/workflows/release-final.yml) to create and publish new releases.

# Pre-releasing

We have made it possible to make a prerelease version of any branch using any channel name (only for [**Ledger Live Desktop**](https://github.com/LedgerHQ/ledger-live/tree/develop/apps/ledger-live-desktop) and libraries, [**Ledger Live Mobile**](https://github.com/LedgerHQ/ledger-live/tree/develop/apps/ledger-live-mobile) is not supported yet).

**Here is the process to make a prerelease version:**

First of all, we need to make sure that the branch we want to build is in pre-release mode:

```bash
pnpm changeset pre enter experimental-bitcoin
```

Once this is done and committed, it is only a matter of triggering the [Prerelease](https://github.com/LedgerHQ/ledger-live/blob/develop/.github/workflows/release-prerelease.yml) workflow manually, using the name of the branch as `ref` input.

It will:

- create a version of the libraries tagged `@experimental-bitcoin` (in this case)
- trigger a [**Ledger Live Desktop**](https://github.com/LedgerHQ/ledger-live/tree/develop/apps/ledger-live-desktop) build
- publish it to s3
- make it accessible on our CDN with the same convention as explained earlier

`http://download.live.ledger.com/experimental-bitcoin/{os}`

# Nightlies

We have automated the process of releasing nightly versions. It is based on the [Nightly](https://github.com/LedgerHQ/ledger-live/blob/develop/.github/workflows/release-final-nightly.yml) workflow ran as a **cron** every night, and the long lived `nightly` branch.

> This branch is standalone and will never get merged anywhere (not into `develop` nor `main` for instance)

This `nightly` branch will always be in pre-release mode:

```bash
pnpm changeset pre enter nightly
```

Every night, the cron will perform all the necessary steps to publish libraries and release applications.

**Here is what is done under the hood:**

- The `nightly` branch is checked out becomes the active branch
- `develop` gets merged into it
- **The rest follows the normal [Prerelease](#Pre-releasing) cycle**
- Libraries are built and published under the `@nightly` tag
- [**Ledger Live Desktop**](https://github.com/LedgerHQ/ledger-live/tree/develop/apps/ledger-live-desktop) and [**Ledger Live Mobile**](https://github.com/LedgerHQ/ledger-live/tree/develop/apps/ledger-live-desktop) are released through nightly channels if their versions have changed

### Downloads

**Ledger Live Desktop** build will be accessible on `http://download.live.ledger.com/nightly/{os}`.   
**Ledger Live Mobile** will be pushed to their respective stores.
