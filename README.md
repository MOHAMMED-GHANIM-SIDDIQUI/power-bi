<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/powerbi-dark.svg"><img src="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/powerbi-light.svg" width="100%" alt="Amazon sales report"></picture>

# Amazon Power BI Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Business Intelligence](https://img.shields.io/badge/Business%20Intelligence-Sales%20Analytics-203a43?style=for-the-badge)

This repository contains a Power BI dashboard file for Amazon-style sales/business analysis.

## Artifact

```text
reports/amazon-dashboard.pbix
```

## Purpose

The project demonstrates Power BI dashboard-building practice: importing data, shaping business metrics, creating visuals, and presenting insights in an interactive BI report.

## Suggested Review Flow

1. Open `reports/amazon-dashboard.pbix` in Power BI Desktop.
2. Review the data model and relationships.
3. Inspect calculated columns/measures.
4. Open each report page and validate the visual story.
5. Export screenshots or a PDF for GitHub-friendly preview.

## Architecture

```mermaid
flowchart LR
    A["Source data"] --> B["Power Query transforms"]
    B --> C["Data model"]
    C --> D["Measures / KPIs"]
    D --> E["Interactive report pages"]
    E --> F["Business insights"]
```

## Current Limitations

- The repository currently contains the `.pbix` artifact and documentation scaffolding.
- GitHub cannot preview Power BI files directly.
- Screenshots and exported PDFs should be added for recruiter and stakeholder review.

## Recommended Improvements

- Add `/screenshots` with dashboard page previews.
- Add a short executive summary of insights.
- Export a PDF version for easy viewing.
- Document data source and refresh assumptions.

## Documentation

- `docs/kpi-definitions.md` outlines the business metrics that should be reviewed inside the Power BI file.
- `docs/dashboard-review-checklist.md` gives a repeatable QA pass for visuals, filters, and data model review.

## Roadmap

- Add dashboard screenshots
- Add measure/KPI documentation
- Add stakeholder summary
- Add refresh and deployment notes

## License

No license file is currently included. Add a license before reusing or distributing this project.
