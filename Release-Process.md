# Changesets and Release Process

# Changesets

As a way of automating and making the release process a bit easier, we use [changesets](https://github.com/changesets/changesets). 

Changesets is a tool that enables an automatic tracking of versions, is able to handle multiple packages in a mono repository architecture, can publish them, and handles pre-releases pretty well.

Here is how it works

### Changelogs

You can refer to the [CONTRIBUTING.MD](https://github.com/LedgerHQ/ledger-live/blob/monorepo-setup/CONTRIBUTING.md) for more detailed explanations on how to work with the mono repo. Here we will focus on the **changesets** part.

Whenever we make a new PR/Contribution to the repository, 99% of the time we will have to add a new **changelog**

To ship a **changelog** with a new PR, it’s quite easy, we just need to run:

```bash
pnpm changelog
```

This will display a list of all known packages to the monorepo

![1](https://user-images.githubusercontent.com/671786/165766054-2b4ff974-fd35-4aa4-9d1a-8c82afdec5c5.png)

From there we will select all affected packages by our code change. O
nce we are done choosing which packages have been **affected**, we can choose the type of **bump** we want for each selected package. 
> We should follow the **SemVer** conventions.

![2](https://user-images.githubusercontent.com/671786/165766087-593cd3db-ce80-4e3c-acc1-75ae1b722e1b.png)

And at the end, we need to enter the **summary** for our change. If possible add the **context** to this message (Jira ticket number, github issue number etc...) as well as an **explicit description** of what the changes bring

This will allow us to have a better understanding of what has been done and what has been merged in our code base.

> ⚠️ Even if we forgot to add a **changelog** to our PR, a custom github action will comment on the PR explaining what is missing.

### What happens when we merge a PR

Now that we have worked on a new PR, added a changelog to it, passed CI and been reviewed by devs and QA (again, refer to [CONTRIBUTING.MD](https://github.com/LedgerHQ/ledger-live/blob/monorepo-setup/CONTRIBUTING.md)), it’s time to merge it.

If we’ve correctly used `pnpm changelog` in our PR, a new markdown file will be created in the `.changeset/` folder. This will keep getting accumulated until the release day.

# Releasing

We have automated most of these process using Github Actions !!!

### Create Release

Once we are ready to make a release, we will use the [Create Release](https://github.com/LedgerHQ/ledger-live/actions/workflows/create-release.yml) workflow.


Here is what happens under the hood:

We will create a new branch called `release` from `develop`. 

From this state we will use **changeset** to enter a pre-release stage

```bash
pnpm changeset pre enter next
```

*The **prerelease** part of that script is the name of the prerelease **channel.** It can be anything. For a regular release flow, it should be called something like **alpha**, **beta**, **pre,** or **next**...*

Pushing to this branch will create a prerelease version of all the **affected** packages and publish them to **npm** under the tag `@chosen-prerelease-channel-name` (eg: in this case `@next`) using the [Prerelease](https://github.com/LedgerHQ/ledger-live/actions/workflows/prerelease.yml) workflow.

It will also trigger a build and prerelease of [**Ledger Live Desktop**](https://github.com/LedgerHQ/ledger-live/tree/monorepo-setup/apps/ledger-live-desktop) (again, using the same channel name) and publish the version for all 3 platforms (macos, windows, linux) and will be available for download on our CDN following this format:
t
`http://download.live.ledger.com/{channel}/{os}`

> On a production release, **channel** will be **latest**, otherwise it will take the name of the channel.
The **os** can be one of **mac** | **win** | **linux**
> 

***Those build will be auto-updatable as long as they have the same prerelease channel name.***

> The [Prerelease](https://github.com/LedgerHQ/ledger-live/actions/workflows/prerelease.yml) workflow is used as well to create different pre-release channels. Refer to Pre Release documentation for more informations.
> 

### Stabilisation

If we find any errors or blocking issues for this particular release, we will fix directly on this `release` branch, which will result in new pre-release versions and desktop builds if they were **affected.** 

Adding **changelogs** during this step is also very much encouraged

### Prepare Release

The pre-releases have been validated and ready to go to **production**, so here are the next step.

We will now use the [Prepare Release](https://github.com/LedgerHQ/ledger-live/actions/workflows/prepare-release.yml) workflow using the `release` branch as `ref` input.

Again, here is what happens under the hood:

We checkout the `release` branch, and we exit the pre-release mode, then bump the packages versions.

```bash
pnpm changeset pre exit
pnpm changeset version
```

When this is done, we commit back to the `release` branch, then we merge `release` back into `main` and `develop` and push it.

### Release

So we have now bumped the packages and merged them back to `develop` and `main`, it’s time to tag, build and publish libs and apps. 

We will use the [Release](https://github.com/LedgerHQ/ledger-live/actions/workflows/release.yml) workflow. This is the final step to make a release. 

*As a way to make it easier, this workflow will trigger automatically after [Prepare Release](https://github.com/LedgerHQ/ledger-live/actions/workflows/prepare-release.yml)* 

Here is what this workflow accomplishes:

We checkout the `main` branch.

From there we will builds all libraries, then we use **changesets** to tag the commit, and publish those libraries to the **npm** registry.

```bash
pnpm changeset publish
```

After that, we push the tags back on the `main` branch.

Then, we do a check on the versions in [**Ledger Live Desktop**](https://github.com/LedgerHQ/ledger-live/tree/monorepo-setup/apps/ledger-live-desktop) and [**Ledger Live Mobile**](https://github.com/LedgerHQ/ledger-live/tree/monorepo-setup/apps/ledger-live-mobile) and if the versions are different, we trigger a production build directly on the **[Ledger Live Build](https://github.com/LedgerHQ/ledger-live-build)** repository.

**For Ledger Developers**

On desktop, a Quorum Signature of the binaries is required. Please refer to the [Ledger Live Build](https://github.com/LedgerHQ/ledger-live-build) for this process.

Mobile releases require manual action respectively on the AppStore Connect and the PlayStore.

# Pre-releasing

We have made it possible to make a prerelease version of any branch using any channel name ([**Ledger Live Desktop**](https://github.com/LedgerHQ/ledger-live/tree/monorepo-setup/apps/ledger-live-desktop) and libraries only, no [**Ledger Live Mobile**](https://github.com/LedgerHQ/ledger-live/tree/monorepo-setup/apps/ledger-live-mobile) still). 

This is the process to make a prerelease version:

First of all, we need to make sure the branch want to build is in a pre-release mode:

```bash
pnpm changeset pre enter experimental-bitcoin
```

Once this is done and committed, it’s only a matter of triggering the [Prerelease](https://github.com/LedgerHQ/ledger-live/blob/monorepo-setup/.github/workflows/prerelease.yml) workflow manually, using the name of the branch as `ref` input. 

It will create a version of the libraries tagged (`@experimental-bitcoin` in this case) and trigger a [**Ledger Live Desktop**](https://github.com/LedgerHQ/ledger-live/tree/monorepo-setup/apps/ledger-live-desktop) build and publish it to s3, and making it accessible on our CDN with the same format as before

`http://download.live.ledger.com/experimental-bitcoin/{os}`

# Nightlies

We’ve automated the process on releasing nightly version everyday. It is based on the [Nightly](https://github.com/LedgerHQ/ledger-live/blob/monorepo-setup/.github/workflows/nightly.yml), workflow ran as a **cron** every night, and the long lived `nightly` branch. 

> The `nightly` branch will have its own life, and will never get merged back into `develop` nor `main`
> 

This `nightly` branch will always be in a pre-release mode:

```bash
pnpm changeset pre enter nightly
```

Every night, the cron will run will do all necessary step to do a release.

This is what happens under the hood:

We checkout `nightly` branch and merge all the changed from `develop` to it. Then it follows the normal [Prerelease](#Pre-releasing) cycle, publishing libraries under the `nightly` tag, and building [**Ledger Live Desktop**](https://github.com/LedgerHQ/ledger-live/tree/monorepo-setup/apps/ledger-live-desktop) and [**Ledger Live Mobile**](https://github.com/LedgerHQ/ledger-live/tree/monorepo-setup/apps/ledger-live-desktop) if their versions have changed.

**Ledger Live Desktop** build will be accessible on

`http://download.live.ledger.com/nightly/{os}`

**Ledger Live Mobile** will be pushed to their respective stores.