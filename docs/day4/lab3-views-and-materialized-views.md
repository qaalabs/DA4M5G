# Lab 3: Views & Materialized Views

## Learning Objectives

By the end of this lab you will be able to:

- Create and query a standard view in BigQuery
- Explain the difference between a view and a materialized view
- Create a materialized view and understand when it refreshes
- Build a simple reporting layer over a star schema
- Understand where views fit in a data warehouse architecture

---

## Background

You have spent the last two days building star schemas - fact tables and dimension tables.

But how do business users actually query that data? Typically not directly against raw tables. Instead, data engineers build a **reporting layer** of views that:

- Hide complexity (no one wants to write a 6-table join every time)
- Enforce business logic in one place (e.g. how revenue is calculated)
- Control what users can see (a view can expose only certain columns)
- Improve performance (materialized views pre-compute expensive aggregations)

This is often called a **semantic layer** or **presentation layer** and sits on top of your warehouse tables.

---

## The Difference at a Glance

|                    | Standard View                 | Materialized View                                      |
|--------------------|-------------------------------|--------------------------------------------------------|
| Stores data?       | No - runs the query each time | Yes - stores the result                                |
| Always up to date? | Yes - live query              | Refreshes on a schedule or automatically               |
| Cost when queried  | Scans underlying tables       | Scans the stored result (much cheaper)                 |
| Best for           | Simplifying complex joins     | Pre-aggregating expensive calculations                 |
| Supports all SQL?  | Yes                           | Limited - no JOINs between datasets, limited functions |

---

## Setup

You will work in your personal dataset (`yourname_bq`).

You will use the optimised tables you created in Lab 2 (`order_items_partitioned`, `order_items_clustered`) as well as the public dataset directly.

---

## Part 1: Your First View - A Clean Order Summary

A view is a saved query. It looks and behaves like a table but stores no data.

Create a view that joins `orders`, `order_items`, `products`, and `users` into a single clean summary:

```sql
CREATE OR REPLACE VIEW `yourname_bq.vw_order_summary` AS
SELECT
  o.order_id,
  o.status                                      AS order_status,
  DATE(o.created_at)                            AS order_date,
  o.num_of_item,
  u.id                                          AS user_id,
  u.first_name,
  u.last_name,
  u.country,
  u.age,
  u.gender,
  oi.product_id,
  p.name                                        AS product_name,
  p.category,
  p.brand,
  p.department,
  oi.sale_price,
  p.cost                                        AS product_cost,
  ROUND(oi.sale_price - p.cost, 2)              AS profit,
  ROUND((oi.sale_price - p.cost) / NULLIF(p.cost, 0) * 100, 2) AS profit_margin_pct
FROM `bigquery-public-data.thelook_ecommerce.orders` o
JOIN `bigquery-public-data.thelook_ecommerce.order_items` oi
  ON o.order_id = oi.order_id
JOIN `bigquery-public-data.thelook_ecommerce.products` p
  ON oi.product_id = p.id
JOIN `bigquery-public-data.thelook_ecommerce.users` u
  ON o.user_id = u.id;
```

Now query it like a table:

```sql
SELECT *
FROM `yourname_bq.vw_order_summary`
WHERE order_status = 'Complete'
  AND order_date BETWEEN '2023-01-01' AND '2023-03-31'
LIMIT 50;
```

!!! note "Note the bytes scanned."
    - The view is running the full join query underneath 
    - It has scanned all four source tables

!!! info "**Key point:**"
    - A view does not reduce cost on its own.
    - It reduces complexity for the person writing the query.
    - Cost optimisation comes from the underlying tables (partitioning/clustering from Lab 2) or from materialized views.

---

## Part 2: A View That Enforces Business Logic

One of the most valuable uses of views is encoding business rules so analysts cannot get them wrong.

Create a view that calculates revenue the "right" way for this business - only counting items with status `'Complete'` or `'Shipped'`, and applying a standard 10% discount for orders with more than 5 items:

```sql
CREATE OR REPLACE VIEW `yourname_bq.vw_revenue` AS
SELECT
  DATE(o.created_at)                            AS order_date,
  p.category,
  p.brand,
  u.country,
  COUNT(DISTINCT o.order_id)                    AS order_count,
  COUNT(oi.id)                                  AS item_count,
  ROUND(SUM(
    CASE
      WHEN o.num_of_item > 5 THEN oi.sale_price * 0.90
      ELSE oi.sale_price
    END
  ), 2)                                         AS adjusted_revenue,
  ROUND(SUM(oi.sale_price), 2)                  AS gross_revenue
FROM `bigquery-public-data.thelook_ecommerce.orders` o
JOIN `bigquery-public-data.thelook_ecommerce.order_items` oi
  ON o.order_id = oi.order_id
JOIN `bigquery-public-data.thelook_ecommerce.products` p
  ON oi.product_id = p.id
JOIN `bigquery-public-data.thelook_ecommerce.users` u
  ON o.user_id = u.id
WHERE o.status IN ('Complete', 'Shipped')
GROUP BY 1, 2, 3, 4;
```

Query it:

```sql
SELECT
  order_date,
  category,
  SUM(adjusted_revenue) AS revenue
FROM `yourname_bq.vw_revenue`
WHERE order_date >= '2023-01-01'
GROUP BY order_date, category
ORDER BY order_date, revenue DESC;
```

!!! info ""
    - Now any analyst querying this view automatically gets the correct business logic
    - they cannot accidentally include cancelled orders or forget the bulk discount
    - This is a core benefit of the semantic layer

---

## Part 3: Materialized Views - Pre-computing the Results

Here is a **cleaner and safer version** that avoids the BigQuery issues you hit and keeps the teaching point clear.

---

## Part 3: Materialized Views - Pre-computing Results

The revenue query in the previous section joins several tables and aggregates the results. Each time analysts run that query, BigQuery must scan the underlying tables and perform the joins again.

If the same query is run frequently, this repeated work can increase both **query time** and **data scanned**.

A **materialized view** stores the result of a query so BigQuery does not need to recompute the full aggregation every time. Instead, queries can read the precomputed results.

Create a materialized view that aggregates daily revenue:

```sql
CREATE MATERIALIZED VIEW `yourname_bq.mv_daily_revenue`
AS
SELECT
  DATE(created_at) AS order_date,
  COUNT(*) AS item_count,
  SUM(sale_price) AS total_revenue
FROM `yourname_bq.order_items_baseline`
GROUP BY order_date;
```

!!! note "BigQuery may take a short time to build the materialized view the first time."

Run the original query again

```sql
SELECT
  DATE(created_at) AS order_date,
  COUNT(*) AS item_count,
  SUM(sale_price) AS total_revenue
FROM `yourname_bq.order_items_baseline`
GROUP BY order_date;
```

Check bytes processed.

!!! info "What you should see"
    - The first time this query ran it scanned the full table
    - After creating the materialized view, BigQuery may automatically use the materialized view instead
    - The bytes processed should now be much smaller

Now query the materialized view:

```sql
SELECT
  order_date,
  item_count,
  total_revenue
FROM `yourname_bq.mv_daily_revenue`
WHERE order_date >= '2023-01-01'
ORDER BY order_date DESC;
```

!!! info "Compare bytes processed"
- Run the same aggregation query directly on `order_items_baseline`
- Compare the **bytes processed**
- The materialized view should scan **much less data**

Because the results are already stored, BigQuery can read the precomputed data instead of scanning the full transaction table each time.

---

## Part 4: BigQuery's Smart Matching

BigQuery has a feature called **automatic query rewriting**. If a query against a base table could be answered by a materialized view, BigQuery may automatically use the materialized view instead - even if you didn't reference it in your query.

Try this:

```sql
-- Querying the base tables directly
SELECT
  DATE(o.created_at) AS order_date,
  p.category,
  SUM(oi.sale_price) AS total_revenue
FROM `bigquery-public-data.thelook_ecommerce.orders` o
JOIN `bigquery-public-data.thelook_ecommerce.order_items` oi
  ON o.order_id = oi.order_id
JOIN `bigquery-public-data.thelook_ecommerce.products` p
  ON oi.product_id = p.id
WHERE o.status IN ('Complete', 'Shipped')
  AND DATE(o.created_at) >= '2023-01-01'
GROUP BY 1, 2;
```

Check the **Execution details** tab in the results pane. You may see a note that a materialized view was used. This does not always trigger - it depends on whether BigQuery's optimiser determines it is beneficial - but it shows that materialized views can benefit queries beyond just direct reads.

Click the **Execution graph** so see more details.

---

## Part 5: Understanding Staleness

Materialized views are not always 100% up to date. The `refresh_interval_minutes` option you set controls how often BigQuery refreshes the stored result.

- In production, a 60-minute refresh is common for reporting data
- For real-time dashboards, you might reduce this - but more frequent refreshes cost more
- BigQuery also supports **on-demand refresh** triggered manually or by pipelines

Check when your materialized view was last refreshed:

```sql
SELECT
  table_name,
  last_refresh_time,
  refresh_watermark
FROM `yourname_bq`.INFORMATION_SCHEMA.MATERIALIZED_VIEWS;
```

---

## Part 6: Putting It Together - A Simple Reporting Layer

You now have the building blocks of a proper reporting layer. Here is how it fits into a data warehouse architecture:

```
Raw / Staging Layer          Core / Warehouse Layer         Reporting / Semantic Layer
--------------------         ------------------------       -----------------------------
thelook_ecommerce            order_items_partitioned        vw_order_summary
(public dataset)             order_items_clustered          vw_revenue
                             products_optimised             mv_daily_revenue_by_category
```

Create one final view that wraps the materialized view and adds a human-readable month label - the kind of thing an analyst or dashboard would consume:

```sql
CREATE OR REPLACE VIEW `yourname_bq.vw_monthly_performance` AS
SELECT
  FORMAT_DATE('%Y-%m', order_date) AS year_month,
  SUM(item_count)                  AS items_sold,
  ROUND(SUM(total_revenue), 2)     AS revenue
FROM `yourname_bq.mv_daily_revenue`
GROUP BY 1
ORDER BY 1 DESC;
```

Query it:

```sql
SELECT *
FROM `yourname_bq.vw_monthly_performance`
WHERE year_month >= '2023-01'
LIMIT 50;
```

This is a very small amount of data scanned - the view reads from the materialized view, which has already done the heavy lifting.

---

## Summary

```
raw transaction table
↓
materialized view (daily aggregation)
↓
analyst view (monthly summary)
↓
analyst query
```

| Concept           | Key Point                                                                                           |
|-------------------|-----------------------------------------------------------------------------------------------------|
| Standard view     | Saved query - no data stored, always current, scans underlying tables each time                     |
| Materialized view | Stores the result - fast and cheap to query, refreshes on a schedule                                |
| Business logic    | Views are the right place to encode rules like revenue definitions                                  |
| Reporting layer   | Build views on top of your warehouse tables - analysts query views, not raw tables                  |
| Staleness         | Materialized views trade freshness for performance - choose refresh interval based on business need |

---

## Stretch Tasks

1. **Column-level security:** Views can be used to hide sensitive columns. Rewrite `vw_order_summary` to exclude `first_name`, `last_name`, and `age`. In production this would be done using **column-level security** policies - research `BigQuery column-level access control`.

2. **Authorised views:** If you wanted to share `vw_revenue` with another person without giving them access to the underlying tables, you would create an **authorised view**. Research how to do this in the BigQuery console.

3. **Date spine:** A common pattern in reporting is a date spine - a table of every date in a range, used to ensure no dates are missing in reports. Create a view that generates a date spine for 2022–2024 using `GENERATE_DATE_ARRAY` and left join it to `mv_daily_revenue_by_category` to show £0 revenue on days with no orders.

---

*Next up - Lab 4: BigQuery ML (after the break)*
