# Postman and Newman

The Postman collection **Tip Calculator** is exported to [postman/](https://github.com/t605/TipCalculator/blob/main/postman) and run by [Newman](https://github.com/postmanlabs/newman), Postman's command-line runner, with the [htmlextra](https://github.com/DannyDainton/newman-reporter-htmlextra) report.

Latest report: https://t605.github.io/TipCalculator/reports/postman/

## Folders

Each folder has a short description in Postman saying what it checks.

| Folder | What it checks |
|---|---|
| 1. Today's rates for the app's currencies | Frankfurter returns rates for the app's other seven currencies; an unknown currency is refused |
| 2. One currency and all currencies | One rate (EUR to ILS) and every rate when no currency is given |
| 3. Cross rates match the app's math | Converted amounts match the app's own calculation |
| 4. Bad requests are refused | Unknown base or quote currency, a wrong address |
| 5.0 Log in and save tokens | Admin and demo log in and their tokens are saved for the next requests; a wrong password is refused |
| 5.1 API is alive | Health and version |
| 5.2 Currencies: create, read, update, delete | Full CRUD as admin |
| 5.3 Currencies: refused requests | Unknown code, duplicate, lowercase code, no token, fake token, demo role, deleting USD, a code not in the list, a wrong method |
| 5.4 Tip calculation | Results, HUF without decimals, conversion; tip 101%, 6 people, people as text, missing bill |
| 5.5 Saved bills: create, read, update, delete | Full CRUD as demo; the server recalculates amounts |
| 5.6 Saved bills: refused requests | No token, a total sent by the client, a broken id, a bill that doesn't exist, someone else's bill (404) |
| 5.7 Rates | USD to ILS and EUR; missing base, lowercase code, a currency not in the list |
| 5.8 Clean up | Resets the test data so every run starts and ends the same; the demo user can't reset |

Folders 1-4 test the public [Frankfurter](https://frankfurter.dev) API the site falls back to; folder 5 tests the [Own API](Own-API).

## Variables and secrets

| Variable | What it is |
|---|---|
| `apiUrl` | The API base address, `https://tip-calculator-api.yeruhi.workers.dev/v1` |
| `baseUrl` | Frankfurter's address |
| `adminPassword`, `demoPassword` | Never stored in the collection or the exported environment. In Postman they live only in the **Current value** (type secret); in GitHub Actions they come from repository secrets |

The HTML report leaves out request and response bodies and headers, so no password or token appears in it.

## Run it

In Postman: pick the environment **Tip Calculator - Live**, fill in the two passwords as Current value, then **Run** the collection or one folder.

From PowerShell, in the repository folder (Newman and htmlextra installed, see [Troubleshooting](Troubleshooting)):

```powershell
newman run postman/tip-calculator.postman_collection.json `
  -e postman/live.postman_environment.json `
  --env-var "adminPassword=<admin password>" --env-var "demoPassword=<demo password>" `
  -r "cli,htmlextra" --reporter-htmlextra-export QA\reports\newman-report.html
```

Put the reporter list in quotes; PowerShell splits `cli,htmlextra` otherwise.

## In GitHub Actions

The workflow **API tests** runs the whole collection every night at 04:00 UTC (an hour after the API's nightly reset), after every API deploy, when the collection changes, and by hand. See [CI and Reports](CI-and-Reports).
