# Query your star

You've built a star schema. Now use it for what it's built for: reporting with SELECT.

Open a new query window in SSMS, connected to `DW_Superstore_Manual`. Write each query yourself. Every one starts from `FACTOrderItem` and joins the dimension tables it needs.

## Your tables

| Table | Columns |
|---|---|
| `FACTOrderItem` | Fact_SK, Row_Id, Order_Id, Customer_SK, Product_SK, ShipMode_SK, Geog_SK, OrderDate_SK, ShipDate, Sales, Qty, Discount, Profit |
| `dimCustomer` | Customer_SK, CustomerId, CustomerName, CustomerSegment |
| `dimProduct` | Product_SK, ProductId, ProductName, ProductCategory, ProductSubCategory |
| `dimShipMode` | ShipMode_SK, ShipMode |
| `dimGeog` | Geog_SK, Country, Region, State, City, PostalCode |
| `dimDate` | Date_SK, DateValue, Day, Week, Month, Quarter, Year |

`FACTOrderItem` links to `dimDate` through `OrderDate_SK = Date_SK`.

## The questions

1. **Sales by region.** Which region sells the most?
2. **Profit by year.** Is the business growing?
3. **Sales by month in 2017.** Which month is the busiest?
4. **The top 5 products by sales.**
5. **Profit by customer segment.** Which segment makes the most profit?

## Stretch

6. **Loss-makers.** Which product sub-categories lose money overall?
7. **Profit by region and quarter.** Which region has the most quarters where it lost money?

## Hints

- Start every query `FROM FACTOrderItem f` and add one `JOIN` per dimension you need
- One "by" in the question = one column in `GROUP BY`
- Questions 2 and 3 need no date functions: `dimDate` already has `Year` and `Month` columns
- `SELECT TOP 5 ... ORDER BY ... DESC` gives the top 5
- Use `ROUND(SUM(f.Sales), 0)` to make the totals readable

Share your answers in the chat as you go.
