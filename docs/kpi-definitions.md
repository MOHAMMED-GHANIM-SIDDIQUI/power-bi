# KPI Definitions

Use this file to document the business logic inside `reports/amazon-dashboard.pbix`.

## Core Metrics To Verify

| KPI | Business Question | Review Notes |
|---|---|---|
| Total Sales | How much revenue was generated? | Confirm currency formatting and aggregation level. |
| Total Orders | How many orders were placed? | Confirm whether cancelled or returned orders are excluded. |
| Average Order Value | What is the typical order size? | Validate formula as sales divided by order count. |
| Category Performance | Which product categories perform best? | Check sort order, drilldown behavior, and slicer interaction. |
| Time Trend | How does performance change over time? | Confirm date hierarchy and month/year filters. |

## Data Model Notes

- Add source table names after opening the PBIX in Power BI Desktop.
- Record all DAX measures with exact formulas before using this as a flagship portfolio project.
- Document refresh assumptions, data date range, and any manual transformations.
