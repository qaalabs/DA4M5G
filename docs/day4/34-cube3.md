# Lab 3.4: Cube3

You need Cube2 from **Lab 3.3** - Cube3 is built from it.

In every query, replace `yourname_dw` with your own dataset name.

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

## Stop here

Check your Explorer: `Cube1`, `Cube2` and `Cube3` are all in `yourname_dw`. Post a tick or a cross in the chat.

