---
name: pbi-dax-measures
description: Create, review, format, and document DAX measures for the Power BI semantic model.
---

# DAX measures skill

## Before writing DAX
- Inspect exact table and column names in the model.
- Confirm the sales fact table name. In examples below, replace `'Sales'` with the actual combined fact table name.
- Confirm the product relationship allows ProductPrice to filter to each sales line.
- Reuse existing measures and avoid duplicates.
- Create measures with descriptions and format strings.

## Core measure patterns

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

```DAX
Average Units per Order =
DIVIDE ( [Units Sold], [Total Orders] )
```

```DAX
Total Returns =
SUM ( 'Returns'[ReturnQuantity] )
```

## Time measures
Use a proper Calendar table related to Sales[OrderDate], and verify the date relationship is active.

```DAX
Estimated Sales Previous Year =
CALCULATE (
    [Estimated Gross Sales],
    DATEADD ( 'Calendar'[Date], -1, YEAR )
)
```

```DAX
Estimated Sales YoY % =
DIVIDE (
    [Estimated Gross Sales] - [Estimated Sales Previous Year],
    [Estimated Sales Previous Year]
)
```

For weekly analysis, create a Monday-start week column in the Calendar dimension:

```DAX
Week Start =
'Calendar'[Date] - WEEKDAY ( 'Calendar'[Date], 2 ) + 1
```

Then use Calendar[Week Start] on the axis and [Estimated Gross Sales] as the value. Prefer a date-typed week start field over text week labels.

## Customer measures
```DAX
Customers =
DISTINCTCOUNT ( 'Sales'[CustomerKey] )
```

```DAX
Estimated Sales per Customer =
DIVIDE ( [Estimated Gross Sales], [Customers] )
```

A top customer visual should use customer name from the Customers dimension and [Estimated Gross Sales] as the value, sorted descending. Use a visual Top N filter, not a hard-coded customer list.

## Measure documentation
For each measure, include:
- Business definition
- Grain and aggregation
- Caveats
- Format string (currency, integer, percentage)
- Whether it is additive or non-additive

## DAX safety
- Do not use COUNTROWS(Sales) as order count.
- Do not calculate estimated gross sales as SUM(ProductPrice) or SUMX over Products.
- Do not use RELATED unless the relationship exists and is correctly directed.
- Do not create a revenue/profit measure unsupported by source columns.
- Use DIVIDE for potentially zero denominators.
- Check blank and zero behaviour.
- Test measures under date, country, category, and occupation filters.
