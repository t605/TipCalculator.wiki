# Unit Tests

Unit tests use [Vitest](https://vitest.dev) and run on every push, before anything is deployed. If one fails, the deploy doesn't happen.

| Part | Count | What they cover | Run |
|---|---|---|---|
| Site (`src/*.test.ts`) | 55 | Tip, total and split calculation and its limits; money format for every currency; the currency list from the API with the built-in fallback; exchange rates (API first, then Frankfurter, then the saved copy) | `npm test` |
| API (`api/test/`) | 161 | Every endpoint: answers, error codes, login and roles, currencies and bills CRUD, rates and the cache, the reset; run against an in-memory database | `cd api`, then `npm test` |

The API also runs a type check (`npm run typecheck`) and checks the OpenAPI description (`npm run lint:openapi`) in the same workflow.

The site and the API share the calculation code (`src/calc.ts` and `src/money.ts`), so the site and `POST /calculate` always give the same result.
