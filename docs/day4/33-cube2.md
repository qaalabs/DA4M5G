# Lab 3.3: Cube2

You need your warehouse in `yourname_dw` and Cube1 from **Lab 3.2**.

In every query, replace `yourname_dw` with your own dataset name.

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

## Stop here

Post the row count for your Cube2 in the chat. Leave the week hint closed until we've talked about it.

