<!-- Project-specific Copilot instructions for OtwaniPlaywright -->
# Overview

This repo is a small Playwright test suite. Tests live under `tests/` and are executed with Playwright Test. The configuration is in [playwright.config.js](playwright.config.js#L1-L200) and reports are generated in `playwright-report/`.

**Big picture:**
- Test runner: Playwright Test (devDependency: `@playwright/test`). See [package.json](package.json#L1-L40).
- Tests: located in `tests/` and run by `npx playwright test` (no npm scripts defined currently).
- Reports: HTML test report in `playwright-report/index.html` and `test-results/` for raw results.

**Why this structure:** Playwright's opinionated layout is used: a single `testDir` (`./tests`) and `playwright.config.js` organizes browser projects and shared `use` options.

## Key files to inspect
- [playwright.config.js](playwright.config.js#L1-L200): testDir, reporter, projects, and trace settings (trace: `on-first-retry`).
- [package.json](package.json#L1-L40): devDependencies; no `scripts` configured—tests are run via `npx playwright test`.
- [tests/example.spec.js](tests/example.spec.js#L1-L40): canonical ESM-style example using `test`, `expect`, and `page.getByRole()`.
- [tests/Otwanitest](tests/Otwanitest#L1-L40): a mixed/CommonJS example that demonstrates local, small tests (note: contains an intentionally failing assertion).

## Developer workflows (concrete commands)
- Run full suite: `npx playwright test`
- Run a single file: `npx playwright test tests/example.spec.js`
- Run by test title (grep): `npx playwright test -g "has title"`
- Show HTML report: either open `playwright-report/index.html` in the browser or run `npx playwright show-report`.
- Re-run failing tests with traces: Playwright config uses `trace: 'on-first-retry'`; use the Playwright trace viewer from the report.

## Project-specific conventions & notes
- Tests live only in `tests/` (Playwright `testDir`). Keep new test files there.
- The config defines `projects` for `chromium`, `firefox`, and `webkit`. Agent changes that affect browser capabilities should be coordinated with the config.
- There is a mix of module styles in `tests/`: `example.spec.js` uses ESM `import`, while `Otwanitest` uses `require`. When authoring new tests, prefer the pattern used by surrounding files and verify the runner accepts the style.
- `package.json` currently has no `scripts`. CI or local wrappers might invoke `npx playwright` directly—do not assume npm script names unless added.
- A commented-out `webServer` section in `playwright.config.js` hints at a common pattern for apps that require a dev server. If integrating app tests, prefer adding a `webServer` config rather than manual `page.goto` server-setup.

## Integration points and external dependencies
- Primary external dependency is Playwright (`@playwright/test`).
- Tests interact directly with public web pages (see `page.goto('https://playwright.dev/')` in [tests/example.spec.js](tests/example.spec.js#L1-L20)).
- No other services, databases, or mocks are present in the repo—agents should assume isolated browser-based functional tests.

## Guidance for AI coding agents (concise)
- Preserve `playwright.config.js` intent: keep `testDir`, `projects`, and `trace` behavior unless explicitly instructed to change test behavior.
- When editing or adding tests, mirror the module/import style of nearby tests; run `npx playwright test` locally after changes.
- Reference examples when implementing helpers: use `page.getByRole()` and Playwright `expect` matchers as shown in [tests/example.spec.js](tests/example.spec.js#L1-L40).
- Avoid adding new top-level scripts to `package.json` without confirming developer intent; document any added scripts in this file.

## Where to ask for clarification
- If unsure about module/loader choices, check how the project runs locally with `npx playwright test` or ask the repo owner for preferred `type` in `package.json`.
- If a test requires a backend server, prefer enabling and configuring the `webServer` section in [playwright.config.js](playwright.config.js#L1-L200) rather than inventing custom sequences.

If you want, I can add short npm scripts (e.g., `test`, `show-report`) or normalize module style across tests—tell me which you prefer.
