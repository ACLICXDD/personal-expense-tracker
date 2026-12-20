# Ledger — Personal Expense Tracker

A lightweight personal finance dashboard for tracking income, expenses, monthly budgets, and cash flow. It runs in the browser with no build step or external dependencies.

## Run it

1. Clone or download this repository.
2. Open `index.html` in a modern browser.
3. Add income or expenses with **Add transaction**.

You can also serve the folder with any static web server. For example, with Python installed:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Features

- Monthly income, spending, available balance, and savings rate summaries
- Six or twelve month cash flow chart
- Category budget limits with visual progress indicators
- Add income and expense entries with category, date, and account
- Search transactions and filter by income or expense
- Export transaction data to CSV
- Responsive layout for desktop and mobile screens
- Sample activity on first launch so the dashboard is ready to explore

## Project files

```text
.
├── index.html                 # App page and accessible structure
├── assets/
│   ├── css/styles.css         # Responsive dashboard styles
│   └── js/app.js              # Transaction, budget, chart, and export logic
├── outputs/
│   └── expense-tracker.html   # Standalone all-in-one copy
└── README.md
```

## Data storage

Transactions and budget limits are stored in the browser's `localStorage` for the current site origin. They stay in that browser profile and are not sent to a server. Clearing browser site data will remove them. CSV export downloads a copy of the transactions.

## Currency

The sample dashboard formats values as US dollars. To change the currency, update the `currency` option in the `money` formatter in `assets/js/app.js`.
