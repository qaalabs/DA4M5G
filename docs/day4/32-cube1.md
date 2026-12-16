# Lab 3.2: Cube1

You need your warehouse in `yourname_dw` and Cube0 from **Lab 3.1**. Use Cube0 as your pattern.

In every query, replace `yourname_dw` with your own dataset name.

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

## Stop here

Post the row count for your Cube1 **and** for your staging query in the chat. Leave the hint closed until we've talked about the counts.

