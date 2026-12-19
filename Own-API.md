# Own API

Tip Calculator has its own REST API, built so the project can be tested end to end with real GET, POST, PUT, PATCH and DELETE requests. Version **1.0.0**.

- **Base address:** `https://tip-calculator-api.yeruhi.workers.dev/v1`
- **Documentation:** [/v1/docs](https://tip-calculator-api.yeruhi.workers.dev/v1/docs) (Swagger UI) from [openapi.yaml](https://github.com/t605/TipCalculator/blob/main/api/openapi.yaml) (OpenAPI 3.1)
- **Stack:** TypeScript + [Hono](https://hono.dev) on Cloudflare Workers (free plan), database Cloudflare D1
- **Code:** [api/](https://github.com/t605/TipCalculator/blob/main/api) · details in [api/README.md](https://github.com/t605/TipCalculator/blob/main/api/README.md) · changes in [api/CHANGELOG.md](https://github.com/t605/TipCalculator/blob/main/api/CHANGELOG.md)

## Endpoints

| Area | Method and path | Who | What it does |
|---|---|---|---|
| Health | `GET /health`, `GET /version` | anyone | Is the API and its database alive; which version and commit is live |
| Docs | `GET /docs`, `GET /openapi.yaml` | anyone | Documentation page and its OpenAPI file |
| Login | `POST /auth/token` | anyone | Username and password in, a Bearer token for 1 hour out |
| Calculation | `POST /calculate` | anyone | Tip, total and per-person share, optionally converted; the same code as the site, nothing saved |
| Currencies | `GET /currencies`, `GET /currencies/{code}` | anyone | The list (`?enabled=true` for switched-on only) and one currency |
| | `POST`, `PUT`, `PATCH`, `DELETE /currencies/{code}` | admin | Add (checked against Frankfurter), replace, change, delete; at most 15; USD and currencies in use can't be deleted |
| Bills | `GET /bills`, `GET /bills/{id}` | logged in | Your own saved bills, newest first, with paging |
| | `POST`, `PUT`, `PATCH`, `DELETE /bills/{id}` | logged in | Save, replace, change, delete; the server always recalculates the amounts |
| Rates | `GET /rates?base=USD&quotes=ILS,EUR` | anyone | Today's rates between switched-on currencies, cached for 1 hour (`X-Cache: HIT` or `MISS`) |
| Reset | `POST /admin/reset` | admin | Puts the test data back to the start |

## Login and roles

| User | Role | May |
|---|---|---|
| `admin` | admin | Everything, including currencies and the reset |
| `demo` | user | Read, calculate, keep its own bills |

Send the token as `Authorization: Bearer <token>`. The passwords are not published; access for a review can be given on request.

| Problem | Answer |
|---|---|
| No token | 401 `TOKEN_MISSING` |
| A token this API didn't issue | 401 `TOKEN_INVALID` |
| A token older than 1 hour | 401 `TOKEN_EXPIRED` |
| Wrong role | 403 `FORBIDDEN_ROLE` |
| Someone else's bill | 404 `BILL_NOT_FOUND` (not 403, so the bill's existence isn't revealed) |

## Errors

Every error is `application/problem+json` (RFC 9457) with a stable `code`, for example `CURRENCY_NOT_FOUND`, `CURRENCY_EXISTS`, `CURRENCY_UNKNOWN`, `FIELD_NOT_ALLOWED`, `UPSTREAM_UNAVAILABLE`. Tests check `status` and `code`; the wording of `detail` may change. The full list is in [api/README.md](https://github.com/t605/TipCalculator/blob/main/api/README.md#error-codes).

## Example

```bash
curl -X POST https://tip-calculator-api.yeruhi.workers.dev/v1/calculate \
  -H "Content-Type: application/json" \
  -d '{"bill": 321, "tipPercent": 10, "people": 2, "currency": "USD"}'
```

```json
{
  "bill": 321, "tipPercent": 10, "people": 2, "currency": "USD",
  "tipAmount": 32.1, "total": 353.1, "tipPerPerson": 16.05, "totalPerPerson": 176.55,
  "formatted": { "tipAmount": "32.10", "total": "353.10", "tipPerPerson": "16.05", "totalPerPerson": "176.55" }
}
```

## Nightly reset

Every night at 03:00 UTC a Cloudflare Cron Trigger deletes every saved bill and restores the eight starting currencies, in one transaction, so whatever a test run added or changed doesn't stay. The admin can do the same any time with `POST /admin/reset`; the Postman collection ends every run with it.

## Deploy

Every push to `main` that changes `api/` runs the unit tests and type check, applies new database migrations, deploys with `wrangler`, and then checks that the live `/health` answers `ok` and `/version` shows the commit just deployed. See [CI and Reports](CI-and-Reports).
