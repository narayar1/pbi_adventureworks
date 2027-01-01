---
name: pbi-data-validation
description: Validate Power BI model relationships, DAX results, report visuals, and source-to-report reconciliation.
---

# Power BI data validation skill

## Validation sequence
1. Confirm source row counts and combined sales fact row count.
2. Check primary-key uniqueness in dimensions.
3. Check fact foreign-key coverage for ProductKey, CustomerKey, TerritoryKey, and ProductSubcategoryKey path.
4. Check date coverage and active OrderDate relationship.
5. Check duplicate sales line keys (OrderNumber + OrderLineItem).
6. Reconcile core measures with source-level calculations.
7. Test filters and interactions.
8. Check sort order, Top N behaviour, blank handling, and currency formats.
9. Record failures and do not silently patch source data.

## Source benchmarks for the supplied files
Unfiltered across 2015–2017:
- Sales rows: 56,046
- Distinct OrderNumber: 25,164
- Sum OrderQuantity: 84,174
- Sum of OrderQuantity * ProductPrice: 24,914,586.8193
- OrderDate min/max: 2015-01-01 / 2017-06-30
- Missing product price after ProductKey join: 0
- Missing occupation after CustomerKey join: 0
- Missing country after TerritoryKey join: 0
- Duplicate (OrderNumber, OrderLineItem): 0

Distinct order counts by category:
- Accessories: 16,983
- Bikes: 13,929
- Clothing: 6,976

Distinct order counts by country:
- United States: 8,700
- Australia: 6,060
- Canada: 3,024
- United Kingdom: 2,771
- France: 2,315
- Germany: 2,294

Distinct order counts by occupation:
- Professional: 7,925
- Skilled Manual: 5,954
- Management: 4,379
- Clerical: 3,972
- Manual: 2,934

Top subcategories by distinct orders:
- Tires and Tubes: 9,084
- Road Bikes: 7,099
- Helmets: 6,034
- Mountain Bikes: 4,706
- Bottles and Cages: 4,485
- Jerseys: 3,113

Top customer by estimated gross sales:
- Maurice Shan: 6 orders; estimated gross sales 12,407.95

Highest weekly estimated gross sales:
- Week starting 2017-06-05: 465,613.93 (Monday-start week)

## Important interpretation checks
- Category/subcategory/country/occupation order counts overlap. Do not expect grouped distinct orders to sum to grand total.
- Estimated gross sales is based on list price and is not invoiced revenue.
- Confirm currency is USD or clearly label as source currency assumption; do not silently convert.
- The returns table is separate. Do not assume its date relationship or denominator is correct without inspecting the model.
- If report results differ from benchmarks, investigate filters, relationship paths, duplicate joins, data types, and measure logic before changing anything.
