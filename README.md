# SaaS Metrics Dashboard in Power BI (ARR, NRR, LTV:CAC, DAX)

By **Sarthak Anand**

> **Sample project with synthetic data.** Flowdesk is a fictional B2B SaaS company; all accounts and numbers are generated.

![Walkthrough of the five report pages](screenshots/walkthrough.gif)

## What it answers

ARR grew 77% to $15.2M in 2025. Each page answers one question with one picture and one sentence.

- **What moved revenue:** new customers added $6.88M. Upgrades ($1.96M) did not cover what was lost ($2.23M).
- **Who stays:** 72% of small customers stayed for 12 months, against 92% of enterprise customers.
- **When customers leave:** one in three lost customers left within three months of joining.
- **Which channels pay back:** Paid Social returns $2.28 for each $1, below the $3 target. Content ($9.91) and Partners ($8.93) get only 14% of the budget.
- **Who to call:** 36 customers cut their spend in the last three months.

Full write-up: [Case_Study.pdf](Case_Study.pdf).

## The five pages

### 1. Growth
![Growth page](screenshots/P3_1_growth.png)

### 2. Loyalty
![Loyalty page](screenshots/P3_2_loyalty.png)

### 3. Exits
![Exits page](screenshots/P3_3_exits.png)

### 4. Channels
![Channels page](screenshots/P3_4_channels.png)

### 5. Calls
![Calls page](screenshots/P3_5_calls.png)

## Design choices

- **Pictures are DAX measures** that write SVG, so they redraw when you filter by month, customer size or region.
- **Answers are DAX measures** too, so the sentence under each title follows the filter.
- **No misleading channel cost:** marketing spend is recorded by channel only, so the Channels page has no size or region filter.
- **Editable target:** the $3 return target is one measure. Lifetime value assumes an 80% gross margin.

## Files

| Path | What it is |
|---|---|
| `data/` | `accounts.csv`, `mrr_monthly.csv`, `marketing_spend.csv` (synthetic) |
| `DAX_Measures.dax` | Every measure and calculated column, readable |
| `Case_Study.pdf` | Project write-up |

The Power BI file itself is not public. I can walk you through the live report on a call.

## Copyright

© 2026 Sarthak Anand. All rights reserved. Published for viewing only: please do not copy, reuse or present any part of it as your own. See [LICENSE](LICENSE).
