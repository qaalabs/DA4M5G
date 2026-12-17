# Lab 3.2 (continued): Save and Use Cube1

You need your Cube1 query from **Lab 3.2**.

In every query, replace `yourname_dw` with your own dataset name.

---

## Save Cube1

1. Check your warehouse query returns **4,983** rows. If not, open the hint in Lab 3.2
2. Save it as a view called `Cube1`. The solution in Lab 3.2 has the full query if you need it

---

## Check It Against Staging

```sql
SELECT SUM(Total_Qty), ROUND(SUM(Total_Sales), 2) FROM `yourname_dw.Cube1`;
SELECT SUM(Quantity),  ROUND(SUM(Sales), 2)       FROM `yourname_dw.SuperstoreStaging`;
```

Both queries should give the same quantity and the same sales.

---

## Get Reports from Cube1

Cube1 has several dimensions: customer, region, state, city, year and quarter. To get a simpler report, pick the dimension you want and add up the rest.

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

## Stop here

Keep `Cube1` in your dataset: you test it on Friday. Next: **Lab 3.3: Cube2**.
