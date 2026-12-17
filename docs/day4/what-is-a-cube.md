# What Is a Cube?

A **cube** is a summary along several dimensions at once. The totals are already worked out for every combination.

If you have used Tableau, you know the idea. Sales by region, by year, by category: each "by" is a **dimension**. Sales is the **measure** - the number you add up.

---

## A Small Example

Superstore sales, summarised by two dimensions: **region** and **year**.

| Region      | 2014        | 2015        | 2016        | 2017        | **All years**  |
|-------------|------------:|------------:|------------:|------------:|---------------:|
| Central     | 103,838     | 102,874     | 147,429     | 147,098     | **501,240**    |
| East        | 128,680     | 156,332     | 180,686     | 213,083     | **678,781**    |
| South       | 103,846     | 71,360      | 93,610      | 122,906     | **391,722**    |
| West        | 147,883     | 139,966     | 187,480     | 250,128     | **725,458**    |
| **All regions** | **484,248** | **470,533** | **609,206** | **733,215** | **2,297,201** |

*Rounded to whole numbers, so some totals are out by 1.*

The 16 numbers in the middle are the cube. They came from 9,994 order lines. From those 16 numbers you can answer:

- **Sales by region?** Add across each row
- **Sales by year?** Add down each column
- **Total sales?** Add everything

You never have to go back to the order lines.

---

## Why Is It Called a Cube?

Two dimensions make a flat table. Add a third, **category**, and the totals stack up into a cube:

![The warehouse is summarised into a cube of 48 totals, which feeds three reports](what-is-a-cube.svg)

- **Each block is one total.** The dark block is Technology sales in the West in 2017: 95,959
- **The front face is West.** Its 12 blocks add up to 725,458, the West total in the table above. The other regions sit behind it
- **To get a report, add up blocks.** Sales for 2017 is the whole bottom layer

It's only a picture. In BigQuery a cube is a `GROUP BY` query, saved as a view, and **each block is one row**:

```sql
SELECT Region,
       EXTRACT(YEAR FROM Order_Date) AS Year,
       Category,
       ROUND(SUM(Sales), 2) AS Total_Sales
FROM `yourname_dw.SuperstoreStaging`
GROUP BY Region, Year, Category
ORDER BY Region, Year, Category;
```

This returns 48 rows: 4 regions x 4 years x 3 categories. With four or more dimensions you can't draw the cube, but the `GROUP BY` works the same way.

---

## Try It on Cube1

Cube1 has more dimensions: customer, region, state, city, year and quarter. To get a simpler report, pick the dimension you want and add up the rest.

Replace `yourname_dw` with your own dataset name.

**Sales by year** - 4 rows:

```sql
SELECT Year,
       ROUND(SUM(Total_Sales), 2) AS Total_Sales
FROM `yourname_dw.Cube1`
GROUP BY Year
ORDER BY Year;
```

**Sales by state** - the same cube, a different question, 49 rows:

```sql
SELECT State,
       ROUND(SUM(Total_Sales), 2) AS Total_Sales
FROM `yourname_dw.Cube1`
GROUP BY State
ORDER BY Total_Sales DESC;
```

No joins, and no fact table. The cube has already done that work.

??? question "Can Cube1 tell you sales by product category?"
    No. Category isn't one of its dimensions, so that detail has gone. You need a different cube that includes it, and that's what Cube2 is for.

---

## In Short

| Word          | Meaning                                  | Example                     |
|---------------|------------------------------------------|-----------------------------|
| **Dimension** | What you report **by**                   | Region, year, category      |
| **Measure**   | The number you add up                    | Sales, quantity             |
| **Cube**      | Totals for every combination of dimensions | Sales by region and year  |
