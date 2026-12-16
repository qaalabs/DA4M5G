# Lab 2: Partitioning & Clustering

## Learning Objectives

By the end of this lab you will be able to:

- Explain what partitioning and clustering are and why they matter
- Create a partitioned table using a date column
- Create a clustered table on top of a partitioned table
- Use partition filters in queries to reduce bytes scanned
- Compare query cost and performance before and after optimisation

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

- How many rows?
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

### Fill in the comparison table:

| Query   | Table                                  | Bytes Scanned | Rows Returned |
|---------|----------------------------------------|---------------|---------------|
| Query A | `order_items_baseline` (unpartitioned) |               |               |
| Query B | `order_items_partitioned`              |               |               |

---

## Part 3: Partition Pruning

*The Rule That Must Not Be Broken*

Partition pruning only works when BigQuery can determine **at query planning time** which partitions to read. This means the filter must directly reference the partition column.

Try these two queries and compare:

```sql
-- Query C: Direct filter - pruning works
SELECT COUNT(*)
FROM `yourname_bq.order_items_partitioned`
WHERE DATE(created_at) BETWEEN '2023-01-01' AND '2023-03-31';
```

```sql
-- Query D: Wrapping the column in a function - pruning breaks
SELECT COUNT(*)
FROM `yourname_bq.order_items_partitioned`
WHERE TIMESTAMP_TRUNC(created_at, MONTH) = TIMESTAMP('2023-01-01');
```

!!! note ""
    - Query D will scan the whole table even though it looks similar.
    - Whenever you wrap the partition column in a function, BigQuery cannot prune.
    - Always filter directly on the column.

!!! info "Partition pruning depends on how many partitions must be scanned, not just the SQL syntax."

---

## Part 4: Adding Clustering

Partitioning divides the table by date. But what if you also frequently filter by `status` or `product_id`? That is where clustering helps.

Create a table that is both partitioned **and** clustered:

```sql
CREATE OR REPLACE TABLE `yourname_bq.order_items_clustered`
PARTITION BY DATE(created_at)
CLUSTER BY status, product_id
AS
SELECT *
FROM `bigquery-public-data.thelook_ecommerce.order_items`;
```

!!! note "Note: clustering columns are sorted within each partition."
    - You can cluster on up to **4 columns**
    - order them from lowest to highest cardinality (fewest unique values first).

Now compare these queries:

```sql
-- Query E: Partitioned only
SELECT
  order_id,
  sale_price
FROM `yourname_bq.order_items_partitioned`
WHERE DATE(created_at) BETWEEN '2023-01-01' AND '2023-06-30'
  AND status = 'Complete';
```

```sql
-- Query F: Partitioned + clustered
SELECT
  order_id,
  sale_price
FROM `yourname_bq.order_items_clustered`
WHERE DATE(created_at) BETWEEN '2023-01-01' AND '2023-06-30'
  AND status = 'Complete';
```

!!! note ""
    - The clustered table (Query F) should scan noticeably less data
    - This is because BigQuery skips blocks where `status` is not `'Complete'`

### Extended comparison table:

| Query   | Table                   | Filter        | Bytes Scanned |
|---------|-------------------------|---------------|---------------|
| Query A | Baseline                | Date only     |               |
| Query B | Partitioned             | Date only     |               |
| Query E | Partitioned             | Date + status |               |
| Query F | Partitioned + Clustered | Date + status |               |

---

## Part 5: Partition or Cluster

*When to Partition, When to Cluster*

|                               | Partitioning                                          | Clustering |
|-------------------------------|-------------------------------------------------------|------------|
| **Best column type**          | Date / Timestamp / Integer range                      | Any column you frequently filter or group by |
| **Cost savings**              | Exact - unused partitions are never read              | Approximate - BigQuery estimates which blocks to skip |
| **Limit**                     | 1 partition column per table                          | Up to 4 clustering columns |
| **Required in WHERE clause?** | Yes, for pruning to work                              | No, but filtering on cluster columns gives best savings |
| **Use together?**             | Yes - partition first, then cluster within partitions | |

??? question "**When would you use integer range partitioning?**"
    - If you had a table without a date column but with a numeric ID, you can partition by ranges

```sql
CREATE TABLE `yourname_bq.example_int_partition`
(
  id INT64,
  value STRING
)
PARTITION BY RANGE_BUCKET(id, GENERATE_ARRAY(0, 1000000, 10000));
```

You won't build this today - just be aware it exists.

---

## Part 6: Partitioning Different Table

Apply what you have learned to a different table - the **inventory_items** table.

Create a partitioned version of the `inventory_items` table, partitioned by `created_at` and clustered by `product_category` and `product_brand`.

```sql
CREATE OR REPLACE TABLE `yourname_bq.inventory_optimised`
PARTITION BY DATE(created_at)
CLUSTER BY product_category, product_brand
AS
SELECT *
FROM `bigquery-public-data.thelook_ecommerce.inventory_items`;
```

Then test it:

```sql
SELECT
  product_name,
  product_brand,
  sold_at,
  cost
FROM `yourname_bq.inventory_optimised`
WHERE DATE(created_at) >= '2023-01-01'
  AND product_category = 'Outerwear & Coats'
  AND product_brand = 'Columbia';
```

Check the bytes scanned. Then run the same query against the original public table and compare.

```sql
SELECT
  product_name,
  product_brand,
  sold_at,
  cost
FROM `bigquery-public-data.thelook_ecommerce.inventory_items`
WHERE DATE(created_at) >= '2023-01-01'
  AND product_category = 'Outerwear & Coats'
  AND product_brand = 'Columbia';
```

!!! question "Are the bytes returned different? Higher or lower?"

---

## Summary

| Concept           | Key Point                                                                                                |
|-------------------|----------------------------------------------------------------------------------------------------------|
| Partitioning      | Splits the table - BigQuery skips whole partitions when you filter on the partition column               |
| Clustering        | Sorts blocks within partitions - BigQuery skips blocks that don't match your filter                      |
| Partition pruning | Only works with direct column filters - avoid wrapping the column in a function                          |
| Best practice     | Almost always partition on a date column in a data warehouse - it mirrors how you query time-series data |

---

## Stretch Tasks

1. **Expiry:** Partitioned tables can automatically delete old partitions. Research `partition_expiration_days` and add a 365-day expiry to a new version of `order_items_partitioned`. What use case would this be good for?

2. **Require partition filter:** Add `OPTIONS (require_partition_filter = TRUE)` to your table creation. What happens when you try to query without a date filter? Why would you enforce this in production?

3. **Cost calculation:** Using the bytes from your comparison table, calculate how much money you would save per month if you ran Query E vs Query F 10,000 times a day (at $6.25/TiB).

4. **Window functions:** On `order_items_clustered`, calculate a 7-day rolling average of `sale_price` per `product_id` using `AVG() OVER (PARTITION BY product_id ORDER BY DATE(created_at) ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)`.

---

*Next up - Lab 3: A Reporting Layer on Your Warehouse*
