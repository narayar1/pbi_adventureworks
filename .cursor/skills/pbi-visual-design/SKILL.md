---
name: pbi-visual-design
description: Design polished, accessible Power BI report pages and visual interactions.
---

# Power BI visual design skill

## Design principles
- Build a visual hierarchy: page title, KPI summary, primary trend, explanatory breakdowns, detail.
- Use consistent fonts, spacing, alignment, number formats, and colour semantics.
- Use a restrained palette; reserve accent colours for emphasis.
- Prefer horizontal bars for long category/customer labels.
- Keep axes and labels readable; avoid unnecessary data labels on dense visuals.
- Sort rankings descending by the measure.
- Avoid pie charts with many categories, 3D visuals, unnecessary gauges, and excessive gridlines.
- Use meaningful titles such as "Estimated Gross Sales by Week" rather than "Sales Chart".
- Add concise subtitles or tooltips to explain non-obvious metrics.

## AdventureWorks page guidance
- Executive: KPI cards across top; weekly line trend; category and country rankings.
- Product: category/subcategory hierarchy, top products, units versus estimated sales.
- Customer: occupation ranking and top customers; do not expose emails.
- Returns: returns trend and product/geography breakdowns.

## Interaction
- Add only slicers that answer real questions: date, country/region, category, occupation.
- Ensure slicers have intentional scope and do not unexpectedly filter unrelated visuals.
- Enable cross-filtering where it supports exploration; disable distracting interactions.
- Add drill-through to product or customer detail only when useful.
- Use report page tooltips for definitions and supporting context.
- Verify keyboard accessibility, contrast, alt text where supported, and tab order.

## Layout checks
- Align visual edges and maintain consistent gutters.
- Avoid overlapping visuals and scrollbars on standard canvas sizes.
- Use concise titles and consistent currency/number display units.
- Check the page at normal viewing scale, not only while editing.
