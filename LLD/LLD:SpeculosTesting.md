# Table of Contents

- [Introduction](#introduction)
- [Testing strategy](#testing-strategy)
- [Configuration and execution - Workflow](#configuration-and-execution)
- [Reporting](#reporting)
  - [Allure](#allure)
  - [Xray](#xray)
  - [Slack](#slack)
- [Common issues](#common-issues)
- [Contribution](#contribution)
- [Limitations](#limitations)

# Introduction

This project is maintained by the QAA squad. Feel free to reach out if you have questions, thanks in advance for your contribution!

# Testing strategy

To enhance our testing framework and better align with user experience, we decided to create a new test suite leveraging Speculos.

[Speculos](https://github.com/LedgerHQ/speculos) is an emulator for Nano apps, allowing interaction with the blockchain, including verifying addresses, sending, swapping, and more.

Currently, we maintain over 70 UI end-to-end test scenarios executed using Speculos in conjunction with Playwright.

## How It Works:

Speculos is a launcher. In the context of e2e tests on Ledger Live, our goal is to instantiate it with the correct libraries that will be used later on during the test scenario.
In the context of swaps, up to 2 libraries will be needed to perform the operations (app to swap from and app to swap to).
If a swap is to be performed from ETH to USDT, only one library will be needed (ETH one as USDT is an erc20). To make it work seamlessly, we add the app candidates (based on the device and last apps versions) to a map to make sure every lib is present no more than once.
The swap dependencies are loaded at the beginning of a scenario, within the exchange app.

Spawning Speculos: For each cryptocurrency (coin), a dedicated Speculos instance is spawned. This instance emulates the specific Nano app needed for the tests.

Running Tests: The test scenarios are then executed, interacting with the Speculos instance to simulate real blockchain operations.

Terminating Speculos: Once the tests are completed, the Speculos instance is terminated to free up resources.

This strategy allows us to remove mocks and conduct tests that closely mirror real user interactions, providing more reliable test results.

# Configuration and execution

## Sharding in CI

To optimize the test execution time, especially during CI runs, we employ a sharding strategy. This involves splitting the test suite into smaller shards, which are run in parallel across multiple instances. This approach reduces the overall execution time and ensures faster feedback. Today we are using 3 shards.
[[/images/speculos-workflow-summary.png]]

## Nightly Run

A nightly run of the full test suite is scheduled to ensure ongoing stability. The result of this run is visible in the `#live-repo-health` slack channel.

You can also execute Speculos tests in the CI using the [@Desktop - UI e2e - Test App](https://github.com/LedgerHQ/ledger-live/blob/develop/.github/workflows/test-ui-e2e-only-desktop.yml) workflow.
[[/images/speculos-e2e-workflow.png]]

## Workflow Inputs

The workflow use specific inputs that can be configured before execution:
[[/images/speculos-workflow-inputs.png]]

Input 1: Send notification on slack channel
[[/images/slack-input.png]]

Input 2: Send results to Xray:
[[/images/xray-inputs.png]]

Imput 3: Enable Broadcast input:
[[/images/broadcast-input.png]]

## Investigating Failures

In case of test failures, the following steps should be taken to investigate:

Check Screenshots on allure report: Screenshots are automatically captured at the point of failure and can provide immediate insight into the issue.

Review Logs: Logs generated during test execution can help identify the root cause of the failure.

Rerun the Test: If needed, rerun the specific failed test in isolation to reproduce and analyze the issue.

# Reporting

## Allure

All test results are collected and reported through Allure. The Allure dashboard provides detailed reports on each test case, including steps executed, screenshots, and logs. This enables easy tracking of test performance and quick identification of issues.

## Slack

Test results are also integrated with Slack for real-time notifications. The results are posted in the `#live-repo-health` channel, including:
A direct link to the Allure report for detailed insights.
A link to the CI run where the tests were executed.

This ensures that the members of the channel are immediately informed of any issues that arise during test execution.

# Xray

To send test results to Xray, ensure that the "Send tests results to Xray" option is checked in the workflow input fields. Additionally, you must provide a valid Jira Test Execution ticket ID in the "Test Execution ticket ID" field.
[[/images/xray-inputs.png]]

# Common issues

## Allure

**After a workflow run:**
To access the Allure report after a workflow run, you need to be connected to the green VPN. If you encounter issues accessing the report, try the following steps:

- Ensure VPN Connection: Make sure you are connected to the green VPN. If you need assistance with VPN setup, refer to the VPN setup guide on Confluence.
- Try Incognito Mode: If the report is not accessible in normal browser mode, try opening it in incognito mode. This can help bypass any cached issues that might be preventing access.

**Generating Allure Report Locally**
To generate and access the Allure report locally (requires [allure-commandline](https://allurereport.org/docs/install/)), follow these steps:

- Run the test suite.
- Navigate to Ledger-live-desktop: Open your terminal and navigate to the directory:

  `cd apps/ledger-live-desktop`

- Generate the Report: Use the Allure command-line tool to generate the report from the test results:

  `allure serve`

## Local issues

**Verifying Exports**
The majority of local issues stem from incorrect or missing environment variables. Ensure that your `env` includes the following variables and that they are correctly configured:

- MOCK
- COINAPPS
- SEED
- SPECULOS_IMAGE_TAG

**Debugging Local Test Failures**
To debug tests that fail locally, you can enable debugging tools by setting the following environment variables before running your tests:

- PWDEBUG=1: Enables the Playwright debugger.
- DEV_TOOLS=1: Opens the Ledger Live developer tools.

Example command:
` PWDEBUG=1 DEV_TOOLS=1 pnpm desktop test:playwright:speculos swap`

**Activating/Deactivating Broadcast Locally**
To activate or deactivate the broadcast feature locally, set the DISABLE_TRANSACTION_BROADCAST environment variable before running your tests:
`DISABLE_TRANSACTION_BROADCAST=1 pnpm desktop test:playwright:speculos swap`

**Re-exporting COINAPPS**
Some issues may be due to updates in the Nano app. To re-export COINAPPS, navigate to the coin-apps repository and pull the latest changes from the develop branch:

```
cd path/to/coin-apps
git pull origin develop
```

**Changing SEED**
To change the SEED, export the new SEED value in your environment:
`export SEED="new seed value"`

**Cleaning Up Docker Images**
If tests fail or are interrupted (e.g., using cmd + C), Docker images may not be properly cleaned up. Manually remove any lingering Docker images to ensure that Speculos can launch on the correct port.

**Loading app.json with Preconfigured Feature Flags**
To run a test with specific feature flags without modifying Firebase, manually add the feature flags to the _app.json_ file used by the test (located in the _userdata_ folder).

**Deeplink issues**
On macOS, enabling dev mode can override the default deeplink for Ledger Live production. To reset the deeplink, use the [SwiftDefaultApps](https://github.com/Lord-Kamina/SwiftDefaultApps) tool. This tool allows you to change the target for the Ledger Live deeplink.

## CLI

For any issues related to the CLI, please refer to [this documentation](https://github.com/LedgerHQ/ledger-live/blob/develop/apps/cli/README.md). It provides detailed guidance and troubleshooting steps to help you resolve common problems.

# Contribution

We welcome contributions to this project. Whether it's adding new test scenarios, or improving existing ones, your contributions are highly appreciated. Please follow the standard contribution guidelines and ensure all changes are tested thoroughly before submitting a pull request.

# Limitations

While this testing strategy offers significant benefits, there are some limitations to be aware of:

## Speculos Emulation Scope:

The primary limitation is that Speculos can only emulate the applications (apps) running on Nano devices, not the underlying operating system (OS) of the devices themselves. As a result, certain functionalities of Ledger Live cannot be fully covered by Speculos-based tests. For example:

- App Installation: It is not possible to simulate the downloading and installation of apps onto the Nano device.
- My Ledger Section: Operations that involve interacting with the "My Ledger" section, such as managing apps on the device, cannot be tested using Speculos.

We continue to explore ways to mitigate these limitations and enhance the overall coverage and reliability of our test suite.
