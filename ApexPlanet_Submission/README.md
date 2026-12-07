# Apex Planet interactive dashboard

Static, GitHub Pages-ready sales dashboard and deep-dive report.

## Files
- `index.html` — dashboard and interactive charts.
- `aggregate-data.js` — precomputed grouped results; contains no row-level order or customer identifiers.
- `deep_dive_report.md` — KPI definitions, formulas, findings, and limitations.

## Run locally
Open `index.html` in a modern browser. No build step or external JavaScript library is required.

## Publish with GitHub Pages
The public data bundle contains pre-aggregated metrics only. Dashboard selections with fewer than 10 source records are suppressed, as are chart groups below that threshold.

1. Upload the contents of this folder to the root of the GitHub repository.
2. Open **Settings → Pages**.
3. Choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After deployment, GitHub displays the live URL in the Pages settings.
