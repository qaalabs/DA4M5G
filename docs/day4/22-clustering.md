# Lab 2.2: Pruning & Clustering

## Learning Objectives

By the end of this part of the lab you will be able to:

- Write partition filters that reduce bytes scanned, and spot one that doesn't
- Create a clustered table on top of a partitioned table
- Compare query cost before and after optimisation

You need `order_items_partitioned` from **Lab 2.1: Partitioning**, in your own `_bq` dataset. Keep replacing `yourname_bq` with your dataset name.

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
