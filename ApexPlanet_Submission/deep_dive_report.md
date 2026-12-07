# Apex Planet Sales Deep-Dive Report

## Executive summary

This analysis reviews 1,000 sales records from January 1, 2025 through January 1, 2026. Recorded sales total **?139,399,439.65**, representing **992 distinct orders**, **947 unique customers**, and **5,435 units sold**. The highest-revenue age band with recorded age is **26-35**; the highest average order value is in **18-25**.

## Core KPIs

| KPI | Formula | Result | Business rationale |
|---|---|---:|---|
| Total revenue | `SUM(Total_Sales)` | ?139,399,439.65 | Measures gross sales value and overall sales scale; it is not profit. |
| Total orders | `COUNT DISTINCT(Order_ID)` | 992 | Measures transaction volume without double-counting repeated order IDs. |
| Average order value | `Total revenue / distinct orders` | ?140,523.63 | Indicates sales value per transaction. |
| Unique customers | `COUNT DISTINCT(Customer_ID)` | 947 | Measures customer reach while allowing repeat purchases. |
| Units sold | `SUM(Quantity)` | 5,435 | Tracks unit demand independently from changes in unit price. |

## Deep dive: age-band segmentation

| Age band | Records | Revenue | Distinct orders | Avg. order value | Revenue share |
|---|---:|---:|---:|---:|---:|
| 18-25 | 158 | ?22,284,096.94 | 157 | ?141,936.92 | 16.0% |
| 26-35 | 219 | ?29,632,336.96 | 217 | ?136,554.55 | 21.3% |
| 36-45 | 203 | ?28,044,649.24 | 203 | ?138,150.98 | 20.1% |
| 46-55 | 202 | ?28,216,508.63 | 202 | ?139,685.69 | 20.2% |
| 56-65 | 198 | ?27,733,251.41 | 197 | ?140,777.93 | 19.9% |
| (Missing) | 20 | ?3,488,596.47 | 19 | ?183,610.34 | 2.5% |

### Findings

- **Revenue leader:** 26-35 contributes ?29,632,336.96 (21.3% of recorded revenue) over 217 distinct orders.
- **Highest AOV:** 18-25 averages ?141,936.92 per distinct order. This reflects order value, not purchase frequency.
- **Data quality:** 20 records (2.0%) have missing age and 13 (1.3%) have missing city. The dashboard retains a `(Missing)` option instead of silently dropping them.
- **Partial period:** the date range ends January 1, 2026, so January 2026 is a one-day partial month and should not be compared with full months.

## Interactive dashboard

Open [`index.html`](./index.html) in a browser. Category, city, age-band, and gender filters update all dashboard KPI cards and charts. ?All? includes missing values; ?(Missing)? isolates them. The age-band deep-dive table is intentionally based on the full dataset, independent of dashboard selections. The dashboard uses embedded data and no external libraries.

## Method and limitations

- Revenue is the sum of `Total_Sales`; orders and customers are distinct identifier counts. AOV is revenue divided by distinct orders.
- Data contains sales and demographic dimensions but no cost, acquisition date, funnel events, or longitudinal retention outcomes. Profit, conversion, cohort retention, and customer lifetime value cannot be reliably measured from these fields.
- Customer age segmentation is descriptive and does not establish cause or predict future behavior.
