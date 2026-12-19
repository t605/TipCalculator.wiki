# Testing Strategy

The goal is to check the app the way a user meets it and the API the way a client calls it, at every level, automatically and against the live system, with every result visible in public.

## Levels and tools

| Level | Tool | What it proves | Runs | Page |
|---|---|---|---|---|
| UI, end to end | Playwright | The site shows the right numbers, errors and states in a real browser, on desktop and on a phone | Nightly, after every site deploy, on test changes | [Playwright UI Tests](Playwright-UI-Tests) |
| API, functional | Postman + Newman | Every endpoint answers with the right status, error code and shape, for allowed and refused requests | Nightly, after every API deploy | [Postman and Newman](Postman-and-Newman) |
| Performance | k6 | The live API stays fast and error-free under a small steady load | By hand | [k6 Load Test](k6-Load-Test) |
| Unit | Vitest | The calculation, money format and API logic are right before anything is deployed | Every push | [Unit Tests](Unit-Tests) |
| Test management | Jira + AIO Tests | Every requirement has a written, executable case, and every run is recorded with evidence | By hand, in test cycles | [Jira and AIO Tests](Jira-and-AIO-Tests) |

## Principles

- **Test the live system.** Playwright, Newman and k6 run against the real site and the real API, not a copy.
- **Make results predictable.** Exchange rates change every day, so UI tests that check conversion replace the rate answer with fixed test data (mocks), and the API's test data is reset every night.
- **Check codes, not wording.** API tests check the status code and the stable error `code`; UI tests check exact on-screen texts, because spelling is part of what the user sees.
- **Positive and negative cases.** Every area has refused requests and invalid input next to the happy path: tip above 100%, six people, an unknown currency, a missing token, someone else's bill.
- **No secrets in the open.** Passwords live in GitHub secrets and Postman's local values, never in the repository, the collection or a report.
- **Stay free.** Every tool and service is on a free plan; the load test is kept small to stay inside Cloudflare's free limits, and GitHub Pages is never load-tested.

## Where the results are

See [CI and Reports](CI-and-Reports) for every workflow, its schedule and its report page.
