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

