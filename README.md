# Mealheiro

**Give every euro a purpose before you spend it.**

Mealheiro is a personal finance app in a single HTML file. It separates your money by what it is *for*, not by which bank it sits in. *Mealheiro* is Portuguese for "piggy bank".

No account · No bank connection · No network requests · Free and open source

[**Download the latest release**](https://github.com/Nespre/mealheiro/releases/latest)

![Allowance screen showing a monthly spending plan](docs/allowance.png)

## Why it exists

I managed my money for years with other people's apps, and then with a spreadsheet I built myself. They could tell me where my money was. I wanted to decide what it was for.

So the accounts in Mealheiro are not bank accounts. They are intentions.

## How it works

1. You receive €1,000. It lands in your **Inbox**.
2. You move €700 to **Allowance** and €150 to **Wishes**. The rest waits in the Inbox until you decide.
3. In Allowance, you plan €150 for groceries.
4. You spend €30 at the supermarket. You still have €120 for groceries.

Mealheiro is built around five fixed accounts. You can rename them, but not remove them.

| Account | What it is for |
|---|---|
| **Inbox** | Receives all your income, ready to be distributed |
| **Allowance** | Pays for planned and flexible spending |
| **Sinking funds** | Sets money aside for expenses that come back |
| **Wishes** | Holds money for your goals |
| **Arcade** | Reserved for a future feature; for now it only holds and moves money |

## Features

- **Plan each month** by category, and copy the previous month's plan.
- **Save for goals** and follow their progress.
- **Distribute your income** from the Inbox by percentage or by amount.
- **Prepare for recurring expenses** with automatic transfers to sinking funds.
- **Compare with reality:** check your balances against your real ones and adjust the difference.
- **See your month** on a dashboard with what is left to spend, the amount per day and charts.

| Wishes | Dashboard |
|---|---|
| ![Wishes screen with goals and their progress](docs/wishes.png) | ![Dashboard with a summary of the month](docs/dashboard.png) |

*All screenshots use fictional data. Mealheiro is currently in development, so its appearance may vary.*

## Getting started

1. Download `mealheiro.html` and `transactions.empty.json` from the [latest release](https://github.com/Nespre/mealheiro/releases/latest).
2. Make a copy of `transactions.empty.json` and name it `transactions.json`. This is your data file.
3. Open `mealheiro.html` in your browser, select **Open file** and choose your copy.
4. In **Lists**, create your categories.
5. In **Record**, choose **Income**, enter an amount and select **Add transaction**.
6. Before spending, record a **Transfer** with *Account* set to Allowance and *Reversed account* set to Inbox.
7. Select **Save**.

Want to look around first? Open `transactions.example.json` instead: it is a demo file with fictional data.

Already have money set aside? Go to **Accounts > Reality check** to enter your real balances and adjust.

## Your data

Everything you record lives in one JSON file that you own. The app sends it nowhere.

That also means you are the one looking after it:

- **The file is not encrypted.** Keep it somewhere private.
- **Save before closing.** Chrome and Edge write to the same file. Other browsers download a new copy, which must replace the old one. On iPhone, Save opens the share sheet.
- **Back up often.** There are no automatic backups. Copy your JSON file.
- **Use one window and one device at a time.** The last save overwrites the others without warning.
- **Be careful when deleting.** Deleting a category, account or payment method also deletes the transactions that use it, and there is no undo. Archive it instead.

## Current limitations

- Euro only
- Interface in English only
- No sync between devices
- No import from banks or CSV files
- A purchase cannot be split across categories

Version 1.1.0 was checked in Chromium on Linux, at computer and phone sizes. Other browsers and systems have not been verified yet, so reports are welcome.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/Nespre/mealheiro/issues). Please never attach your real data file.

## About this project

I build Mealheiro for myself first and share it in case it is useful to you too. The idea and the design decisions are mine, and I use AI tools to help write the code.

## License

Copyright © 2026 Nespre. Released under the [GNU General Public License v3.0](LICENSE).
