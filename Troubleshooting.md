# Troubleshooting

The full guide, kept up to date in the repository, is [docs/TROUBLESHOOTING.md](https://github.com/t605/TipCalculator/blob/main/docs/TROUBLESHOOTING.md). This page is a short version.

## One-time setup on a new computer (Windows)

Do this once, before the first test run. Open a **new** PowerShell window after each install, so it finds the new command.

| Step | What to install | Command or where |
|---|---|---|
| 1 | App Installer (gives `winget`) | Microsoft Store > App Installer > Get or Update |
| 2 | Node.js LTS and npm | `winget install OpenJS.NodeJS.LTS` or https://nodejs.org |
| 3 | The code | GitHub Desktop > File > Clone repository > `t605/TipCalculator`; before each test session **Fetch origin** and **Pull origin** |
| 4 | The project's packages | In the project folder: `npm install` |
| 5 | Playwright browsers | `npx playwright install` |
| 6 | Postman | https://www.postman.com/downloads/ ; passwords only in **Current value** |
| 7 | Newman and its HTML report | `npm install --global newman newman-reporter-htmlextra` |
| 8 | k6 | `winget install k6 --source winget` |
| 9 | A folder for reports | In the project folder: `mkdir QA\reports` (the `QA` folder is not uploaded to GitHub) |

Check everything at once:

```powershell
winget --version; node --version; npm --version; npx playwright --version; newman --version; k6 version
```

## Common problems

| What you see | Why | What to do |
|---|---|---|
| `winget : The term 'winget' is not recognized` | App Installer is missing or old, or PowerShell was open before it was installed | Step 1, then open a new PowerShell window |
| `node`, `npm`, `newman` or `k6` is not recognized right after installing | This PowerShell window was open before the install | Close it and open a new one |
| `npx.ps1 cannot be loaded because running scripts is disabled on this system` | Windows blocks PowerShell scripts by default | Type `npx.cmd` instead of `npx` (and `npm.cmd` instead of `npm`), or allow scripts for your user once: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| `Need to install the following packages: playwright ... Ok to proceed?` | The project's packages aren't installed, or the code isn't up to date, so `npx` wants to download Playwright separately | Answer `n`. In GitHub Desktop **Fetch origin** > **Pull origin**, then `npm install` in the project folder (steps 3 and 4 above) |
| `Executable doesn't exist ... Please run: npx playwright install` | Playwright's browsers aren't downloaded yet, or Playwright was updated | `npx playwright install` (step 5 above) |
| Newman: `could not find "cli htmlextra" reporter` | PowerShell split `cli,htmlextra` into two words | Put the list in quotes: `-r "cli,htmlextra"` |
| Newman: `could not find "htmlextra" reporter` | The reporter isn't installed | `npm install --global newman-reporter-htmlextra` (step 7 above) |
| Newman: `could not load environment` (or collection) | The file name or folder in the command doesn't match the real file | Check the name in File Explorer (with file extensions shown) and copy it exactly; run the command from the project folder |
| Many tests fail with `401` one after another | The first login failed (wrong admin or demo password), so every request after it has no token | Look at the **first** failure only. Fix the password in Postman's Current value or in `--env-var`, run again |
| Tests in folders 5.2 and 5.7 fail with `503` | Frankfurter, the rate service, didn't answer for a moment | Run again a little later |
| `npm install` prints `found N vulnerabilities` | Warnings about tools used only for building and testing, not the live site | Nothing to do. Don't run `npm audit fix --force`: it can upgrade packages in ways that break the project |
