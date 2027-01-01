# Project instructions: AI-generated Power BI reports

You are working in a Power BI PBIP project backed by the AdventureWorks CSV dataset.

## Mandatory workflow
1. Inspect the existing semantic model before changing it.
2. Establish the fact-table grain. Sales is one row per order line; use distinct order number for order counts.
3. Reuse existing tables, relationships, measures, naming conventions, and formatting. Do not create duplicate measures or tables.
4. Before creating visuals, propose report pages, business questions, measures, dimensions, and visual types.
5. Use Power BI Modeling MCP for semantic-model operations when available. Use PBIR project artifacts for report authoring only when their structure is understood and supported.
6. Make small, reversible changes. Never overwrite or delete unrelated model/report artifacts.
7. Validate every measure and visual after changes. Compare unfiltered headline metrics with the source profiling benchmarks in README.md.
8. Report exactly what was created, changed, skipped, and any validation failures.

## Business definitions
- Sales line: one record in the combined Sales 2015/2016/2017 fact table.
- Order: distinct `OrderNumber`.
- Units: sum of `OrderQuantity`.
- Estimated gross sales: sum of `OrderQuantity * ProductPrice`. This is not confirmed invoiced revenue.
- Returns: sum of `ReturnQuantity`, analysed using ReturnDate and product/territory dimensions where relationships support it.
- Weekly sales: group OrderDate into Monday-start weeks. Use the Calendar dimension for time intelligence.
- Customer occupation belongs to the customer dimension.
- Country and region belong to the territory dimension.

## Semantic-model safety
- Preserve one-to-many, single-direction dimension-to-fact relationships unless a justified model requirement says otherwise.
- Avoid many-to-many and bidirectional relationships by default.
- Ensure dimension keys are unique and fact foreign keys resolve.
- Use a proper date table and mark it as the date table if supported.
- Do not use `StockDate` as the default sales date. Use `OrderDate`.
- Do not infer actual revenue, profit, discount, margin, or net sales unless the source model contains the required fields.
- Do not expose customer email addresses or unnecessary personal details in report visuals.
- Use explicit measures rather than implicit aggregations for business KPIs.

## Report design
- Use clear titles that state the business question.
- Prefer a restrained, consistent theme, readable labels, accessible contrast, and sensible number formats.
- Avoid 3D charts, decorative gauges, excessive slicers, and visual clutter.
- Include useful slicers for date, country/region, category, and occupation when relevant.
- Use report page tooltips and drill-through only when they add genuine analytical value.
- Include a clear definition for estimated sales in a subtitle, tooltip, or report information page.

## Skills
Use the modular skills under `.cursor/skills/` when the task matches:
- `pbi-semantic-model-builder`
- `pbi-report-planner`
- `pbi-dax-measures`
- `pbi-visual-design`
- `pbi-data-validation`
- `pbi-pbip-mcp-operations`
