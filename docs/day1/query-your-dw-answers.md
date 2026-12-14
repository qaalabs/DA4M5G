# Query your warehouse - answers (trainer)

Learner page: `docs/day1/query-your-dw.md`. All answers checked against `Sales.txt` (744 rows, 80,684 units).

## 1. Units by sales channel

```sql
SELECT c.ChannelName, SUM(f.UnitsSold) AS Units
FROM FACTSale f
JOIN dimSalesChannel c ON f.Channel_SK = c.Channel_SK
GROUP BY c.ChannelName
ORDER BY Units DESC
```

Online 39,320 / Retail 31,484 / Direct 9,880

## 2. Units by region

```sql
SELECT r.RegionName, SUM(f.UnitsSold) AS Units
FROM FACTSale f
JOIN dimCountry co ON f.Country_SK = co.Country_SK
JOIN dimRegion  r  ON co.Region_SK = r.Region_SK
GROUP BY r.RegionName
ORDER BY Units DESC
```

Unknown 26,919 / Europe 14,891 / Sub-Saharan Africa 12,543 / Middle East and North Africa 8,646 / Asia 6,834 / Central America and the Caribbean 5,801 / Australia and Oceania 4,734 / North America 316

The two joins are the snowflake in action: region is only reachable through country.

## 3. Top 5 countries

```sql
SELECT TOP 5 co.CountryName, SUM(f.UnitsSold) AS Units
FROM FACTSale f
JOIN dimCountry co ON f.Country_SK = co.Country_SK
GROUP BY co.CountryName
ORDER BY Units DESC
```

Unknown 26,919 / Denmark 1,176 / Bosnia and Herzegovina 1,086 / Pakistan 861 / Panama 853

The point to land: a third of all units (26,919 of 80,684) have no known location. The warehouse faithfully reports what the source gave it. Data quality comes back on Friday.

## 4. Sales value by product

```sql
SELECT p.ProductName, SUM(f.UnitsSold * p.stdPrice) AS SalesValue
FROM FACTSale f
JOIN dimProduct p ON f.ProductId = p.ProductId
GROUP BY p.ProductName
ORDER BY SalesValue DESC
```

| Product | Sales value |
|---|---|
| Super Soft Bulk - 2 Litres | 107,575.50 |
| Super Soft - 1 Litre | 77,762.16 |
| Super Soft - 500ml | 65,852.79 |
| Pure Soft Detergent - 500ml | 45,818.50 |
| Pure Soft Detergent - 250ml | 42,291.00 |
| Pure Soft Detergent - 100ml | 39,387.00 |
| Super Soft - 250ml | 39,217.50 |
| Pure Soft Detergent - 200ml | 35,215.74 |
| Super Soft - Product Sample | 0.00 |

Total 453,120.19. Talking point: the price lives in the product dimension, the units in the fact table - the report needs both.

## 5. Check the warehouse

```sql
SELECT (SELECT SUM(UnitsSold) FROM FACTSale)    AS FactUnits,
       (SELECT SUM(unitsSold) FROM StagingSales) AS StagingUnits
```

Both 80,684. This is a first taste of Friday's testing: the warehouse must agree with its source.

## 6. Stretch: units by year

```sql
SELECT YEAR(f.DateSold) AS SalesYear, SUM(f.UnitsSold) AS Units
FROM FACTSale f
GROUP BY YEAR(f.DateSold)
ORDER BY SalesYear
```

2011: 30,868 / 2012: 49,816. No join needed, because the date sits in the fact table. Tomorrow it moves to its own dimension, dimDate.

## 7. Stretch: profit by channel

```sql
SELECT c.ChannelName, SUM(f.UnitsSold * (p.stdPrice - p.stdCost)) AS Profit
FROM FACTSale f
JOIN dimSalesChannel c ON f.Channel_SK = c.Channel_SK
JOIN dimProduct      p ON f.ProductId  = p.ProductId
GROUP BY c.ChannelName
ORDER BY Profit DESC
```

Online 105,579.23 / Retail 84,275.55 / Direct 23,917.11

Loss: Super Soft - Product Sample has price 0.00 and cost 0.30, so every sample loses money - which is what a free sample is.
