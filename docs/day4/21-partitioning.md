# Lab 2.1: Partitioning

!!! abstract "K6: The fundamentals of data structures, database system design, implementation and maintenance."

## Learning Objectives

By the end of this part of the lab you will be able to:

- Explain what partitioning is and why it matters
- Create a partitioned table using a date column
- Compare the bytes scanned before and after partitioning

Clustering comes next, in **Lab 2.2: Pruning & Clustering**.

---

## Background

In Lab 1 you saw that BigQuery charges by bytes scanned. With millions or billions of rows, this adds up fast.

Two of BigQuery's most powerful cost-saving features are:

**Partitioning** - splits a table into segments based on a column value (usually a date). When you filter on that column, BigQuery only scans the relevant partitions rather than the whole table.

**Clustering** - within each partition, sorts the data by one or more columns. Queries filtering on clustered columns skip large blocks of data automatically.

!!! success "Think of it like this:"
    - A library (partitioning) is split into floors by genre.
    - Within each floor (clustering), books are sorted alphabetically by author.
    - Finding a specific book is much faster than searching every shelf in the building.

Used together, partitioning and clustering can reduce query costs by **90% or more** on the right workloads.

---

## Setup: Create Your Personal Dataset

Today you create tables of your own, built from `bigquery-public-data.thelook_ecommerce`. You can't write to Google's public data, so first create a dataset to hold them. Keep `yourname_dw` for your warehouse.

1. Open the [BigQuery Console](https://console.cloud.google.com/bigquery?project=ingwane-da4m5)

2. In the left panel, find the project `ingwane-da4m5` and click the three dots (**⋮**) next to it

3. Click **Create dataset**

4. Fill in the following:

    - **Dataset ID:** `yourname_bq` (e.g. `sarah_bq`) - use lowercase, no spaces
    - **Location type:** `US (multiple regions in the United States)`
    - Leave **External dataset** unticked, and everything else as default

5. Click **Create dataset**

!!! note "Your dataset opens on the page. To see it in the left panel too, click **Refresh** at the top of the panel. This is your workspace for Labs 2 and 4."

!!! warning "Use your own name, everywhere"
    - Your dataset is your first name plus `_bq`, e.g. `sarah_bq` - never the word `yourname_bq`
    - In every query below, replace `yourname_bq` with your dataset name. If you see `Not found: Dataset ingwane-da4m5:yourname_bq`, you've missed one

---

## Part 1: The Baseline 

*An Unpartitioned Table*

First, create a plain copy of `order_items` in your dataset. This is your baseline to compare against.

```sql
CREATE OR REPLACE TABLE `yourname_bq.order_items_baseline` AS
SELECT *
FROM `bigquery-public-data.thelook_ecommerce.order_items`;
```

Once created, click the table in the left panel and check the **Details** tab:

- How many rows? Look for **Number of rows** under **Storage info**
- How many MB/GB?

Now run this query and note the bytes scanned:

```sql
-- Query A: Unpartitioned - filter by date
SELECT
  order_id,
  product_id,
  sale_price,
  status,
  created_at
FROM `yourname_bq.order_items_baseline`
WHERE DATE(created_at) = '2023-01-01';
```

!!! note "Note the bytes scanned. BigQuery had to read the **entire table** to find rows from one day."
    - Comment out the WHERE clause line to confirm this

---

## Part 2: Partitioned Table

Now create the same table, but partitioned by the date of `created_at`.

```sql
CREATE OR REPLACE TABLE `yourname_bq.order_items_partitioned`
PARTITION BY DATE(created_at)
AS
SELECT *
FROM `bigquery-public-data.thelook_ecommerce.order_items`;
```

!!! warning "This query will take long to run!"
    - Take a note of the **Elapsed time**
    - Take a note of the **Slot time consumed**

Click the new table in the left panel → **Details** tab. You will see a new field: **Partitioning**.

Also click **Partitions** (if available) to see the individual date partitions.

Now run the same query as before:

```sql
-- Query B: Partitioned - filter by date
SELECT
  order_id,
  product_id,
  sale_price,
  status,
  created_at
FROM `yourname_bq.order_items_partitioned`
WHERE DATE(created_at) = '2023-01-01';
```

!!! note "Compare bytes scanned between Query A and Query B."
    - The partitioned table should scan a tiny fraction of the data.
    - Around 7MB vs. 2KB

Now comment out the `WHERE` line in Query B and run it again:

```sql
-- WHERE DATE(created_at) = '2023-01-01';
```

!!! note "The saving has gone."
    - BigQuery reads every partition, so you are back to around 7MB - the same as the unpartitioned table
    - A partitioned table works like any other table. You only save when you filter on the partition column

### Fill in the comparison table:

!!! tip "Where to find the numbers"
    - **Rows Returned:** at the bottom right of the **Results** tab, e.g. `1 - 50 of 243`. These are rows, not pages: the last number is your row count
    - **Bytes Scanned:** in the **Job information** tab, as **Bytes processed**

| Query   | Table                                  | Bytes Scanned | Rows Returned |
|---------|----------------------------------------|---------------|---------------|
| Query A | `order_items_baseline` (unpartitioned) |               |               |
| Query B | `order_items_partitioned`              |               |               |
| Query B without the `WHERE` | `order_items_partitioned` |        |               |

---

## Stop here

Post your bytes scanned for **Query A** and **Query B** in the chat, then wait for the group. Parts 3 and 4 are in **Lab 2.2: Pruning & Clustering**.

Finished early? Click your new tables and compare their **Details** tabs: what is different about `order_items_partitioned`?
