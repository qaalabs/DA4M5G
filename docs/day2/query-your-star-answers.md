# Query your star - answers (trainer)

Learner page: `docs/day2/query-your-star.md`. All answers checked against `Superstore.csv` (9,994 rows), rounded to whole dollars. They hold only if the learner's fact table has 9,994 rows: a learner who fell into the Step 5 trap (10,372) gets totals that are too high.

## 1. Sales by region

```sql
SELECT g.Region, ROUND(SUM(f.Sales), 0) AS Sales
FROM FACTOrderItem f
JOIN dimGeog g ON f.Geog_SK = g.Geog_SK
GROUP BY g.Region
ORDER BY Sales DESC
```

West 725,458 / East 678,781 / Central 501,240 / South 391,722

## 2. Profit by year

```sql
SELECT d.[Year], ROUND(SUM(f.Profit), 0) AS Profit
FROM FACTOrderItem f
JOIN dimDate d ON f.OrderDate_SK = d.Date_SK
GROUP BY d.[Year]
ORDER BY d.[Year]
```

2014 49,544 / 2015 61,619 / 2016 81,795 / 2017 93,439. Growing every year.

The point: no `YEAR(...)` function. On Monday, question 6 needed `YEAR(DateSold)`; today the date dimension already holds the year.

## 3. Sales by month in 2017

```sql
SELECT d.[Month], ROUND(SUM(f.Sales), 0) AS Sales
FROM FACTOrderItem f
JOIN dimDate d ON f.OrderDate_SK = d.Date_SK
WHERE d.[Year] = 2017
GROUP BY d.[Month]
ORDER BY d.[Month]
```

| Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 43,971 | 20,301 | 58,872 | 36,522 | 44,261 | 52,982 | 45,264 | 63,121 | 87,867 | 77,777 | **118,448** | 83,829 |

November is the busiest; February the quietest.

## 4. Top 5 products by sales

```sql
SELECT TOP 5 p.ProductName, ROUND(SUM(f.Sales), 0) AS Sales
FROM FACTOrderItem f
JOIN dimProduct p ON f.Product_SK = p.Product_SK
GROUP BY p.ProductName
ORDER BY Sales DESC
```

1. Canon imageCLASS 2200 Advanced Copier - 61,600
2. Fellowes PB500 Electric Punch Plastic Comb Binding Machine with Manual Bind - 27,453
3. Cisco TelePresence System EX90 Videoconferencing Unit - 22,638
4. HON 5400 Series Task Chairs for Big and Tall - 21,871
5. GBC DocuBind TL300 Electric Binding System - 19,823

## 5. Profit by customer segment

```sql
SELECT c.CustomerSegment, ROUND(SUM(f.Profit), 0) AS Profit
FROM FACTOrderItem f
JOIN dimCustomer c ON f.Customer_SK = c.Customer_SK
GROUP BY c.CustomerSegment
ORDER BY Profit DESC
```

Consumer 134,119 / Corporate 91,979 / Home Office 60,299

One join, because Segment sits in dimCustomer. This is the denormalising decision from the Step 2 solution paying off: in 3NF it would be two joins.

## 6. Stretch: loss-making sub-categories

```sql
SELECT p.ProductSubCategory, ROUND(SUM(f.Profit), 0) AS Profit
FROM FACTOrderItem f
JOIN dimProduct p ON f.Product_SK = p.Product_SK
GROUP BY p.ProductSubCategory
HAVING SUM(f.Profit) < 0
ORDER BY Profit
```

Tables -17,725 / Bookcases -3,473 / Supplies -1,189

## 7. Stretch: profit by region and quarter

```sql
SELECT g.Region, d.[Year], d.[Quarter], ROUND(SUM(f.Profit), 0) AS Profit
FROM FACTOrderItem f
JOIN dimGeog g ON f.Geog_SK = g.Geog_SK
JOIN dimDate d ON f.OrderDate_SK = d.Date_SK
GROUP BY g.Region, d.[Year], d.[Quarter]
ORDER BY g.Region, d.[Year], d.[Quarter]
```

Seven quarters lose money. **Central** has the most, four: 2014 Q3 (-2,004), 2015 Q1 (-220), 2016 Q1 (-275), 2017 Q4 (-2,159). The others: East 2014 Q1 (-786), South 2015 Q4 (-995) and 2017 Q4 (-1,541). Add `HAVING SUM(f.Profit) < 0` to list only those.

Two dimensions at once is the shape of Thursday's cubes.
