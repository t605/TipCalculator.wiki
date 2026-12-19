# Jira and AIO Tests

Test cases and test runs are managed in Jira with the [AIO Tests](https://www.aiotests.com) app.

- **Space:** "Tip Calculator QA" (key TC), its own Kanban space with its own epic, so this project's tests stay apart from other projects.
- **Access:** the Jira space is private. Access, or exported run reports, can be given on request.

## Test cases

Every case is a real, executable case:

- an objective and the test data;
- numbered steps with the exact action on screen and the expected result of each step;
- the way it is run, and step-by-step run instructions a newcomer can follow.

| Run method | Examples |
|---|---|
| Manual UI | Typing values, checking errors and formats by eye on a phone and a computer |
| Playwright | The UI tests in [e2e/](https://github.com/t605/TipCalculator/blob/main/e2e), run in UI mode: the tester presses play on each test and checks every step and text on screen |
| Postman | One request or folder of the collection |
| Newman | The whole collection from the command line |
| k6 | The load test |

Case IDs such as FN-50 to FN-55 also appear in the Playwright test names, so a result can be traced from the report to the case and back.

## Test runs

Runs are recorded in AIO Tests cycles. The evidence of each run (the Newman, Playwright or k6 report) is saved with a dated name and attached to the run in the cycle.
