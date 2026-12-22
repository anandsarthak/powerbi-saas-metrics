# SaaS Metrics Dashboard in Power BI (ARR, NRR, LTV:CAC, DAX)

By **Sarthak Anand**

> **Sample project with synthetic data.** Flowdesk is a fictional B2B SaaS company; all accounts and numbers are generated.

![Walkthrough of the five report pages and the month filter](screenshots/walkthrough.gif)

## What it answers

ARR grew 77% to $15.2M in 2025. The report shows whether that growth will last, and which channels deserve more budget.

- **Growth depends on new customers:** net retention is 101.2%, but gross retention is only 85.6%.
- **One channel does not pay off:** Paid Social returns 2.3x its cost and loses 5.6% of its customers a month.
- **Two channels are underfunded:** Content / SEO (9.9x) and Partners (8.9x) receive 14% of the spend.

Full write-up: [Case_Study.pdf](Case_Study.pdf).

## The five pages

### 1. Overview
The five headline numbers against targets, the ARR bridge, and a status and suggested action for each channel.

![Overview page](screenshots/P3_1_overview.png)

### 2. Growth
Revenue gained and lost each month, and growth by segment, region, industry and channel.

![Growth page](screenshots/P3_2_growth.png)

### 3. Retention
Who stays, by the quarter they joined, and where revenue is lost.

![Retention page](screenshots/P3_3_retention.png)

### 4. Acquisition
LTV:CAC, payback and share of spend by channel.

![Acquisition page](screenshots/P3_4_acquisition.png)

### 5. Accounts
Customers that cut their spend in the last three months.

![Accounts page](screenshots/P3_5_accounts.png)

## Design choices

- **Headlines are DAX measures**, so they stay correct when you pick another month, segment or region.
- **Targets are editable assumptions:** net retention 100%, gross retention 90%, LTV:CAC 3x, payback 12 months. Each is one measure. LTV assumes an 80% gross margin.
- **One status rule everywhere:** Act = 10% or more worse than target, Watch = up to 10% worse, On track = at target or better. Status always has a symbol and a word, not only a colour.
- **No misleading CAC:** marketing spend is recorded by channel only, so LTV:CAC and payback are hidden when you filter by segment or region.

## Files

| Path | What it is |
|---|---|
| `data/` | `accounts.csv`, `mrr_monthly.csv`, `marketing_spend.csv` (synthetic) |
| `DAX_Measures.dax` | Every measure and calculated column, readable |
| `Case_Study.pdf` | Project write-up |

The Power BI file itself is not public. I can walk you through the live report on a call.

## Copyright

© 2026 Sarthak Anand. All rights reserved. Published for viewing only: please do not copy, reuse or present any part of it as your own. See [LICENSE](LICENSE).
