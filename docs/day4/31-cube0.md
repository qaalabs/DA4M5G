# Cube0: Daily Sales

!!! abstract "S14: Collate and interpret qualitative and quantitative data and convert into infographics, reports, tables, dashboards and graphs."

## Learning Objectives

By the end of the cube pages (Cube0 to Cube3, then materialized views) you will be able to:

- Explain what a reporting layer is and where it sits in a data warehouse
- Create and query views in BigQuery
- Build "cubes" - summary views along several dimensions - on your own warehouse
- Check a cube against the staging table
- Explain the difference between a view and a materialized view

---

## Background

You have built the Superstore warehouse twice: by hand in SQL Server on Tuesday, then in Colab on Wednesday. It now lives in your own BigQuery dataset, `yourname_dw`.

But why build a warehouse at all? The answer is **reporting** - summarising large amounts of data.

A reporting tool (Tableau, Data Studio, Power BI) should not read the fact table row by row. Instead, the warehouse does the summarising, and the tool reads the summaries. The summaries are the **reporting layer**:

```
Staging              Warehouse                          Reporting layer         Reporting tool
-------------        -------------------------------    ---------------         --------------
SuperstoreStaging -> dimCustomer, dimProduct, dimGeog,  -> Cube0, Cube1,     -> Data Studio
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

Not sure what a cube looks like? There is a picture in [What Is a Cube?](what-is-a-cube.md)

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

## Build Cube0

!!! info "Why 0 and not 1?"
    Cube0 is the practice cube: we build it together. Cube1, Cube2 and Cube3 are yours to build.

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

    With 9,994 rows you won't notice a difference. With 9,994 **million** rows, SELECT B is the query that costs money and takes minutes (remember yesterday: BigQuery charges for bytes scanned). That is why reporting tools read cubes, not raw data.

---

## Stop here

Post your row count for **Cube0** in the chat. Next: **Cube1 - Part A**.
