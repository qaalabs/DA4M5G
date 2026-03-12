# Lab 1: Exploring BigQuery & Understanding Costs

**Session:** 1 | **Time:** 9:40 – 10:40 | **Duration:** 60 minutes

---

## Learning Objectives

By the end of this lab you will be able to:

- Navigate the BigQuery console confidently
- Explore a public dataset and understand its schema
- Run queries and interpret the results pane
- Understand how BigQuery charges for queries (bytes processed)
- Use the dry run feature to estimate query cost before running
- Query metadata using `INFORMATION_SCHEMA`

---

## Background

BigQuery is a **serverless, columnar data warehouse**. Unlike SQL Server, you are not paying for a running server - you pay for the data you **scan**. This makes how you write queries very important.

A key rule to remember:

!!! note "BigQuery charges per byte scanned, not per row returned."
    - This lab will make that real.

---

## Setup: Create Your Personal Dataset

Everyone is working in the same GCP project. To avoid conflicts, you will each create your own dataset.

1. Open the [BigQuery Console](https://console.cloud.google.com/bigquery)

2. In the left panel, find your project name and click the three dots (**⋮**) next to it

3. Click **Create dataset**

4. Fill in the following:

    - **Dataset ID:** `yourname_bq` (e.g. `sarah_bq`) - use lowercase, no spaces
    - **Location type:** `US (multiple regions in the United States)`
    - Leave everything else as default

5. Click **Create dataset**

!!! note "You should now see your dataset in the left panel. This is your personal workspace for today."

---

## Part 1: Exploring the Public Dataset

BigQuery hosts hundreds of public datasets.

Today you will use **thelook_ecommerce** - a fictional e-commerce company with orders, products, users, and more.

### Step 1: Find the dataset

1. In the left panel, click **+ Add data** → **Public datasets**
2. Search for `thelook ecommerce`
3. Click the dataset → **View dataset**
4. Star the dataset

You should now see `bigquery-public-data.thelook_ecommerce` under **Starred** in your left panel.

### Step 2: Explore the tables

Expand the dataset and click on each table to explore:

| Table                | Description                                            |
|----------------------|--------------------------------------------------------|
| distribution_centers | Warehouse locations                                    |
| events               | Events                                                 |
| inventory_items      | Stock records                                          |
| order_items          | One row per item in an order - product, price, status  |
| orders               | One row per order - customer, status, dates            |
| products             | Product catalogue - name, category, brand, cost, price |
| users                | Customer records - name, location, age, gender         |

**Click on `order_items`** and explore the three tabs:

- **Schema** - column names and data types
- **Details** - table size, row count, creation date
- **Preview** - sample rows without running a query (and without cost!)

??? question "Question: How many rows are in `order_items`? How many GB is it?"
    - Number of rows: 181,926
    - Total logical bytes: 13.02 MB ~ Raw size of the data
    - Current physical bytes: 4.41 MB ~ Compressed storage BigQuery is currently using
    - Total physical bytes: 35.27 MB ~ Includes historical snapshots

---

## Part 2: Running Your First Queries

Open a new **Query tab** (click the `+` icon at the top).

### Query 1: Basic select

```sql
SELECT
  order_id,
  user_id,
  status,
  created_at
FROM `bigquery-public-data.thelook_ecommerce.orders`
LIMIT 10;
```

Run the query. Look at the bottom of the results pane:

> *"This query will process X MB when run"*

Note down how many MB were scanned.

!!! note "Change the LIMIT? Does the number change?" 

---

### Query 2: The cost of SELECT *

```sql
SELECT *
FROM `bigquery-public-data.thelook_ecommerce.orders`
LIMIT 10;
```

**Before running** - look at the bottom of the query editor. You will see a green tick and the estimated bytes. How does this compare to Query 1?

Run it. Same rows - but how much more data did it scan?

!!! info "Key insight"
    - `LIMIT` does **not** reduce the bytes scanned.
    - BigQuery scans the whole column regardless of how many rows you return.
    - `SELECT *` scans every column - avoid it in production.

---

### Query 3: Aggregation over the full dataset

```sql
SELECT
  status,
  COUNT(*) AS order_count,
  ROUND(SUM(num_of_item), 0) AS total_items
FROM `bigquery-public-data.thelook_ecommerce.orders`
GROUP BY status
ORDER BY order_count DESC;
```

!!! note "Note the bytes scanned. You're scanning the whole table - but only 3 columns."

---

### Query 4: Joining two tables

```sql
SELECT
  o.order_id,
  o.status,
  o.created_at,
  oi.product_id,
  oi.sale_price
FROM `bigquery-public-data.thelook_ecommerce.orders` o
JOIN `bigquery-public-data.thelook_ecommerce.order_items` oi
  ON o.order_id = oi.order_id
WHERE o.status = 'Complete'
LIMIT 100;
```

!!! note "Note the bytes scanned. You are now scanning columns from two tables."

---

## Part 3: Dry Runs - Estimating Cost Before You Run

A **dry run** tells BigQuery to estimate bytes without actually executing the query.

This is essential before running expensive queries on large tables.

### Method 1: The query editor validator

Every time you type a query, the editor automatically does a dry run. Look at the **bottom** of the editor - it shows the estimated bytes processed with a green tick (valid) or red cross (error).

### Method 2: Using the command line (bq CLI)

You won't use this today, but it's useful to know:

```bash
bq query --dry_run --use_legacy_sql=false \
'SELECT * FROM `bigquery-public-data.thelook_ecommerce.orders`'
```

!!! info ""
    Query successfully validated. Assuming the tables are not modified, running this query will process 6758464 bytes of data."

### Calculating cost

BigQuery's on-demand pricing is approximately **$5 per TB** scanned (the first 1 TB per month is free).

Use this formula:

```
Cost = (bytes scanned / 1,000,000,000,000) × $5
```

**Exercise:** Fill in this table for your queries above:

| Query                   | Bytes Scanned | Estimated Cost |
|-------------------------|---------------|----------------|
| Query 1 (SELECT 4 cols) | | |
| Query 2 (SELECT *)      | | |
| Query 3 (Aggregation)   | | |
| Query 4 (JOIN)          | | |

---

## Part 4: INFORMATION_SCHEMA - Querying Your Metadata

Just like `sys.tables` in SQL Server, BigQuery has `INFORMATION_SCHEMA` - a set of views that describe your datasets, tables, and columns.

### List all tables in your dataset

```sql
SELECT
  table_name,
  creation_time
FROM `yourname_bq.INFORMATION_SCHEMA.TABLES`;
```

!!! note "It will be empty for now - that changes in Lab 2!"

### List all columns in a table from `thelook_ecommerce`

```sql
SELECT
  table_name,
  column_name,
  data_type,
  is_nullable
FROM `bigquery-public-data.thelook_ecommerce`.INFORMATION_SCHEMA.COLUMNS
WHERE table_name = 'order_items'
ORDER BY ordinal_position;
```

### See recent query history

```sql
SELECT
  job_id,
  query,
  total_bytes_processed,
  total_slot_ms,
  creation_time
FROM `region-us`.INFORMATION_SCHEMA.JOBS_BY_USER
ORDER BY creation_time DESC
LIMIT 20;
```

!!! note "This shows all queries you have run today, including bytes processed. Useful for auditing your own cost!"

---

## Part 5: Save a Query

BigQuery lets you save queries for reuse - like stored procedures but simpler.

1. Write any query you want to keep
2. Click **Save** → **Save query**
3. Give it a name (e.g. `orders_by_status`)
4. It will appear under **My queries** in the left panel

---

## Summary

| Concept            | Key Point                                                |
|--------------------|----------------------------------------------------------|
| Columnar storage   | BigQuery scans columns, not rows - SELECT * is expensive |
| LIMIT              | Does not reduce bytes scanned                            |
| Dry run            | Always check cost before running on large tables         |
| INFORMATION_SCHEMA | Use it to explore metadata and query history             |
| Dataset naming     | Keep your dataset organised - you own `yourname_bq`      |

---

## Stretch Tasks

If you finish early, try these:

1. **Find the most expensive category:** Query `order_items` joined to `products` - what product category has the highest total `sale_price`?

2. **Window function preview:** Add a running total of `sale_price` per user using `SUM() OVER (PARTITION BY user_id ORDER BY created_at)`. How does the bytes scanned compare to a plain `SUM()`?

3. **Explore another table:** Look at the `users` table. What countries are represented? What is the age distribution?

4. **Cost challenge:** Can you rewrite Query 2 (`SELECT *`) to scan less than half the bytes, while still returning useful information about each order?

---

*Next up - Lab 2: Partitioning & Clustering (after the break)*
