# AdventureWorks Power BI AI Report Generation Skillset

This package is designed for a Cursor project at `F:\cursorpbi`.

## Recommended installation

Copy the contents into the root of your Cursor workspace (`F:\cursorpbi`) so the resulting structure is:

```text
F:\cursorpbi\
  AGENTS.md
  .cursor\
    rules\
      pbi-report-governance.mdc
    skills\
      pbi-semantic-model-builder\
        SKILL.md
      pbi-report-planner\
        SKILL.md
      pbi-dax-measures\
        SKILL.md
      pbi-visual-design\
        SKILL.md
      pbi-data-validation\
        SKILL.md
      pbi-pbip-mcp-operations\
        SKILL.md
```

Cursor project rules provide always-on project guidance. Skills are task-specific and should be invoked when relevant. Keep the skills separate so they can be improved independently.

## How to use

1. Open `F:\cursorpbi` as the Cursor workspace.
2. Keep Power BI Desktop open with the PBIP project loaded.
3. Confirm the Power BI Modeling MCP server is connected.
4. Ask Cursor Agent to use `pbi-semantic-model-builder` to inspect the source files and build or update the semantic model.
5. Ask Cursor Agent to use `pbi-report-planner` to propose a report.
6. Have it use `pbi-dax-measures`, `pbi-visual-design`, and `pbi-data-validation` as appropriate.
7. Use `pbi-pbip-mcp-operations` for safe model/report changes through MCP and PBIP files.

Example prompt:

> Use the pbi-report-planner skill and the project rules. Inspect the existing semantic model and create an AdventureWorks Executive Sales Overview report. Use existing measures where possible. Propose the page layout first, then implement it in PBIR. Validate all visuals and measures against the source data. Do not modify the semantic model unless a required measure is missing. Summarize all changes.

## Important dataset caveat

The supplied sales CSVs have no transaction-level sales amount. `OrderQuantity * ProductPrice` is a list-price-based estimated gross sales measure, not confirmed invoiced revenue. Label it clearly as **Estimated Sales** or **Estimated Gross Sales**. Do not call it actual revenue. Discount, tax, freight, and invoice adjustments are not present in these files.

The sales fact grain is one order line. Count orders with `DISTINCTCOUNT(OrderNumber)`, not row count. Distinct order counts by category, subcategory, country, or occupation are non-additive because one order may contain multiple lines or products.

## Baseline profiling results

- Sales lines: 56,046
- Distinct orders: 25,164
- Units: 84,174
- Estimated gross sales: $24,914,586.82
- Date range: 2015-01-01 to 2017-06-30
- Product price missing after product join: 0
- Customer occupation missing after customer join: 0
- Country missing after territory join: 0
- Duplicate `(OrderNumber, OrderLineItem)` pairs in combined sales: 0

Selected distinct order counts:
- Categories: Accessories 16,983; Bikes 13,929; Clothing 6,976
- Countries: United States 8,700; Australia 6,060; Canada 3,024; United Kingdom 2,771; France 2,315; Germany 2,294
- Subcategories: Tires and Tubes 9,084; Road Bikes 7,099; Helmets 6,034; Mountain Bikes 4,706; Bottles and Cages 4,485; Jerseys 3,113
- Occupations: Professional 7,925; Skilled Manual 5,954; Management 4,379; Clerical 3,972; Manual 2,934

Top customer by estimated gross sales: Maurice Shan, 6 orders, approximately $12,407.95.

Highest weekly estimated gross sales: week starting 2017-06-05, approximately $465,613.93. Define weeks consistently (Monday start) in the model.

These are validation benchmarks for the supplied source files, not guarantees about a filtered report. Validate model relationships, filter context, and currency formatting before treating them as report acceptance tests.
