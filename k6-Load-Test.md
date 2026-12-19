# k6 Load Test

[load/api-load.js](https://github.com/t605/TipCalculator/blob/main/load/api-load.js) is a light load test of the live API, written for [k6](https://k6.io), Grafana's free load-testing tool.

## What it does

| | |
|---|---|
| Load | 10 virtual users for 1 minute, each repeating one round with a 1-second pause: about 2,000 requests |
| Requests | Health, the switched-on currency list, rates for two currencies, one tip calculation |
| Data | Read-only: nothing is created or deleted |
| Pass criteria | Fewer than 1% of requests fail; 95% of answers within 800 ms, overall and for each kind of request; over 99% of checks pass |

If a threshold is broken, k6 says which one and ends with an error.

## Why so small

Cloudflare's free plan allows 100,000 requests a day; this test uses about 2% of it, so the API and the site stay up. The site itself (GitHub Pages) is never load-tested: those are GitHub's servers, and their rules don't allow it.

## Run it

On Windows, once: `winget install k6 --source winget`, then a new PowerShell window (see [Troubleshooting](Troubleshooting)). In the repository folder:

```powershell
k6 run load/api-load.js
```

With an HTML dashboard report saved to the reports folder:

```powershell
$env:K6_WEB_DASHBOARD="true"; $env:K6_WEB_DASHBOARD_EXPORT="QA/reports/k6-report.html"; k6 run load/api-load.js
```

In GitHub: **Actions** > **Load test (k6)** > **Run workflow**. It runs only by hand and keeps the report as the artifact `k6-report`. Full guide: [load/README.md](https://github.com/t605/TipCalculator/blob/main/load/README.md).
