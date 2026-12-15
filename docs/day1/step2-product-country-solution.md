# Step 2 solution: Product and Country (trainer)

**File:** `Day 1 - Building simple DW/solutions/Solution ~ Step 2 - Create and populate dim tables.txt` (Product, Country)

## Product

- Keeps `productId` as the key
- Why not `unitsSold`? It belongs to the sale, not the product. That question is how you decide what goes in a dim table
- `stdCost` and `stdPrice` move from FLOAT to `DECIMAL(5,2)` - money as exact decimals (this comes back on Friday)
- `INSERT INTO Product SELECT ...` without a column list works but is bad practice

## Country

`Region_SK` is a **foreign key** to Region, so populating it needs a join:

```sql
SELECT DISTINCT s.Country, r.Region_SK
FROM StagingSales s
JOIN Region r ON s.Region = r.RegionName
```

Country -> Region is a second level of dimension. This is what makes Monday's schema a snowflake.

## Final check

The UNION ALL query at the end compares actual and expected counts in one result:

| SalesChannel | Region | Customer | Product | Country |
|---|---|---|---|---|
| 3 | 8 | 744 | 9 | 150 |
