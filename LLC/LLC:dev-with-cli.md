### Developing with `ledger-live` CLI

Ledger Live Common exposes a command line tool (CLI) that can be used to test Ledger Live features in a terminal.
To install it, you will need to have an instance of Node 14 (LTS).

You can then install it on ledger-live repo with

> pnpm i

You can now build the CLI: 

> pnpm build:cli

Once buit, you can run it with:

> pnpm run:cli

A range of different commands are available and liste in listed in the [documentation](https://github.com/LedgerHQ/ledger-live/blob/develop/apps/cli/README.md#documentation)