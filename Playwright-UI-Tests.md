# Playwright UI Tests

The UI tests are in [e2e/](https://github.com/t605/TipCalculator/blob/main/e2e), written with [Playwright](https://playwright.dev) in TypeScript. Each test opens the live site in a real browser, types into the fields and checks exactly what the page shows. Every test runs twice: **desktop Chrome** and a **phone** (Pixel 7, Playwright's closest preset to a Samsung Galaxy A56), so 20 tests make 40 runs.

Latest report: https://t605.github.io/TipCalculator/reports/playwright/

## What is covered

| File | Tests |
|---|---|
| `smoke.spec.ts` | The page opens with the title, the logo and the version |
| `calc.spec.ts` | Tip and total (100 + 10%, 1,234.50 + 10%); splitting between 2 and 3 people; tip 150% error; 6 people error; Clear all changes |
| `conversion.spec.ts` | USD to ILS and USD to EUR at fixed rates, with the EUR money format (99,00); conversion with splitting |
| `rates.spec.ts` | Exchange-rate states: loading (FN-50), downloaded once a day (FN-51), offline with saved rates (FN-52), no rates and none saved (FN-53), Try again after an error (FN-54), a broken rate answer (FN-55) |
| `share.spec.ts` | Share copies the result text; share and copy both fail (FN-62); the share sheet is closed (FN-61) |

The FN numbers are the case IDs in the test plan (see [Jira and AIO Tests](Jira-and-AIO-Tests)).

## How the tests find elements

Every control has a stable `data-testid`, so tests don't break when the design changes:

```ts
await page.getByTestId('bill-input').fill('100')
await page.getByTestId('tip-input').fill('10')
await expect(page.getByTestId('total')).toHaveText('110.00')
```

## How the mocks work

Real exchange rates change every day, so a test that expects "385.00 ILS" would fail tomorrow. Playwright's `page.route()` catches the site's rate request before it leaves the browser and answers it with fixed test data:

```ts
await page.route('**/rates?**', async (route) => {
  await route.fulfill({
    json: { base: 'USD', rates: [{ quote: 'ILS', rate: 3.5, date: '2026-12-19' }] },
  })
})
```

The same idea checks the states that are hard to get by hand:

- `route.abort()` makes the request fail, as if there were no internet (FN-53).
- A flag that fails the first request and answers the second checks **Try again** (FN-54).
- Counting the calls checks that rates are downloaded only once a day (FN-51).
- `page.addInitScript()` puts saved rates into the browser's storage before the page loads, for the offline case (FN-52), and replaces the browser's share and clipboard functions for the Share tests.

The app is a PWA, so the config blocks its service worker; otherwise the service worker could answer from its cache and `page.route()` would never see the request.

## Run them

Once on a new computer: `npm install`, then `npx playwright install` (see [Troubleshooting](Troubleshooting)). Then, in the repository folder:

| Command | What it does |
|---|---|
| `npx playwright test` | Runs every test in both browsers |
| `npx playwright test --ui` | Opens Playwright's window: press play on one test and watch each step |
| `npx playwright test --headed` | Shows the browser while the tests run |
| `npx playwright test --project=mobile-android` | Only the phone |
| `npx playwright show-report` | Opens the HTML report of the last run |

### UI mode for manual review

Test cases in Jira that are run with Playwright are run in **UI mode** (`--ui`): the tester presses play on each test and watches every step, checking texts and spelling on screen by eye, not only the pass or fail mark.

## In GitHub Actions

The workflow **UI tests (Playwright)** runs every night at 04:30 UTC, after every site deploy, when a test changes, and by hand (Actions > UI tests (Playwright) > Run workflow). On GitHub a failed test is tried once more and marked flaky if it then passes. See [CI and Reports](CI-and-Reports).
