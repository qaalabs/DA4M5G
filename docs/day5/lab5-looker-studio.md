# Data Studio on Your Reporting Layer

## Learning Objectives

By the end of this lab you will be able to:

- Explain why a reporting tool should read the reporting layer, not the fact table
- Build one multi-dimensional view (a "MegaCube") that answers several business questions
- Connect Data Studio to a BigQuery view
- Build charts in Data Studio, using what you already know from Tableau
- Find the SQL that Data Studio sends to BigQuery

---

## Background

All week you have been building towards this:

```
Staging  ->  Warehouse (facts + dims)  ->  Reporting layer (cubes)  ->  Reporting tool
```

Reporting tools like Tableau and Data Studio are very good at **showing** data. They also have plenty of features for joining, cleaning and aggregating it, so it is easy to load the whole warehouse into the tool and do everything there.

Don't. A database is built for handling large volumes of data; a reporting tool is built for visualising it. The recommended path is:

```
Fact table  ->  aggregate in BigQuery (a view)  ->  connect the tool to the view  ->  visualise
```

Think about a pie chart of sales by customer segment. How many rows does the chart need? **Three** - one per segment. If BigQuery does the `GROUP BY`, three rows travel to the tool. If the tool does it, all 9,994 rows travel first (and at 10 million rows, you wait).

### From Tableau to Data Studio

!!! info "Data Studio or Looker Studio?"
    They are the same tool. Google has renamed Looker Studio to **Data Studio**, so you may still see the old name in help pages, videos and menus.

You used Tableau in Module 2. Data Studio is Google's free reporting tool, and most of what you know carries over:

| Tableau | Data Studio |
|---|---|
| Connect to a data source | **Add data** -> choose a **connector** (BigQuery) |
| Workbook / dashboard | **Report** (with one or more pages) |
| Sheet with one visual | **Chart** placed on a page |
| Dimensions and measures | **Dimensions** and **metrics** |
| Show Me / Marks card | Chart type picker, plus the **Setup** and **Style** panels |
| Filters shelf, quick filters | Chart **filters**, and **controls** (for example a drop-down list) |
| Calculated field | Calculated field (**Add a field**) |
| Publish / share a workbook | **Share** - the same as a Google Doc |

!!! warning "Watch the colours"
    In Tableau, blue fields are discrete and green fields are continuous. In Data Studio, **green fields are dimensions** and **blue fields are metrics**. Don't trust your colour habits.

---

## Part 1: The MegaCube

These are the questions your boss wants answered (DA4M5 Task 4):

| | Question |
|---|---|
| A | Total sales for each region |
| B | Total sales for each product category |
| C | Yearly sales for each customer segment |
| D | Total sales for each year |
| E | The top 5 months for sales |

You could write five views, one per question. Or you could write **one** view that answers all five.

!!! tip "YOUR TASK"
    Which columns does one view need, to answer **all** of A-E? Which dimension tables does that mean joining?

    Write the view in your own dataset and call it `MegaCube`. Include `Total_Qty`, `Total_Sales` and `Total_Profit`.

Use `Cube2` from Thursday as your pattern: fact table, joins on the `_SK` columns, `GROUP BY` the dimension columns.

??? question "Hint: which columns?"
    Go through the questions and list the dimensions: **Region** (A), **ProductCategory** (B), **Year** and **CustomerSegment** (C), **Year** (D), **Year** and **Month** (E).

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

Check it:

```sql
SELECT COUNT(*)                   AS row_count,
       SUM(Total_Qty)             AS qty,
       ROUND(SUM(Total_Sales), 2) AS sales
FROM `yourname_dw.MegaCube`;
```

You should get **1,499** rows, a quantity of **37,873** and sales of **2,297,200.86** - the same totals as staging, which you tested this morning.

!!! note "1,499 rows, not 9,994"
    The MegaCube still holds every dimension the questions need, so any of A-E (and questions nobody has asked yet, like yearly sales by region) can be answered from it. But it is six times smaller than the fact table, and on a real warehouse it would be thousands of times smaller.

---

## Part 2: Connect Data Studio to the MegaCube

1. Open https://datastudio.google.com and sign in with the **same Google account** you use for BigQuery
2. The first time, you may see some setup screens:
    - **Authorise Data Studio API** ("please authorise the app to securely access your account data"): click **Authorise** and choose the same Google account. This is expected - you can't carry on without it. You may be asked again for BigQuery in step 4
    - Your country and the terms: fill these in and accept
3. Click **Blank report** (or **Create** -> **Report**)
4. In **Add data to report**, choose the **BigQuery** connector. If asked, click **Authorize**
5. Choose **My projects** -> the course project -> your dataset `yourname_dw` -> **MegaCube**
6. Click **Add**, then **Add to report**

Data Studio puts a table on the page for you. Look at the **Data** panel on the right: your MegaCube columns are listed, dimensions in green and metrics in blue.

!!! info "Year and Month are numbers"
    Data Studio may treat `Year` and `Month` as numbers to add up, or show the year as `2,014`. If that happens: **Resource** -> **Manage added data sources** -> **Edit**, then change the **Type** of `Year` to **Date & Time** -> **Year**, and set `MonthStart` to **Date & Time** -> **Year Month**. Click **Done**.

---

## Part 3: Answer the Questions

Build one chart for each question, all from the MegaCube. Use **Insert** (or **Add a chart**) to add a chart, then set it up in the **Setup** panel.

| | Question | Suggested chart | Dimension | Metric |
|---|---|---|---|---|
| A | Sales by region | Bar chart | `Region` | `Total_Sales` |
| B | Sales by product category | Pie chart or bar chart | `ProductCategory` | `Total_Sales` |
| C | Yearly sales by segment | Stacked column chart | `Year`, with **Breakdown dimension** `CustomerSegment` | `Total_Sales` |
| D | Yearly total sales | Column chart, or time series | `Year` (or `MonthStart`) | `Total_Sales` |
| E | Top 5 months | Bar chart or table | `MonthStart` | `Total_Sales` |

For **E**, sort by `Total_Sales` descending and limit the chart to 5 bars (or 5 rows per page in a table).

Give each chart a title (**Style** panel, or **Insert** -> **Text**), so a reader knows which question it answers.

Check your answers:

??? success "Expected results"
    | | Answer |
    |---|---|
    | A | West 725,458; East 678,781; Central 501,240; South 391,722 |
    | B | Technology 836,154; Furniture 742,000; Office Supplies 719,047 |
    | C | Consumer is the biggest segment every year. 2017: Consumer 331,905; Corporate 241,848; Home Office 159,463 |
    | D | 2014: 484,247; 2015: 470,533; 2016: 609,206; 2017: 733,215 |
    | E | Nov 2017 (118,448), Dec 2016 (96,999), Sep 2017 (87,867), Dec 2017 (83,829), Sep 2014 (81,777) |

    Data Studio may show these in compact form, for example `725.5K`.

!!! tip "Add a filter"
    Add a **drop-down list** control (**Insert** -> **Drop-down list**) with `Region` as its control field. Pick **West**: every chart on the page changes. That is Tableau's quick filter.

---

## Part 4: Who Did the Work?

Every time a chart draws, Data Studio sends a query to BigQuery. Go and look at it.

1. Back in the BigQuery console, open **Query history** (or **Job history** -> **Personal history**)
2. Find the most recent queries. They came from Data Studio, not from you
3. Open one and read the SQL

You should see a `SELECT ... FROM ... MegaCube ... GROUP BY ...` for each chart, and a tiny number of bytes processed. BigQuery did the grouping; Data Studio only drew the result.

!!! note "This is the reporting layer working"
    - **BigQuery** joins the warehouse tables and aggregates (the MegaCube)
    - **BigQuery** does the small final `GROUP BY` for each chart
    - **Data Studio** draws a handful of rows

    If you ever find yourself loading a million rows into a reporting tool, the architecture probably needs changing.

---

## Summary

| Concept | Key point |
|---|---|
| Reporting layer | BigQuery aggregates; the reporting tool visualises |
| MegaCube | One view with every dimension the questions need - fewer views to manage, and it answers new questions too |
| Data Studio | Tableau ideas with Google names: connector, report, dimensions and metrics, controls |
| Behind each chart | A SQL query sent to BigQuery - visible in the query history |
| Checking a report | Its totals must match the warehouse and staging, as you tested this morning |

---

## Stretch Tasks

1. **Profit margin:** add a calculated field (**Add a field**) called `Profit Margin` with the formula `SUM(Total_Profit) / SUM(Total_Sales)`, and show it by `ProductCategory`. Which category has the lowest margin? Why would `AVG(Total_Profit / Total_Sales)` give the wrong answer?

2. **One view per question, or one for all?** Build question A again as its own view (`ReportA`) and connect a chart to that. A dashboard with 20 charts will be opened by 500 managers every Monday morning. Would you give it one MegaCube or 20 small views? What happens when a 21st question arrives?

3. **The wrong way:** add `FACTOrderItem` as a second data source and try to chart sales by region from it. What do you see in the fields list? What would you need to do to make it work, and why is that a bad idea?

4. **Share it:** click **Share** and give your trainer **Viewer** access. Then think about this: the data source uses **owner's credentials** by default. What does that mean for someone you share it with, who has no access to your dataset?

---

*Next up - show your report (after the break)*
