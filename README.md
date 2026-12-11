# Banking Operations Analytics Dashboard

An Excel-based portfolio project that simulates retail banking operations for a fictional branch. The project connects customer records, accounts, transactions, service requests, and product adoption data into an interactive management dashboard.

> **Synthetic-data disclaimer:** Every record in this repository is fictional and was generated for learning. It contains no real customer information, real account numbers, confidential banking data, or South Indian Bank branding. This project is not affiliated with or endorsed by South Indian Bank.

## Project objective

The workbook demonstrates how an operations analyst can turn branch records into useful service, transaction, and business-development insights using Microsoft Excel.

## Key features

- 500 synthetic customers and 600 accounts.
- 5,000 transactions across branch, ATM, UPI, mobile, and internet channels.
- 250 service requests with status, priority, resolution time, and target tracking.
- 300 banking-product adoption records.
- Excel Tables with filters and structured references.
- KPI cards for customers, accounts, transactions, deposit flow, service requests, and resolution performance.
- Monthly deposit and withdrawal trend chart.
- Transaction-channel mix chart.
- Service-request category chart.
- Product-adoption chart.
- Data validation lists and conditional formatting.
- Analysis worksheets that can be refreshed or extended in Excel.
- Data dictionary and validation documentation.

## Workbook structure

| Sheet | Purpose |
|---|---|
| Dashboard | KPI cards, charts, navigation, and interpretation note |
| Customers | Customer master data |
| Accounts | Account records linked to customers |
| Transactions | Transaction-level activity linked to accounts |
| Service Requests | Customer complaints and requests |
| Banking Products | Product adoption and engagement records |
| Transaction Analysis | Monthly branch flow and transaction summaries |
| Customer Service Analysis | Request-category and resolution summaries |
| Business Development | Product adoption and opportunity signals |
| Data Dictionary | Field definitions and data notes |
| Lists | Validation values used by dropdown controls |

## Excel techniques demonstrated

The workbook uses Excel Tables, `SUMIFS`, `COUNTIF`, `COUNTA`, `AVERAGE`, `IF`, structured references, data validation, conditional formatting, charts, and formula-driven KPI cards. The source tables have filter controls for quick exploration. The Dashboard includes dropdown controls for month and account type as a foundation for extending the dashboard with additional filtered formulas or PivotTable slicers in desktop Excel.

## Important business rule

Transfers are counted as transaction activity, but the deposit and withdrawal KPIs only include completed credits or debits where `Is_Branch_Flow = Yes`. This prevents internal transfers from being incorrectly treated as new branch deposits or withdrawals.

## Key synthetic findings

- The largest transaction activity comes from digital channels, especially UPI and mobile banking.
- Branch-flow KPIs are separated from transfer activity so that the deposit-flow view remains operationally meaningful.
- Service request categories show where customer-facing teams may need standard responses or escalation procedures.
- Digital banking and card-related product records provide a simple way to identify customer-engagement opportunities.

## How to use the workbook

1. Open `Banking-Operations-Analytics-Dashboard.xlsx` in Microsoft Excel.
2. Start on the `Dashboard` sheet.
3. Use the table filters on each source sheet to inspect records.
4. Review formulas in the KPI value cells to understand how metrics are calculated.
5. Edit or append source records only inside the Excel Tables.
6. Use **Data > Refresh All** or recalculate the workbook after changing source data.
7. Review the analysis sheets before presenting findings.

## Validation checks included

The generated data was checked for unique primary keys, valid customer-account links, valid transaction-account links, non-negative account balances, valid service-request dates, and logical resolution fields. See `docs/validation_report.md` for the checks and results.

## Portfolio and interview use

This project can support a CV or interview discussion about Excel data modelling, customer service metrics, transaction classification, digital-channel adoption, and branch operations. It should be described as a synthetic learning project, not as direct banking work experience.

## Repository contents

- `Banking-Operations-Analytics-Dashboard.xlsx` — main workbook.
- `data/*.csv` — synthetic source datasets.
- `docs/data_dictionary.csv` — field-level definitions.
- `docs/validation_report.md` — reproducibility and data-quality checks.
- `docs/cv_and_interview_notes.md` — concise CV wording and interview talking points.
- `screenshots/dashboard_preview.png` — static preview for the repository page.
- `build_banking_dashboard.py` — reproducible workbook and dataset builder.
