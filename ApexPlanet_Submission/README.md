# Apex Planet interactive dashboard

This folder contains a static sales dashboard and its deep-dive report.

## Files
- `index.html` — interactive dashboard; opens locally in a modern browser.
- `sales-data.js` — record-level data used for client-side filtering and charting.
- `deep_dive_report.md` — KPI definitions, formulas, findings, and limitations.

## Run locally
Open `index.html` in a modern browser. No build step or external JavaScript library is required.

## Before public hosting
`sales-data.js` includes record-level order/customer identifiers and demographic, city, and purchase fields. Do not upload it to a public repository unless the data owner has confirmed the records are synthetic or approved for public release. For a public dashboard, replace it with a disclosure-reviewed, appropriately aggregated dataset first. No public deployment has been made.
