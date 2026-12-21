# SaaS Metrics Dashboard: MRR, NRR, CAC & LTV in Power BI (DAX)

> **Sample project with synthetic data.** Flowdesk is a fictional B2B SaaS company; all accounts and numbers are generated.

![SaaS Metrics Dashboard: MRR, NRR, CAC & LTV in Power BI (DAX)](screenshots/P3_1_executive_overview.png)

## What it shows

- ARR $15.2M, 1,756 paying accounts, ARPA $721
- NRR 101% but GRR only 86%: expansion just covers churn
- Blended LTV:CAC 4.3x with 8.7-month payback; Paid Social only 2.3x

Pages: Executive Overview, Unit Economics (2025), Retention & Churn. `SaaS Metrics.pbix` is the same report as a single file. Full write-up: [Case_Study.pdf](Case_Study.pdf).

## Screenshots

![P3_1_executive_overview](screenshots/P3_1_executive_overview.png)
![P3_2_unit_economics](screenshots/P3_2_unit_economics.png)
![P3_3_retention_churn](screenshots/P3_3_retention_churn.png)

## Project notes

```text
SaaS Revenue & Unit Economics Model (Power BI) — sample portfolio project
==========================================================================
Files
  pbip/SaaS Metrics.pbip        Power BI Project. Open with Power BI Desktop (Windows).
  pbip/SaaS Metrics.SemanticModel   Model: 5 tables, 7 relationships, 22 DAX measures, 2 calculated columns.
  pbip/SaaS Metrics.Report      3 pages: Executive Overview, Unit Economics (2025), Retention & Churn.
  data/                         accounts.csv, mrr_monthly.csv, marketing_spend.csv (synthetic).
  DAX_Measures.dax              Every measure and calculated column, readable.
  Case_Study.pdf                Portfolio write-up with ready-to-paste Upwork text.
  cover.png                     1600x1200 portfolio thumbnail.

Open it
  1. Copy the data folder to C:\SaaS-Metrics\data\  (or anywhere).
  2. Open "SaaS Metrics.pbip" in Power BI Desktop.
  3. Transform data > Edit parameters > DataFolder = your folder path, ending with "\".
  4. Refresh. Then File > Save as .pbix if you want a single file.
Data is synthetic. Company and accounts are fictional.
```
