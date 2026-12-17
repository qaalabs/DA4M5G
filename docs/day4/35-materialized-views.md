# Lab 3.5: Materialized Views

This part uses `order_items_baseline` from **Lab 2.1**, in your own `_bq` dataset. In every query, replace `yourname_bq` with your dataset name.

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

First, **before you create the materialized view**, run the daily revenue query against the table. Note the **Bytes processed** on the **Job information** tab (not Bytes billed, which is at least 10 MB for any query that reads a table):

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

Make sure it has been filled before you query it:

```sql
CALL BQ.REFRESH_MATERIALIZED_VIEW('ingwane-da4m5.yourname_bq.mv_daily_revenue');
```

Query the materialized view and compare the bytes processed with the first query:

```sql
SELECT order_date, item_count, total_revenue
FROM `yourname_bq.mv_daily_revenue`
WHERE order_date >= '2023-01-01'
ORDER BY order_date DESC;
```

The materialized view holds one row per day instead of one row per order item, so it scans far less.

!!! warning "Same bytes for both queries?"
    - Check you're comparing **Bytes processed**, not Bytes billed
    - If you ran the first query **after** creating the materialized view, BigQuery may have answered it from the materialized view without telling you. To compare again, run ``DROP MATERIALIZED VIEW `yourname_bq.mv_daily_revenue`;`` and start from the first query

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
