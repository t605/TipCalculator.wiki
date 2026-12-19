# Tip Calculator

A mobile-first web app that works out the tip, the total and each person's share of a restaurant bill, and shows the total in a second currency. It has its own REST API, and the whole project is a portfolio of web and API testing: UI tests, API tests, a load test, unit tests and managed test cases, all running against the live app.

| | Link |
|---|---|
| Live app | https://t605.github.io/TipCalculator/ |
| API documentation (Swagger) | https://tip-calculator-api.yeruhi.workers.dev/v1/docs |
| Latest Playwright report | https://t605.github.io/TipCalculator/reports/playwright/ |
| Latest Postman (Newman) report | https://t605.github.io/TipCalculator/reports/postman/ |
| Code | https://github.com/t605/TipCalculator |

**Current versions:** site 1.1.0, API 1.0.0 (release [1.1.0](https://github.com/t605/TipCalculator/releases/tag/1.1.0)).

## Map of this wiki

- [Using the App](Using-the-App): what the app does, the rules it follows, currencies and exchange rates.
- [Own API](Own-API): endpoints, login and roles, errors, the nightly reset.
- [Testing Strategy](Testing-Strategy): what is tested, with which tool, and why.
  - [Playwright UI Tests](Playwright-UI-Tests)
  - [Postman and Newman](Postman-and-Newman)
  - [k6 Load Test](k6-Load-Test)
  - [Unit Tests](Unit-Tests)
  - [Jira and AIO Tests](Jira-and-AIO-Tests)
- [CI and Reports](CI-and-Reports): every GitHub Actions workflow, when it runs and where its report is.
- [Troubleshooting](Troubleshooting): one-time setup on a new computer and fixes for common errors.
- [Release History](Release-History)

## Tech stack

React 19 + TypeScript on Vite (installable PWA) for the site; TypeScript + Hono on Cloudflare Workers with a D1 database for the API; GitHub Actions and GitHub Pages for builds, tests and hosting. Every service used is on a free plan.