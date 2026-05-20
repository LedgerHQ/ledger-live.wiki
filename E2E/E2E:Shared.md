# Ledger Live E2E shared content

This page is the shared entry point for Ledger Live E2E testing. It covers ownership, overall strategy, and where to find the canonical documentation for setup, Speculos, reporting, CI, best practices, and troubleshooting.

## Ownership

This project is maintained by the [QAA squad](https://ledger.enterprise.slack.com/archives/C081T58FFHA). Please contact the squad for questions about E2E strategy, shared tooling, Speculos seed access, reporting, or CI behavior.

Contributions are welcome, whether they add new scenarios or improve existing ones. Before submitting a change, make sure the related tests have been exercised and that shared guidance stays platform-neutral.

## Shared Pages

- [Prerequisites & environment](https://github.com/LedgerHQ/ledger-live/wiki/E2E:Prerequisites): monorepo, mise toolchain, CoinApps, Docker, Speculos image, 1Password seed setup, and environment variables.
- [Speculos](https://github.com/LedgerHQ/ledger-live/wiki/E2E:Speculos): emulation strategy, lifecycle, broadcast policy, and limitations.
- [CI, reporting & Xray](https://github.com/LedgerHQ/ledger-live/wiki/E2E:CI-reporting-Xray): Allure, Slack, Xray, CI runs, sharding, and platform workflow links.
- [Best practices](https://github.com/LedgerHQ/ledger-live/wiki/E2E:Best-practices): test IDs, page objects, independent tests, waits, and the generic workflow for adding tests.
- [Troubleshooting](https://github.com/LedgerHQ/ledger-live/wiki/E2E:Troubleshooting): environment, Docker, CoinApps, Allure, CLI, and platform-specific debugging pointers.

## Platform Pages

- [Desktop E2E](https://github.com/LedgerHQ/ledger-live/wiki/E2E:Desktop): Playwright, Electron, Desktop builds, Desktop local execution, Desktop CI, and Desktop test examples.
- [Mobile E2E](https://github.com/LedgerHQ/ledger-live/wiki/E2E:Mobile): Detox, Jest, iOS/Android setup, Mobile builds, Mobile local execution, Mobile CI, and Mobile test examples.

## Testing Strategy

Ledger Live E2E tests aim to mimic real user interactions as closely as possible. For flows involving Ledger devices, the framework uses [Speculos](https://github.com/LedgerHQ/speculos), an emulator for Nano apps that allows interaction with blockchain flows such as verifying addresses, sending, swapping, and more.

This strategy helps remove mocks where possible and produces more reliable results than tests that only exercise application state. Desktop currently maintains 250+ UI E2E scenarios executed with Speculos and Playwright. Mobile uses Detox and Jest for React Native flows, with Speculos available for hardware wallet interactions.

## What Belongs Where

Shared pages own concepts that apply to both Desktop and Mobile:

- E2E ownership and contribution model.
- Monorepo and environment prerequisites.
- CoinApps, Speculos image, 1Password seed setup, and common environment variables.
- Speculos lifecycle, broadcast policy, and emulation limitations.
- Allure, Slack, and Xray concepts.
- Generic test-writing conventions and troubleshooting.

Platform pages own details that differ by application:

- Desktop: Playwright, Electron, Desktop build commands, Desktop test paths, Desktop CI workflow inputs, and Desktop page object examples.
- Mobile: Detox, Jest, iOS/Android simulator setup, Mobile build commands, Mobile test paths, Mobile CI workflow inputs, and Mobile page object examples.

## Contribution Guidance

When adding or changing E2E documentation:

- Put shared concepts in the shared pages and link to them from platform pages.
- Keep Desktop and Mobile pages focused on platform-specific deltas.
- Avoid copying the same setup or reporting instructions into multiple pages.
- Update links when moving sections so readers can navigate from old references to the new canonical page.
- Validate image references and wiki links before publishing.
