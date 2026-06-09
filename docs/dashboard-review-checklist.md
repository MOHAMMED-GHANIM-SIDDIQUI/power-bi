# Dashboard Review Checklist

Run this checklist before sharing screenshots, PDFs, or the Power BI file with recruiters or stakeholders.

## Data Model

- Confirm relationships are active and use the intended cardinality.
- Check column data types after Power Query transformations.
- Validate date table behavior if time-series visuals are present.
- Remove unused columns that do not support reporting or analysis.

## Measures And KPIs

- Verify all DAX measures against a manual sample calculation.
- Use consistent number, currency, and percentage formats.
- Make KPI names business-friendly and consistent across pages.

## Report Experience

- Confirm slicers affect only the intended visuals.
- Keep color usage consistent across categories and pages.
- Add descriptive page titles.
- Test the report at common laptop screen sizes.

## GitHub Presentation

- Export representative page screenshots to `screenshots/`.
- Add a short insight summary to the README after reviewing final visuals.
- Include data-source and refresh notes when the dataset source is known.
