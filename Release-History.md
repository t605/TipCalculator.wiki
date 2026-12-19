# Release History

Full details: [CHANGELOG.md](https://github.com/t605/TipCalculator/blob/main/CHANGELOG.md) (site) and [api/CHANGELOG.md](https://github.com/t605/TipCalculator/blob/main/api/CHANGELOG.md) (API). Releases on GitHub: [Releases](https://github.com/t605/TipCalculator/releases).

## Releases

| Release | Date | What it brought |
|---|---|---|
| [1.1.0](https://github.com/t605/TipCalculator/releases/tag/1.1.0) (site 1.1.0, API 1.0.0) | 2026-12-19 | The app's own REST API with full CRUD, login and roles, rates and a nightly reset; the site reads currencies and rates from it; automated testing at every level: Playwright, Postman/Newman, k6, unit tests, all in GitHub Actions with public reports |
| [1.0.0](https://github.com/t605/TipCalculator/releases/tag/1.0.0) | 2026-12-14 | First public release: Dark SaaS Glass design, currency conversion with Frankfurter rates, input validation, stable `data-testid` selectors, eight currencies in their usual formats |

## How the API was built (all on 2026-12-19)

| API version | Stage of the plan |
|---|---|
| 0.1.0 | The skeleton: health and version |
| 0.2.0 | Automatic deploy to Cloudflare |
| 0.3.0 | The tip calculation |
| 0.4.0 | The database and reading currencies |
| 0.5.0 | Login and roles |
| 0.6.0 | Changing currencies (full CRUD) |
| 0.7.0 | Saved bills (full CRUD) |
| 0.8.0 | Documentation (Swagger UI, OpenAPI 3.1) |
| 0.9.0 | Exchange rates with a 1-hour cache |
| 0.10.0 | Nightly reset of the test data |
| 1.0.0 | First stable version, tested by unit tests, Newman and k6 |
