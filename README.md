# SaaS Metrics Dashboard in Power BI (ARR, NRR, LTV:CAC, DAX)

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
Customers that cut their spend in the last three months, ready to export.

![Accounts page](screenshots/P3_5_accounts.png)

## Design choices

- **Headlines are DAX measures**, so they stay correct when you pick another month, segment or region.
- **Targets are editable assumptions:** net retention 100%, gross retention 90%, LTV:CAC 3x, payback 12 months. Each is one measure. LTV assumes an 80% gross margin.
- **One status rule everywhere:** Act = 10% or more worse than target, Watch = up to 10% worse, On track = at target or better. Status always has a symbol and a word, not only a colour.
- **No misleading CAC:** marketing spend is recorded by channel only, so LTV:CAC and payback are hidden when you filter by segment or region.

## Open it

1. Copy the `data` folder to `C:\SaaS-Metrics\data\`, or anywhere you like.
2. Open `pbip/SaaS Metrics.pbip` in Power BI Desktop (Windows).
3. If you used another folder: Transform data > Edit parameters > `DataFolder` = your folder path, ending with `\`.
4. Select Refresh.

## Files

| Path | What it is |
|---|---|
| `pbip/` | Power BI project: semantic model (star schema, 132 measures) and the five-page report |
| `data/` | `accounts.csv`, `mrr_monthly.csv`, `marketing_spend.csv` (synthetic) |
| `DAX_Measures.dax` | Every measure and calculated column, readable |
| `Case_Study.pdf` | Project write-up |
