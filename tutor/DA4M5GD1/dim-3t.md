## 1.8 - Step 2 solution: Product and Country

**File: Day 1 - Building simple DW/Step 2 - Create and populate dim tables.txt** (Product, Country)

- Product: why not `unitsSold`? It belongs to the sale, not the product. That question is how you decide what goes in a dim table
- `stdCost` and `stdPrice` move from FLOAT to `DECIMAL(5,2)` - money as exact decimals (this comes back on Friday)
- `INSERT INTO Product SELECT ...` without a column list works but is bad practice - say so
- Country: `Region_SK` is a **foreign key** to Region. Populate with `SELECT DISTINCT s.Country, r.Region_SK FROM StagingSales s JOIN Region r ON s.Region = r.RegionName`
- Country -> Region is a second level of dimension: this is what makes Monday's schema a snowflake
- Final check: the UNION ALL query at the end compares actual and expected counts in one result. 3 / 8 / 744 / 9 / 150
