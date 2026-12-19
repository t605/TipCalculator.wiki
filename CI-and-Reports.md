# CI and Reports

Everything runs in GitHub Actions on the free plan. The badges at the top of the [README](https://github.com/t605/TipCalculator/blob/main/README.md) show the latest result of each workflow.

## Workflows

| Workflow | File | When it runs | What it does |
|---|---|---|---|
| Deploy to GitHub Pages | [deploy.yml](https://github.com/t605/TipCalculator/blob/main/.github/workflows/deploy.yml) | Every push to `main` that changes the site; when a test workflow publishes a report; by hand | Site unit tests, build, adds the latest Postman and Playwright reports, publishes to GitHub Pages |
| API checks and deploy | [api.yml](https://github.com/t605/TipCalculator/blob/main/.github/workflows/api.yml) | Every push to `main` that changes `api/`; by hand | API unit tests, type check, database migrations, deploy to Cloudflare, then checks the live health and version |
| API tests | [api-tests.yml](https://github.com/t605/TipCalculator/blob/main/.github/workflows/api-tests.yml) | Nightly 04:00 UTC; after every API deploy; when `postman/` changes; by hand | Runs the Postman collection with Newman against the live API |
| UI tests (Playwright) | [ui-tests.yml](https://github.com/t605/TipCalculator/blob/main/.github/workflows/ui-tests.yml) | Nightly 04:30 UTC; after every site deploy from a push; when `e2e/` changes, also on pull requests; by hand | Runs the Playwright tests against the live site in desktop Chrome and on a phone |
| Load test (k6) | [load-test.yml](https://github.com/t605/TipCalculator/blob/main/.github/workflows/load-test.yml) | By hand only | Runs the k6 load test against the live API |

## A night in the life of the project (UTC)

| Time | What happens |
|---|---|
| 03:00 | Cloudflare resets the API's test data |
| 04:00 | API tests run the whole Postman collection; the report is published |
| 04:30 | UI tests run every Playwright test; the report is published |

## Reports

| Report | Where |
|---|---|
| Playwright (latest) | https://t605.github.io/TipCalculator/reports/playwright/ |
| Postman / Newman (latest) | https://t605.github.io/TipCalculator/reports/postman/ |
| Any run | The run's page in Actions > **Artifacts**: `playwright-report`, `postman-report`, `k6-report` (kept 30 days) |

## Run a workflow by hand

1. Open the repository on GitHub and click the **Actions** tab.
2. In the list on the left, click the workflow, for example **UI tests (Playwright)**.
3. On the right, click **Run workflow**, keep the branch `main`, and click the green **Run workflow** button.
4. Click the new run to watch each step. When it ends, the report is under **Artifacts**, and for UI and API tests it appears on the report page a few minutes later.

## Secrets

The API tests need the repository secrets `ADMIN_PASSWORD` and `DEMO_PASSWORD`; the API deploy needs `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` (Settings > Secrets and variables > Actions). Their values are never printed in a log or a report.
