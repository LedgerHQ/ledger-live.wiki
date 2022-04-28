As a way of making the versioning of our libraries and apps easier in the context of a mono repository, we use [changesets](https://github.com/changesets/changesets) as a tool for managing releases.

Changesets is a tool that enables an automatic tracking of versions, is able to handle multiple packages in a mono repository architecture, can publish them, and handles pre-releases pretty well.

Here is how it works

### Changelogs

You can refer to the [CONTRIBUTING.MD](https://github.com/LedgerHQ/ledger-live/blob/monorepo-setup/CONTRIBUTING.md) for more detailed explanations on how to work with the mono repo. Here we will focus on the **changesets** part.

Whenever we make a new PR/Contribution to the repository, 99% of the time we will have to add a new **changelog**

To ship a **changelog** with a new PR, it’s quite easy, we just need to run:

```bash
pnpm changelog
```

This will display a list of all known packages to the mono repository

![1](https://user-images.githubusercontent.com/671786/165766054-2b4ff974-fd35-4aa4-9d1a-8c82afdec5c5.png)

From there we will select all affected packages by our code change.  
Once we are done choosing which packages have been **affected**, we can choose the type of **bump** we want for each selected package. 
> We should follow the [**semver**](https://semver.org) convention.

![2](https://user-images.githubusercontent.com/671786/165766087-593cd3db-ce80-4e3c-acc1-75ae1b722e1b.png)

On the last step, we will need to enter a **summary** for our change. If possible add the **context** to this message (eg: github issue number) as well as an **explicit description** of what the changes bring
> **Ledger Employees** please add the Jira ticket number to the changelog.

This will allow us to have a better understanding of what has been done and what has been merged in our code base.

> Even if we forget to add a **changelog** to our PR, a custom github action will comment on the PR explaining what is missing.
<img width="939" alt="CleanShot 2022-04-28 at 16 30 54@2x" src="https://user-images.githubusercontent.com/671786/165776150-a309f220-13bb-40e9-b08a-e3928fc820dc.png">


### What happens when we merge a PR

Now that we have worked on a new PR, added a changelog to it, passed CI and been reviewed by devs and QA (again, refer to [CONTRIBUTING.MD](https://github.com/LedgerHQ/ledger-live/blob/monorepo-setup/CONTRIBUTING.md)), it’s time to merge it.

If we’ve correctly used `pnpm changelog` in our PR, a new markdown file will be created in the `.changeset/` folder. This will keep getting accumulated until the release day.

