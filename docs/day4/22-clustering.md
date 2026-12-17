# Lab 2.2: Pruning & Clustering

!!! abstract "S4: Analyse data sets taking account of different data structures and database designs."

## Learning Objectives

By the end of this part of the lab you will be able to:

- Write partition filters that reduce bytes scanned, and spot one that doesn't
- Create a clustered table on top of a partitioned table
- Compare query cost before and after optimisation

!!! info "Definition: Partition Pruning"
    When you filter on the partition column, BigQuery skips ("prunes") the partitions that can't match and reads only the ones that can.

    - Fewer partitions read means fewer bytes scanned, and a cheaper query.

    You've already seen it: in Lab 2.1, Query B read one day's partition instead of the whole table.

You need `order_items_partitioned` from **Lab 2.1: Partitioning**, in your own `_bq` dataset. Keep replacing `yourname_bq` with your dataset name.

---

## Part 3: Partition Pruning

*The Rule That Must Not Be Broken*

Partition pruning only works when BigQuery can work out from your filter **which partitions to read**, before it runs the query.

These two queries ask the same question: how many items were ordered from January to March 2023? Predict which one reads fewer bytes, then run both:

```sql
-- Query C: filter on the date
SELECT COUNT(*)
FROM `yourname_bq.order_items_partitioned`
WHERE DATE(created_at) BETWEEN '2023-01-01' AND '2023-03-31';
```

```sql
-- Query D: turn the date into text, then filter on the text
SELECT COUNT(*)
FROM `yourname_bq.order_items_partitioned`
WHERE FORMAT_TIMESTAMP('%Y-%m', created_at) BETWEEN '2023-01' AND '2023-03';
```

??? question "Same count - but what about the bytes?"
    - Query C reads only the partitions for those three months
    - Query D reads the `created_at` column for **every** partition. Once the date is text, BigQuery can't tell which partitions match until it has read them all
    - Keep the partition column as a date in your filter, and compare it with dates

!!! info "Not every function breaks pruning"
    BigQuery understands some date functions, such as `DATE()` and `TIMESTAMP_TRUNC()`, and still skips partitions. If you're not sure, check the bytes estimate before you run.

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

??? question "Did clustering make a difference?"
    - Probably not: expect Query E and Query F to scan about the same
    - BigQuery stores data in **blocks**, and clustering saves money by skipping whole blocks. Here each day's partition is only a few KB, so it fits in a single block and there is nothing to skip
    - Clustering starts to pay off when a table or partition is bigger than about **64 MB**. On a table with millions of rows a day, Query F would skip the blocks that don't contain `'Complete'`

!!! info "Check the bytes after you run, not before"
    The estimate shown before you run doesn't include savings from clustering. Use **Bytes processed** in the **Job information** tab.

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
| Partition pruning | Filter on the partition column as a date - turn it into text and BigQuery reads every partition           |
| Best practice     | Almost always partition on a date column in a data warehouse - it mirrors how you query time-series data |

---

## Stretch Tasks

1. **Expiry:** Partitioned tables can automatically delete old partitions. Research `partition_expiration_days` and add a 365-day expiry to a new version of `order_items_partitioned`. What use case would this be good for?

2. **Require partition filter:** Add `OPTIONS (require_partition_filter = TRUE)` to your table creation. What happens when you try to query without a date filter? Why would you enforce this in production?

3. **Cost calculation:** Using the bytes from your comparison table, calculate how much money you would save per month if you ran Query B instead of Query A 10,000 times a day (at $6.25/TiB).

4. **Window functions:** On `order_items_clustered`, calculate a 7-day rolling average of `sale_price` per `product_id` using `AVG(sale_price) OVER (PARTITION BY product_id ORDER BY UNIX_DATE(DATE(created_at)) RANGE BETWEEN 6 PRECEDING AND CURRENT ROW)`. Why `RANGE` and not `ROWS`? `ROWS` would average the last 7 sales, not the last 7 days.

---

*Next up - Lab 3: A Reporting Layer on Your Warehouse*
