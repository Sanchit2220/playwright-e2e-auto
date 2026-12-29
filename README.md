# Playwright E2E Automation

## GitHub Actions + SonarCloud

[![Build and Tests](https://github.com/Sanchit2220/playwright-e2e-auto/actions/workflows/node.js.yml/badge.svg?branch=master)](https://github.com/Sanchit2220/playwright-e2e-auto/actions/workflows/node.js.yml)

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=Sanchit2220_playwright-e2e-auto&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=Sanchit2220_playwright-e2e-auto)

## Getting Started

To execute this project, follow the steps below:

1. Install [Node.js](https://nodejs.org/) (version >= 22.x).
2. Run `npm install` to install all project dependencies.
3. Run `npx playwright install` to install the browsers used by Playwright.
4. Run `npm run ci` to execute the entire test suite.
5. Run `npm run show-report` to visualize the test reports.

All execution artifacts can be found in `./artifacts`. To remove these files, run:

```bash
npm run clean
```

## Project Structure

- **Scenarios:** Test scenario mapping.
- **Support:** Project structure files.
  - **Elements:** Mapping the elements of each screen.
  - **Fixtures:** Data configuration files.
  - **Pages:** Logic used to perform actions in tests.
