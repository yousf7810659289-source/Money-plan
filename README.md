# Aurum Money

A fresh, mobile-first personal finance dashboard for Bangladesh, built with React, TypeScript, Vite, Recharts and Lucide.

## Run locally

1. Install Node.js 20 or newer.
2. Run `npm install`.
3. Run `npm run dev` and open the local URL printed by Vite.
4. Run `npm run build` to create the production bundle.

## Current implementation

- Responsive finance dashboard with balance, income, expenses and savings overview.
- Cash-flow and spending visualizations.
- Transaction list with search and income/expense filters.
- Add transaction form with amount, category, payment method, date and note.
- Budget overview, savings goals, loans, upcoming bills, reports and preferences screens.
- BDT currency presentation and Bangladesh-oriented sample content.

## Data and security status

This first release is a frontend prototype. It uses illustrative sample data and in-memory React state. Transactions added during a session update the dashboard but are not yet stored permanently or synced to an account. Authentication, a secure backend, database persistence, receipt uploads and scheduled notifications are not yet connected. Do not enter real financial or account credentials into this prototype.

## Planned milestones

1. Validate UI and core interaction flows.
2. Add authenticated API and strict per-user database isolation.
3. Persist transactions, budgets, goals, loans and recurring bills.
4. Add receipt storage, reminder scheduling and export.
5. Add automated tests, accessibility review and deployment configuration.
