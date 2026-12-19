# MoneyWise

**Know your money. Own your future.**

MoneyWise is a personal finance tracker for students, built for IAIB 2026. It helps you record pocket money and spending, track a savings goal, and stay inside a monthly budget. It works in the browser with no login and no server.

## Problem being solved
Many students receive pocket money or gifts but don't know where it goes. MoneyWise shows income, spending and savings progress clearly, with simple alerts that explain what to do next.

## Target audience
School and college students who want to manage small amounts of money.

## Features
- Add, edit and delete transactions (Money In / Money Out) with validation
- Transaction history, newest first, saved in the browser
- Search and filters: text, type, category, start and end date
- Dashboard: total received, total spent, current balance, savings goal progress
- Charts: spending by category (donut) and income vs expenses (bars)
- Savings goal with progress, remaining amount, overdue and completed states
- Smart alerts: daily savings recommendation, top spending category, budget warning, inactivity reminder
- Analytics page with week, month, last month, year and all-time filters
- Monthly budget with 80% warning and over-budget alert
- No-spend streak and savings milestones (25%, 50%, 75%, 100%)
- MoneyWise Smart Coach: rule-based tips from your own recorded data (no external AI)
- Dark and light themes, mobile-friendly layout
- Settings: demo data, CSV export and import, clear all data

## Screenshots
Add screenshots here (Dashboard, Transactions, Goals, mobile view).

## Technologies used
- HTML, CSS and JavaScript (single file, no build step, no framework)
- Inline SVG for charts
- Browser localStorage for saving data
- Built with the help of Claude (AI assistant)

## Architecture overview
The whole app is one file, `index.html`. Money calculations are separate JavaScript functions (balance, goal progress, budget, streak, insights). The screens are rendered from the saved data every time something changes, so all numbers, charts and alerts always match the records.

## Run locally
1. Download `index.html`.
2. Open it in any modern browser. No installation needed.

## How browser storage works
Data is saved in the browser's localStorage on the current device. It is not sent anywhere and does not sync to other devices. Clearing browser data deletes it, so use Settings > Export to back up. If saved data is corrupted, a backup copy is kept.

## Testing summary
Manual testing checklist (mark after you test):
- Add income and expenses, check balance
- Edit and delete a transaction
- Validation: blank, zero, negative amounts, invalid date, missing category
- Search and filters
- Savings goal, completed goal, overdue goal
- Budget remaining and warnings
- Data stays after refresh
- CSV export and import
- Mobile layout at 320px width

## Live demo
Link: [https://drive.google.com/file/d/1GouM3rntSYD3U2MEUx4rwaaZ9G0nH0qD/view?usp=sharing] and [https://drive.google.com/file/d/10Yio1zNe1nad0cDgqLEvumKcA9eyjxwp/view?usp=sharing]

## GitHub repository
Link: https://github.com/Bhumanb/money-wise

## Known limitations
- Data stays on one browser and device
- Currency is fixed to INR
- CSV export opens a copy box rather than downloading a file in some hosted environments
- No bank connection or multi-user accounts

## AI tools used
- Claude (Anthropic) generated the application code.
