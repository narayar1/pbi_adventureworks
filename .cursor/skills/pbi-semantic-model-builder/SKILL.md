---
name: pbi-semantic-model-builder
description: Inspect source CSV or Excel files, profile schemas and data, then build or update a Power BI star-schema semantic model using the connected Power BI Modeling MCP server.
---

# Power BI semantic model builder

## Purpose

Use this skill to discover source files, profile their contents, and build a governed Power BI semantic model in the currently open Power BI Desktop PBIP project.

This skill replaces ad hoc prompts for source inspection, Power Query ingestion, relationships, and initial DAX measure creation.

## Preconditions and safety

1. Confirm the user has opened the intended `.pbip` project in Power BI Desktop.
2. Confirm the Cursor workspace is the intended project folder.
3. Confirm the Power BI Modeling MCP server is connected.
4. Inspect the available MCP tools and their exact schemas before calling them. Never invent tool names or arguments.
5. Check `git status` and the current project files. If there are uncommitted changes, preserve them; do not reset, clean, overwrite, or discard them.
6. Ask for confirmation before destructive changes, replacing existing partitions, deleting model objects, or changing existing relationships.
7. Do not save or publish the PBIP project unless the user explicitly asks. Make changes in the open model and tell the user to save in Power BI Desktop.
8. If the model already contains objects, inspect and reuse them. Do not recreate tables, relationships, or measures unnecessarily.

## Phase 1 — Discover source files

1. Inspect the configured data folder. Default: `F:\cursorpbi\data\`.
2. Discover `.csv`, `.xlsx`, and `.xls` files. Do not assume all files are Excel workbooks.
3. For CSV files:
   - identify delimiter and encoding
   - read headers and a representative sample
   - infer data types from values, not just column names
   - profile row count, null count, distinct count, min/max for dates and numeric columns where practical
4. For Excel files:
   - list workbook sheet names
   - inspect headers, sample rows, and inferred types for each relevant sheet
5. Record source path, file name, sheet/table name, row count, column names, inferred types, and potential keys.
6. Detect duplicate candidate keys, null keys, inconsistent column names, and date parsing issues.
7. Do not silently change source files. If cleanup is required, propose it separately.

## Phase 2 — Understand the business model

1. Identify candidate fact and dimension tables from data profiling.
2. Determine the grain of each fact table explicitly. For sales, establish whether a row represents an order, order line, invoice line, or another entity.
3. Identify primary keys, foreign keys, natural keys, and likely relationship paths.
4. Identify role-playing dates, bridge tables, and any many-to-many relationships.
5. Produce a proposed star schema before making structural changes.
6. Check that dimension keys are unique and that fact foreign keys resolve to dimensions.
7. Do not infer business definitions solely from column names. Flag uncertain semantics.

## Phase 3 — Inspect the existing Power BI model

Using the connected Power BI Modeling MCP server:

1. Read the existing tables, columns, partitions, relationships, measures, hierarchies, calculation groups, and model properties where supported.
2. Compare the existing model to the proposed source model.
3. Identify missing, incorrect, or duplicate objects.
4. Preserve existing objects and naming conventions unless a change is required and approved.
5. Report planned changes before executing material or destructive modifications.

## Phase 4 — Create or update Power Query partitions

1. Use the MCP server's supported model operations and exact tool schemas.
2. Create Power Query M partitions for the discovered source files.
3. Use stable, parameterized paths where supported; avoid hard-coded machine-specific paths when a parameter or project-relative path is practical.
4. For multiple yearly or monthly fact files with identical schemas, append them into one logical fact table rather than creating disconnected fact tables, unless the model requirements justify separate facts.
5. Apply explicit and appropriate data types.
6. Use descriptive table and column names while preserving source lineage.
7. Avoid unnecessary transformations, duplicated queries, and loading staging queries into the model.
8. Ensure date columns are typed as Date or DateTime appropriately.
9. Do not invent columns or source values.
10. After each major ingestion operation, inspect the resulting table and row counts.

## Phase 5 — Build relationships and star schema

1. Create dimension-to-fact relationships using verified keys.
2. Default to one-to-many cardinality, with the dimension on the one side.
3. Default to single-direction filtering from dimensions to facts.
4. Avoid bidirectional and many-to-many relationships unless justified by the data and documented.
5. Verify key uniqueness and referential coverage before creating relationships.
6. Configure the primary date relationship to the relevant fact date, typically OrderDate for sales.
7. For additional date roles such as ShipDate or ReturnDate, use inactive relationships or separate role-playing date dimensions according to the use case and model design.
8. Mark the canonical Calendar table as the date table when supported and when its date column is unique, continuous, and has no blanks.
9. Hide technical keys from report view when appropriate, but do not hide fields needed for analysis or troubleshooting.
10. Validate the relationship graph after creation.

## Phase 6 — Create core DAX measures

1. Inspect existing measures and reuse them where possible.
2. Create explicit measures for important business calculations; avoid implicit aggregations.
3. Add a description and appropriate format string to every new measure.
4. Use clear naming conventions and display folders where supported.
5. Use `DIVIDE` for division and handle blank/zero cases deliberately.
6. Validate measure definitions against the actual model columns and relationships.
7. Do not create measures for unsupported metrics.

For a sales model with the corresponding columns and relationships, consider these patterns. Replace example table and column names with the exact names discovered in the model.

```DAX
Total Orders =
DISTINCTCOUNT ( 'Sales'[OrderNumber] )
```

```DAX
Sales Lines =
COUNTROWS ( 'Sales' )
```

```DAX
Units Sold =
SUM ( 'Sales'[OrderQuantity] )
```

```DAX
Estimated Gross Sales =
SUMX (
    'Sales',
    'Sales'[OrderQuantity] * RELATED ( 'Products'[ProductPrice] )
)
```

```DAX
Average Order Value =
DIVIDE ( [Estimated Gross Sales], [Total Orders] )
```

Do not label a list-price calculation as actual revenue. If the source does not contain transaction sales amount, discounts, tax, freight, or adjustments, document the limitations and use a name such as `Estimated Gross Sales`.

## Phase 7 — Validate the model

Run and report these checks where tools and source access permit:

- Source row counts versus loaded table row counts.
- Data types and date ranges.
- Dimension key uniqueness.
- Null or blank primary and foreign keys.
- Unmatched fact foreign keys.
- Duplicate fact grain keys.
- Relationship cardinality and direction.
- Date table continuity and active date relationship.
- Measure results against independent source calculations.
- Refresh or query errors.

For the supplied AdventureWorks data, use `README.md` and `pbi-data-validation` skill for baseline benchmarks. Do not force the model to match a benchmark by changing data or filters without identifying the cause.

## Phase 8 — Completion report

At the end, provide:

1. Files and sheets/tables discovered, with row counts.
2. Data profiling findings and issues.
3. Fact-table grain and proposed/implemented star schema.
4. Tables and partitions created or reused.
5. Relationships created or reused, including cardinality and direction.
6. Measures created or reused, including definitions and formats.
7. Validation checks performed and results.
8. Any assumptions, unresolved issues, or unsupported metrics.
9. Whether the model has unsaved changes.

Clearly distinguish:
- created
- updated
- reused
- skipped
- failed

Do not claim that the PBIP project is saved. Remind the user to save in Power BI Desktop when the model changes are complete.

## Suggested invocation

In Cursor Agent, invoke this skill by name:

> Use the `pbi-semantic-model-builder` skill to inspect the data folder, assess the current open Power BI model, and build or update the semantic model following the skill. Preserve existing work, show me the proposed changes before destructive operations, validate the result, and do not save the PBIP project until I review it.
