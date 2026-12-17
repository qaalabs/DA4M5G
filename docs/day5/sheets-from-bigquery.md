# BigQuery to Google Sheets

## Learning Objectives

By the end of this page you will be able to:

- Connect a Google Sheet to a view in BigQuery
- Build a pivot table and a chart on live warehouse data
- Refresh a Sheet when the data in BigQuery changes

---

You already know Google Sheets. Now you can use it on the warehouse you have built this week, without downloading a file.

Use the **same Google account** as for BigQuery.

---

## 1. Connect to MegaCube

1. Open a new Sheet: https://sheets.new
2. Click **Data -> Data connectors -> Connect to BigQuery**
3. Choose the course project, then your dataset `yourname_dw`, then **MegaCube**
4. Click **Connect**

You see a preview of `MegaCube`. The data itself stays in BigQuery: the Sheet asks for what it needs.

---

## 2. Make a Pivot Table

1. Click **Pivot table** above the preview, and put it on a new sheet
2. **Rows:** `Region`
3. **Columns:** `Year`
4. **Values:** `Total_Sales`, summarised by **SUM**
5. Click **Apply**

Nothing happens until you click **Apply**. That is when the Sheet sends a query to BigQuery.

??? success "Expected results"
    | Region | 2014 | 2015 | 2016 | 2017 |
    |---|---|---|---|---|
    | Central | 103,838 | 102,874 | 147,429 | 147,098 |
    | East | 128,680 | 156,332 | 180,686 | 213,083 |
    | South | 103,846 | 71,360 | 93,610 | 122,906 |
    | West | 147,883 | 139,966 | 187,480 | 250,128 |

    Which region had a worse year in 2015 and then recovered?

---

## 3. Make a Chart

Go back to the `MegaCube` preview and click **Chart**. Show **sales by product category**. Click **Apply** when you have chosen the fields.

Give it a title that says what it shows.

---

## 4. Refresh

Find the **Refresh** button on your pivot table and click it. The Sheet asks BigQuery for the numbers again.

Nothing has changed in the warehouse, so the numbers stay the same. At work, new orders would be loaded overnight. You would refresh, and the same Sheet would show today's figures. No new file, and no copy and paste.

---

## Finished Early? A New Year Arrives

See a refresh change the numbers.

1. In BigQuery, make a view that stops at 2016:

    ```sql
    CREATE OR REPLACE VIEW `yourname_dw.RefreshDemo` AS
    SELECT * FROM `yourname_dw.MegaCube`
    WHERE Year < 2017;
    ```

2. Connect a Sheet to `RefreshDemo` and make a pivot table of `Total_Sales` by `Year`. You see three years
3. Now the 2017 data "arrives". Run this in BigQuery:

    ```sql
    CREATE OR REPLACE VIEW `yourname_dw.RefreshDemo` AS
    SELECT * FROM `yourname_dw.MegaCube`;
    ```

4. Go back to the Sheet and click **Refresh**. There is 2017: 733,215

---

## Stop Here

Post in the chat: **which report at work would you do this with?**

Next: **Google Sheets to BigQuery**, the other way round.
