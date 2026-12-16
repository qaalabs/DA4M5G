# Lab 3: A Reporting Layer on Your Warehouse

## Learning Objectives

By the end of this lab you will be able to:

- Explain what a reporting layer is and where it sits in a data warehouse
- Create and query views in BigQuery
- Build "cubes" - summary views along several dimensions - on your own warehouse
- Check a cube against the staging table
- Explain the difference between a view and a materialized view

---

## Background

You have built the Superstore warehouse twice: by hand in SQL Server on Tuesday, then in Colab on Wednesday. It now lives in your own BigQuery dataset, `yourname_dw`.

But why build a warehouse at all? The answer is **reporting** - summarising large amounts of data.

A reporting tool (Tableau, Looker Studio, Power BI) should not read the fact table row by row. Instead, the warehouse does the summarising, and the tool reads the summaries. The summaries are the **reporting layer**:

```
Staging              Warehouse                          Reporting layer         Reporting tool
-------------        -------------------------------    ---------------         --------------
SuperstoreStaging -> dimCustomer, dimProduct, dimGeog,  -> Cube0, Cube1,     -> Looker Studio
                     dimShipMode, dimDate,                 Cube2, Cube3          (Friday)
                     FACTOrderItem
```

Some definitions:

| Term | Meaning |
|---|---|
| **Report** | A summary that drops detail - usually a `GROUP BY` |
| **Dimension** | Something the business wants to report by: date, region, product category, customer segment |
| **Cube** | A report along **several** dimensions at once. Just a fancy word for a multi-dimensional summary |
| **View** | A saved query that you can use like a table. Cubes are usually views |

The reporting layer is also the right place for business rules: define "sales" once, in a view, and every report that uses the view agrees.

---

## Setup

You will work in **your own warehouse dataset**, `yourname_dw`, created by Notebook 3 on Wednesday.

1. Open the [BigQuery Console](https://console.cloud.google.com/bigquery?project=ingwane-da4m5)
2. In the Explorer panel, expand the project and check `yourname_dw` has these seven tables: `SuperstoreStaging`, `dimShipMode`, `dimGeog`, `dimProduct`, `dimCustomer`, `dimDate`, `FACTOrderItem`

In every query below, replace `yourname_dw` with your own dataset name.

!!! warning "Missing tables?"
    If your dataset is missing or empty, open Notebook 3 in Colab and run it from the top. It rebuilds and reloads everything.

---

## Part 1: Cube0 - Daily Sales

*Your boss wants a daily sales report: total quantity and total sales for each day.*

Start with a simple `GROUP BY` on the fact table:

```sql
SELECT OrderDate_SK,
       SUM(Qty)   AS Total_Qty,
       SUM(Sales) AS Total_Sales
FROM `yourname_dw.FACTOrderItem`
GROUP BY OrderDate_SK
ORDER BY OrderDate_SK;
```

The dates are surrogate keys, not real dates. Save the query as a view, so you can join it to `dimDate` without repeating it:

```sql
CREATE OR REPLACE VIEW `yourname_dw.DateSales` AS
SELECT OrderDate_SK,
       SUM(Qty)   AS Total_Qty,
       SUM(Sales) AS Total_Sales
FROM `yourname_dw.FACTOrderItem`
GROUP BY OrderDate_SK;
```

!!! info "Turning a query into a view"
    1. Remove the `ORDER BY` - sort when you query the view instead
    2. Put `CREATE OR REPLACE VIEW name AS` in front of the `SELECT`

Refresh the Explorer panel: `DateSales` appears with a different icon from the tables. It stores no data - only the query.

Now join the view to `dimDate` and save **that** as a view too. This is **Cube0**:

```sql
CREATE OR REPLACE VIEW `yourname_dw.Cube0` AS
SELECT s.OrderDate_SK,
       d.DateValue,
       s.Total_Qty,
       s.Total_Sales,
       d.Day, d.Week, d.Month, d.Quarter, d.Year
FROM `yourname_dw.DateSales` s
JOIN `yourname_dw.dimDate`   d ON s.OrderDate_SK = d.Date_SK;
```

```sql
SELECT *
FROM `yourname_dw.Cube0`
ORDER BY DateValue;
```

You should get **1,237** rows - one per day that had orders.

### SELECT A vs SELECT B

Cube0 can now answer a report along **any** date dimension. Yearly sales:

```sql
-- SELECT A: from the reporting layer
SELECT Year,
       SUM(Total_Qty)             AS Yearly_Total_Qty,
       ROUND(SUM(Total_Sales), 2) AS Yearly_Total_Sales
FROM `yourname_dw.Cube0`
GROUP BY Year
ORDER BY Year;
```

The same answer straight from the staging table:

```sql
-- SELECT B: from staging
SELECT EXTRACT(YEAR FROM Order_Date) AS Year,
       SUM(Quantity)                 AS Yearly_Total_Qty,
       ROUND(SUM(Sales), 2)          AS Yearly_Total_Sales
FROM `yourname_dw.SuperstoreStaging`
GROUP BY Year
ORDER BY Year;
```

The results must match.

!!! note "Which is simpler?"
    SELECT B looks shorter. But SELECT A reads a summary that is already one row per day; SELECT B has to read every order line.

    With 9,994 rows you won't notice a difference. With 9,994 **million** rows, SELECT B is the query that costs money and takes minutes (remember Lab 1: BigQuery charges for bytes scanned). That is why reporting tools read cubes, not raw data.

---

## Part 2: Cube1 - Customers, Locations and Quarters

!!! tip "TASK 1"
    Write a query that returns total quantity and total sales, summarised by **customer name, region, state, city and quarter**.

    a) From the **warehouse** (the fact table joined to the dimensions you need). Save it as `Cube1`

    b) From `SuperstoreStaging` **only**

    Compare the two: same number of rows? Same totals?

Use Cube0 as your pattern: join `FACTOrderItem` to `dimCustomer`, `dimGeog` and `dimDate` on their `_SK` columns, then `GROUP BY` the dimension columns. In staging, `EXTRACT(QUARTER FROM Order_Date)` gives the quarter.

??? question "Hint: 4,904 rows or 4,983?"
    If you follow the spec word for word you get **4,904** rows. Two things are being merged that shouldn't be:

    - **Quarter 1 of 2014 and quarter 1 of 2015** are both just "quarter 1". Group by `Year` as well as `Quarter`
    - **Two different customers with the same name** become one. Group by `Customer_SK` as well as `CustomerName` (in staging, by `Customer_ID`)

    With both fixes you get **4,983** rows from both the warehouse and staging.

??? success "Solution"
    ```sql
    -- 1a: from the warehouse, saved as Cube1
    CREATE OR REPLACE VIEW `yourname_dw.Cube1` AS
    SELECT c.Customer_SK, c.CustomerName,
           g.Region, g.State, g.City,
           d.Year, d.Quarter,
           SUM(f.Qty)   AS Total_Qty,
           SUM(f.Sales) AS Total_Sales
    FROM `yourname_dw.FACTOrderItem` f
    JOIN `yourname_dw.dimCustomer` c ON f.Customer_SK  = c.Customer_SK
    JOIN `yourname_dw.dimGeog`     g ON f.Geog_SK      = g.Geog_SK
    JOIN `yourname_dw.dimDate`     d ON f.OrderDate_SK = d.Date_SK
    GROUP BY c.Customer_SK, c.CustomerName, g.Region, g.State, g.City, d.Year, d.Quarter;

    -- 1b: from staging only
    SELECT Customer_ID, Customer_Name,
           Region, State, City,
           EXTRACT(YEAR FROM Order_Date)    AS Year,
           EXTRACT(QUARTER FROM Order_Date) AS Quarter,
           SUM(Quantity) AS Total_Qty,
           SUM(Sales)    AS Total_Sales
    FROM `yourname_dw.SuperstoreStaging`
    GROUP BY Customer_ID, Customer_Name, Region, State, City, Year, Quarter;

    -- Compare the totals
    SELECT SUM(Total_Qty), ROUND(SUM(Total_Sales), 2) FROM `yourname_dw.Cube1`;
    SELECT SUM(Quantity),  ROUND(SUM(Sales), 2)       FROM `yourname_dw.SuperstoreStaging`;
    ```

---

## Part 3: Cube2 - Weeks, Categories, Segments and Regions

!!! tip "TASK 2"
    Write a query that returns total quantity and total sales, summarised by **week, product category, customer segment and region**.

    a) From the **warehouse**. Save it as `Cube2`

    b) From `SuperstoreStaging` **only**

    You should get **3,856** rows. (Week again needs the year with it.)

In staging, `EXTRACT(WEEK FROM Order_Date)` gives a week number.

??? question "Hint: the counts match, but do the weeks?"
    Both versions give 3,856 rows. Now compare week numbers for the same dates, for example 2014:

    ```sql
    SELECT DateValue, Week AS dimDate_week, EXTRACT(WEEK FROM DateValue) AS bigquery_week
    FROM `yourname_dw.dimDate`
    WHERE Year = 2014
    ORDER BY DateValue
    LIMIT 10;
    ```

    `dimDate` numbers weeks as SQL Server does on Tuesday: week 1 starts on 1 January. BigQuery's `EXTRACT(WEEK)` calls the days before the first Sunday **week 0**. So for most years every week number is out by one.

    Neither is wrong - but a report built on one and a report built on the other would disagree. This is one reason warehouses have a `dimDate` table: the business's definition of a week is decided **once**, and every report uses it.

??? success "Solution"
    ```sql
    -- 2a: from the warehouse, saved as Cube2
    CREATE OR REPLACE VIEW `yourname_dw.Cube2` AS
    SELECT d.Year, d.Week,
           p.ProductCategory,
           c.CustomerSegment,
           g.Region,
           SUM(f.Qty)   AS Total_Qty,
           SUM(f.Sales) AS Total_Sales
    FROM `yourname_dw.FACTOrderItem` f
    JOIN `yourname_dw.dimDate`     d ON f.OrderDate_SK = d.Date_SK
    JOIN `yourname_dw.dimProduct`  p ON f.Product_SK   = p.Product_SK
    JOIN `yourname_dw.dimCustomer` c ON f.Customer_SK  = c.Customer_SK
    JOIN `yourname_dw.dimGeog`     g ON f.Geog_SK      = g.Geog_SK
    GROUP BY d.Year, d.Week, p.ProductCategory, c.CustomerSegment, g.Region;

    -- 2b: from staging only
    SELECT EXTRACT(YEAR FROM Order_Date) AS Year,
           EXTRACT(WEEK FROM Order_Date) AS Week,
           Category, Segment, Region,
           SUM(Quantity) AS Total_Qty,
           SUM(Sales)    AS Total_Sales
    FROM `yourname_dw.SuperstoreStaging`
    GROUP BY Year, Week, Category, Segment, Region;
    ```

---

## Part 4: Cube3 - Built From Another Cube

!!! tip "TASK 3"
    Write a query that returns total quantity and total sales, summarised by **product category and year**. You should get **12** rows (3 categories x 4 years).

    a) From the **warehouse**

    b) From `SuperstoreStaging` **only**

    c) From **an existing cube** only - which cube already has both year and product category? Save this one as `Cube3`

    All three must give the same numbers.

??? success "Solution"
    ```sql
    -- 3a: from the warehouse
    SELECT p.ProductCategory, d.Year,
           SUM(f.Qty)   AS Total_Qty,
           SUM(f.Sales) AS Total_Sales
    FROM `yourname_dw.FACTOrderItem` f
    JOIN `yourname_dw.dimProduct` p ON f.Product_SK   = p.Product_SK
    JOIN `yourname_dw.dimDate`    d ON f.OrderDate_SK = d.Date_SK
    GROUP BY p.ProductCategory, d.Year
    ORDER BY p.ProductCategory, d.Year;

    -- 3b: from staging
    SELECT Category, EXTRACT(YEAR FROM Order_Date) AS Year,
           SUM(Quantity) AS Total_Qty,
           SUM(Sales)    AS Total_Sales
    FROM `yourname_dw.SuperstoreStaging`
    GROUP BY Category, Year
    ORDER BY Category, Year;

    -- 3c: from Cube2, saved as Cube3
    CREATE OR REPLACE VIEW `yourname_dw.Cube3` AS
    SELECT ProductCategory, Year,
           SUM(Total_Qty)   AS Total_Qty,
           SUM(Total_Sales) AS Total_Sales
    FROM `yourname_dw.Cube2`
    GROUP BY ProductCategory, Year;
    ```

    Cube3 is a summary of a summary: Cube2 has already done the joins and most of the adding up. A reporting layer is often built this way - cubes on top of cubes.

!!! warning "Keep your cubes"
    `Cube1`, `Cube2` and `Cube3` are used again on Friday, when you test your warehouse and build reports on it. Don't delete them.

---

## Part 5: Materialized Views

A view stores no data: every time someone queries `Cube2`, BigQuery runs the joins and the `GROUP BY` again. On a small warehouse that doesn't matter. On a big one, a popular dashboard could run the same expensive query thousands of times a day.

A **materialized view** stores the result. Queries read the stored summary, and BigQuery keeps it up to date as the underlying table changes.

|                    | View                          | Materialized view                                   |
|--------------------|-------------------------------|-----------------------------------------------------|
| Stores data?       | No - runs the query each time | Yes - stores the result                             |
| Always up to date? | Yes                           | Refreshed automatically, so can lag slightly        |
| Cost when queried  | Scans the underlying tables   | Scans the stored result (much less)                 |
| Supports all SQL?  | Yes                           | No - only some joins and aggregate functions        |

To see the difference you need a big table, so this part goes back to `order_items_baseline` from Lab 2, in your `yourname_bq` dataset.

First, run the daily revenue query against the table and note the **bytes processed**:

```sql
SELECT DATE(created_at) AS order_date,
       COUNT(*)         AS item_count,
       SUM(sale_price)  AS total_revenue
FROM `yourname_bq.order_items_baseline`
GROUP BY order_date;
```

Now store the same query as a materialized view:

```sql
CREATE MATERIALIZED VIEW IF NOT EXISTS `yourname_bq.mv_daily_revenue`
OPTIONS (enable_refresh = true, refresh_interval_minutes = 60)
AS
SELECT DATE(created_at) AS order_date,
       COUNT(*)         AS item_count,
       SUM(sale_price)  AS total_revenue
FROM `yourname_bq.order_items_baseline`
GROUP BY order_date;
```

!!! note "The first build can take a minute or two. That is normal."

Query the materialized view and compare the bytes processed with the first query:

```sql
SELECT order_date, item_count, total_revenue
FROM `yourname_bq.mv_daily_revenue`
WHERE order_date >= '2023-01-01'
ORDER BY order_date DESC;
```

The materialized view holds one row per day instead of one row per order item, so it scans far less.

Check when it was last refreshed:

```sql
SELECT table_name, last_refresh_time
FROM `yourname_bq`.INFORMATION_SCHEMA.MATERIALIZED_VIEWS;
```

!!! info "View or materialized view?"
    - **View:** the data is small, the logic changes often, or it must always be exactly up to date
    - **Materialized view:** the data is big, the same summary is read again and again, and being a few minutes behind is acceptable

---

## Summary

| Concept | Key point |
|---|---|
| Reporting layer | Summaries between the warehouse and the reporting tool - the tool reads cubes, not the fact table |
| Cube | A view summarising measures along several dimensions |
| Building cubes | Fact table + dimension joins + `GROUP BY`; or a smaller cube from a bigger one |
| Checking cubes | The same report from staging must give the same totals |
| dimDate | Defines weeks, quarters and years once, so every report agrees |
| Materialized view | Stores a summary - cheaper to read, refreshed automatically, limited SQL |

---

## Stretch Tasks

1. **Business rules in a view:** create a view `CubeProfit` that adds a `Profit_Margin_Pct` column (`SUM(Profit) / SUM(Sales) * 100`) by product category and year. Which category has the lowest margin? Use `SAFE_DIVIDE` - why might that matter?

2. **Automatic rewriting:** run the daily revenue query against `order_items_baseline` again (not against the materialized view). Look at the **Execution details** tab. BigQuery can answer a query from a materialized view automatically, even when you didn't name it. Did it here?

3. **A materialized cube:** try creating `Cube2` as a materialized view in `yourname_dw`. Does BigQuery accept it? If not, read the error - what does it say isn't supported?

---

*Next up - Lab 4: BigQuery ML*
