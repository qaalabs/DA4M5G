# MegaCube

## Learning Objectives

By the end of this page you will be able to:

- Explain why a reporting tool should read a summary, not the fact table
- Build one view that answers several business questions
- Test the view before anyone reports from it

---

## Why Build One More View?

```
Staging  ->  Warehouse (facts + dims)  ->  Reporting layer (views)  ->  Sheets, Data Studio
```

A database is good at handling a lot of data. A spreadsheet or reporting tool is good at showing it. So let BigQuery do the adding up, and send the tool only what it needs.

Think about a pie chart of sales by customer segment. How many rows does the chart need? **Three**, one for each segment, not 9,994.

---

## The Questions

Your boss wants to know:

| | Question |
|---|---|
| A | Total sales for each region |
| B | Total sales for each product category |
| C | Yearly sales for each customer segment |
| D | Total sales for each year |
| E | The top 5 months for sales |

You could write five views. Or you could write **one** that answers all five.

!!! tip "YOUR TASK"
    Create a view called `MegaCube` in your own dataset, with `Total_Qty`, `Total_Sales` and `Total_Profit`.

    Which columns does it need to answer **all** of A to E? Which dimension tables does that mean joining?

Use Thursday's `Cube2` as your pattern: the fact table, joins on the `_SK` columns, and `GROUP BY` the dimension columns. Replace `yourname_dw` with your own dataset name.

??? question "Hint: which columns?"
    **Region** (A), **ProductCategory** (B), **Year** and **CustomerSegment** (C), **Year** (D), **Year** and **Month** (E).

    That means joining `dimGeog`, `dimProduct`, `dimDate` and `dimCustomer`.

    Reporting tools draw time charts best from a real date, so also add the first day of each month: `DATE(d.Year, d.Month, 1) AS MonthStart`.

??? success "Solution"
    ```sql
    CREATE OR REPLACE VIEW `yourname_dw.MegaCube` AS
    SELECT d.Year, d.Month,
           DATE(d.Year, d.Month, 1) AS MonthStart,
           g.Region,
           p.ProductCategory,
           c.CustomerSegment,
           SUM(f.Qty)    AS Total_Qty,
           SUM(f.Sales)  AS Total_Sales,
           SUM(f.Profit) AS Total_Profit
    FROM `yourname_dw.FACTOrderItem` f
    JOIN `yourname_dw.dimGeog`     g ON f.Geog_SK      = g.Geog_SK
    JOIN `yourname_dw.dimProduct`  p ON f.Product_SK   = p.Product_SK
    JOIN `yourname_dw.dimDate`     d ON f.OrderDate_SK = d.Date_SK
    JOIN `yourname_dw.dimCustomer` c ON f.Customer_SK  = c.Customer_SK
    GROUP BY d.Year, d.Month, MonthStart, g.Region, p.ProductCategory, c.CustomerSegment;
    ```

---

## Check It

```sql
SELECT COUNT(*) AS row_count
FROM `yourname_dw.MegaCube`;
```

You should get **1,499** rows. That is about six times smaller than the fact table, and it still answers every question.

??? question "What can't MegaCube tell you?"
    Anything about a single order or customer. That detail has been added up. When someone asks "which orders were those?", you go back to the fact table.

Now go back to your testing notebook and run **Step 4**. Is `MegaCube` safe to report from?

---

## Stop Here

Post a tick in the chat when Test 5 passes.

Next, after the break: **MegaCube in Google Sheets**.
