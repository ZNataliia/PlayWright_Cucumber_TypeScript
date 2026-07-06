# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A TypeScript UI test automation framework that drives **Playwright** browser automation through **Cucumber.js** (BDD, Gherkin `.feature` files). It exercises two pages of the public demo site `webdriveruniversity.com`: the Login Portal and the Contact Us form. There is no application source here — this repo is only the test framework.

Test runner is **Cucumber**, not the Playwright Test runner: `playwright.config.ts` exists (`testDir: './tests'`, chromium/firefox/webkit projects) but is unused boilerplate left over from `npm init playwright` — there is no `tests/` directory and nothing in `package.json` references this config. Browser lifecycle is managed manually in `src/step-definitions/hooks/hooks.ts` via raw `@playwright/test` `chromium`/`firefox`/`webkit` launchers, not `@playwright/test`'s own fixtures/test blocks.

## Commands

- Install deps: `npm install`
- Run a tagged test profile (recommended entry point): `npm run cucumber <profile>` where `<profile>` is one of `smoke`, `regression`, `login`, `contactUs` (defined in `src/index.ts`, mapped to `--tags` filters over the `.feature` files). This shells out to `npx cucumber-js` with the resolved tag expression and writes `reports/report.json` and `reports/report.html`.
- Run cucumber directly against all features (no tag filtering): `npm run cucumberWithTS`
- `npm run precucumber` wipes and recreates `reports/` and runs automatically before `npm run cucumber` (npm pre-script convention).
- There is no lint or type-check script and no unit test suite — validation is done by running the Gherkin scenarios above against a real browser.

### Path casing

The feature-file glob in `package.json` (`cucumberWithTS`) and in `src/index.ts` points at `src/Features/*.feature`, matching the actual on-disk directory `src/Features/`. Keep this capitalized if you rename or add feature directories — a lowercase `features` glob matches nothing on case-sensitive filesystems (Linux/CI) even though it works by accident on Windows/macOS.

## Architecture

- `src/index.ts` — profile runner. Reads `process.argv[2]` (e.g. `smoke`), builds a `cucumber-js` CLI command with `--tags` for that profile plus common options (parallel/retry from env, JSON+HTML reporters, always excludes `@ignore`), and executes it via `child_process.exec`.
- `src/Features/*.feature` — Gherkin scenarios/scenario outlines, tagged with `@smoke`, `@regression`, `@login`, `@contactPage`, etc. Tags are how `src/index.ts` profiles select which scenarios run.
- `src/step-definitions/*.ts` — step implementations, one file per page/feature area (`Homepage_Steps.ts`, `Login_portal_Steps.ts`, `Contact_Us_Steps.ts`, `Base_Steps.ts` for cross-cutting steps like tab-switching and waits). All steps interact with the page through `pageFixture`, never through a locally-scoped `page` variable.
- `src/step-definitions/hooks/browserContextFixture.ts` — exports the module-level `pageFixture` singleton (`{ page, context }`) that is the single shared handle to the current Playwright page/context across all step files.
- `src/step-definitions/hooks/hooks.ts` — Cucumber `Before`/`After`/`BeforeAll`/`AfterAll`. `Before` launches a fresh browser (per env-configured browser/headless/viewport) and a new context/page into `pageFixture` for every scenario; `After` captures a screenshot into `reports/screenshots/` and attaches it to the report on scenario failure, then tears the browser down.
- `src/step-definitions/world/CucumberWorld.ts` — custom Cucumber `World` (via `setWorldConstructor`) used to pass scenario-scoped state (first/last name, email, url) between steps within one scenario, e.g. for random-data scenarios in `Contact_Us_Steps.ts` using `@faker-js/faker`.
- `src/utils/playwright-timeouts.ts` / `src/utils/cucumber-timeout.ts` — centralize timeout configuration from env vars. The cucumber step timeout (`CUCUMBER_CUSTOM_TIMEOUT`) must stay higher than the Playwright navigation/command timeouts it wraps, or steps fail with a Cucumber timeout instead of a meaningful Playwright error.
- `src/logger/logger.ts` — Winston logger with colorized console output; level controlled by `LOG_LEVEL` env var.
- `env/.env` — checked into git (not secret; only run configuration: browser choice, headless flag, viewport size, parallel/retry counts, timeouts, log level). Loaded explicitly via `dotenv.config({ path: './env/.env' })` in each file that needs it (there's no central env-loading module).
- `src/if-else.ts`, `src/ts-simple-example.ts`, `src/docs/*.pdf` — standalone TypeScript learning/scratch snippets and a reference PDF, unrelated to the test framework's runtime path.
- `reports/` — Cucumber JSON/HTML output and failure screenshots; `report.html`/`report.json` are currently committed despite `.gitignore` excluding `/reports/` (pre-existing tracked files from before the ignore rule was added).
