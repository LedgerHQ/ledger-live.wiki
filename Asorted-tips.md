> If you feel any of these tips have a better place in one of the existing pages, please feel free to move the tip there. I'm creating this on the fly because sometimes you land on a piece of information that's too valuable to forget and maybe not clear enough where to place.

## Automatic refresh of packages while working on LLM and LLD

If you are modifying a another package while working on LLM or LLD you can get on the fly updates it you run `pnpm --filter="@ledgerhq/hw-transport"` run watch where `@ledgerhq/hw-transport` is the package you are modifying. In some cases such as modifying live-common you may be advised to run this command before starting the application or it will go nuts and break everything.