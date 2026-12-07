# Aurum Money

A responsive personal-finance frontend for Bangladesh, built with React, TypeScript, Vite, Recharts and Lucide.

## Run locally
1. Install Node.js 20 or newer.
2. Download or clone this repository.
3. In the project folder run: npm install
4. Run: npm run dev
5. Open the local URL printed by Vite.

## Build
Run npm run build, then npm run preview.

## Implemented in this prototype
- Responsive desktop and mobile dashboard navigation.
- Balance, income, expense and savings overview with cash-flow and category charts.
- Searchable transaction ledger with income/expense filters.
- Add income/expense modal with category, date, payment method and notes.
- Budget, savings goals, loans, upcoming bills, reports and settings screens.
- Bangladesh-oriented BDT presentation.

## Data and security status
This is an interactive frontend prototype, not yet a secure production finance service. Sample figures are illustrative. Transactions are currently held in React memory and are lost when the page is refreshed. There is no account registration, cloud sync, database, bank connection, receipt upload or production authentication. Do not enter sensitive real financial information.

## Publish on GitHub Pages
Open repository Settings > Pages. Set Build and deployment Source to GitHub Actions. Then open Actions and wait for the Deploy Aurum Money workflow to finish successfully. The intended site URL is https://yousf7810659289-source.github.io/Money-plan/ .