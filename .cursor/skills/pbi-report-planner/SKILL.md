---
name: pbi-report-planner
description: Plan Power BI report pages, KPIs, visuals, slicers, and analytical questions from an existing semantic model.
---

# Power BI report planner

Use this skill before creating or materially redesigning report pages.

## Procedure
1. Inspect the semantic model and list tables, columns, relationships, measures, date table, and fact grain.
2. Confirm the business definitions in `AGENTS.md`. Identify unsupported requested metrics.
3. Translate each business question into:
   - audience and decision supported
   - measure and dimensions
   - recommended visual
   - required filters/slicers
   - expected interaction or drill-through
4. Propose a page-level wireframe in text before implementation.
5. Prefer a small number of focused pages over one crowded page.
6. Reuse existing measures. Request missing measures from the DAX skill.
7. After implementation, provide a page-by-page inventory and validation notes.

## Suggested AdventureWorks report

### Page 1 — Executive Sales Overview
- KPI cards: distinct orders, units sold, estimated gross sales, average order value.
- Line chart: estimated gross sales by week.
- Bar chart: estimated gross sales by category.
- Bar chart/map: estimated gross sales by country.
- Slicers: OrderDate, country, category.

### Page 2 — Product Performance
- Bar chart: distinct orders by subcategory.
- Bar chart: estimated gross sales by category and subcategory.
- Matrix: category > subcategory > product, with orders, units, estimated sales.
- Top N products by estimated sales.
- Slicers: date, category, product colour.

### Page 3 — Customer & Occupation
- Bar chart: distinct orders by occupation.
- Bar chart: estimated gross sales by occupation.
- Top customers by estimated sales.
- Customer cohort or age-band analysis only if age bands are defined transparently from BirthDate.
- Do not display customer email addresses.

### Page 4 — Returns Analysis
- Return quantity trend by ReturnDate.
- Returns by product category/subcategory and country.
- Return rate only if a defensible denominator and aligned date/filter semantics are implemented. Explain whether the rate is quantity-based or order-based.

## Visual selection
- Time trend: line chart.
- Ranked categories/countries/customers: horizontal bar chart.
- Composition: 100% stacked bar only when proportions are the question.
- Detail: matrix/table with hierarchy and conditional formatting.
- KPI: card with clear comparison period where a valid prior period exists.
- Geography: map only when geographic distribution matters and geocoding is reliable.

## Acceptance criteria
- Every visual has a meaningful title and correct aggregation.
- Top N visuals sort descending by the selected measure.
- Date slicers filter all intended visuals.
- No duplicated or misleading totals.
- Distinct orders are not summed across overlapping categories.
- Estimated sales caveat is visible on relevant pages.
