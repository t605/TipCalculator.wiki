# Using the App

Open https://t605.github.io/TipCalculator/ on a phone or a computer. On a phone it can be installed: Android (Chrome, Edge, Samsung Internet) menu > **Install app**; iPhone (Safari) **Share** > **Add to Home Screen**.

## Steps

1. Enter the bill amount (comma or dot both work) and pick its currency (USD by default).
2. Enter the tip percentage. The tip amount and the total appear at once.
3. Optional: in **Convert to**, choose a second currency to see the total in it, with the rate and its date.
4. Optional: tap **Are you splitting the bill?** and enter the number of people to see each person's share.
5. Tap **Share result** to send the summary (copied to the clipboard on a computer), or **Clear all changes** to start again.

## Rules the app follows

These are the requirements the tests check against.

| Rule | Value |
|---|---|
| Tip percentage | Any number from 0 to 100; above 100 shows "Tip must be from 0 to 100%" |
| Number of people | 1 to 5; 0 or more than 5 shows "Number of people must be from 1 to 5" |
| Splitting | Closed when the page opens |
| Fields | Empty when the page opens; results show 0.00 |
| Invalid input | The field is marked and the results show "—" instead of a wrong number |
| Default currency | USD |
| Stored data | Nothing except the day's exchange rates; no account, no tracking |
| Clear all changes | Empties bill, tip and people, closes splitting, sets USD |

## Currencies and money format

Eight built-in currencies, each written the usual way:

| Currency | Example |
|---|---|
| USD, GBP, ILS | 1,234.50 |
| EUR | 1.234,50 |
| PLN, CZK | 1 234,50 |
| CHF | 1'234.50 |
| HUF | 1 235 (no decimals) |

The list comes from the [Own API](Own-API) (`GET /v1/currencies?enabled=true`), so a currency the admin adds there appears in the app with its own format. Until the API answers, and whenever it doesn't, the app uses the built-in eight.

## Exchange rates

Rates are European Central Bank reference rates from [Frankfurter](https://frankfurter.dev). The app asks for them only when conversion is on, at most once a day:

1. First from its own API (`GET /v1/rates`, kept there for an hour).
2. If the API doesn't answer, straight from Frankfurter.
3. Offline, the last saved rates, marked as saved; with nothing saved, an error and a **Try again** button.

The rate line under the result says which source answered.

## For test automation

Every control has a stable `data-testid` (for example `bill-input`, `tip-input`, `total`, `rates-note`). The full list is in the [README, section "Stable selectors"](https://github.com/t605/TipCalculator/blob/main/README.md#stable-selectors-data-testid).
