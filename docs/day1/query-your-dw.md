# Query your warehouse

You've built a data warehouse. Now use it for what it's built for: reporting with SELECT.

Open a new query window in SSMS, connected to `DW_Sales`. Write each query yourself. Every one joins `FACTSale` to one or more dimension tables.

## Your tables

| Table | Columns |
|---|---|
| `FACTSale` | FACT_SK, RowId, DateSold, UnitsSold, Channel_SK, CustomerId, ProductId, Country_SK |
| `dimSalesChannel` | Channel_SK, ChannelName |
| `dimCustomer` | CustomerId, CustomerName |
| `dimProduct` | ProductId, ProductName, stdCost, stdPrice |
| `dimCountry` | Country_SK, CountryName, Region_SK |
| `dimRegion` | Region_SK, RegionName |

## The questions

1. **Units sold by sales channel.** Which channel sells the most units?
2. **Units sold by region.** Region isn't linked to the fact table directly - how do you get there?
3. **The top 5 countries by units sold.** Look closely at the top one. What does it tell you about the data?
4. **Sales value by product.** There's no sales value in the fact table. Work it out as `UnitsSold * stdPrice`. Which product brings in the most?
5. **Check your warehouse.** Does the total of `UnitsSold` in `FACTSale` match the total of `unitsSold` in `StagingSales`?

## Stretch

6. **Units sold by year.** Use `YEAR(DateSold)`.
7. **Profit by sales channel.** Profit per unit is `stdPrice - stdCost`. Is any product sold at a loss?

## Hints

- Start every query `FROM FACTSale f` and add one `JOIN` per dimension you need
- One "by" in the question = one column in `GROUP BY`
- For question 2 you need two joins: `FACTSale` -> `dimCountry` -> `dimRegion`
- `SELECT TOP 5 ... ORDER BY ... DESC` gives the top 5

Share your answers in the chat as you go.
