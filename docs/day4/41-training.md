# Lab 4.1: BigQuery ML - Prepare and Train

!!! abstract "S11: Apply predictive analytics in the collation and use of data."

## Learning Objectives

By the end of Lab 4 (pages 4.1 to 4.3) you will be able to:

- Explain what BigQuery ML is and why it matters for data analysts
- Prepare a training dataset using SQL
- Train a classification model entirely inside BigQuery
- Evaluate model performance using standard metrics
- Run predictions against new data using SQL

---

## Background

Traditionally, machine learning required:

1. Exporting data from the warehouse
2. A data scientist writing Python (pandas, scikit-learn)
3. Training a model on a separate compute platform
4. Importing predictions back into the warehouse

**BigQuery ML removes all of that.** You train, evaluate, and predict entirely in SQL - no data movement, no Python, no separate infrastructure. The model lives inside your dataset alongside your tables and views.

For a data analyst, this matters because:

- You can go from describing what **has** happened to predicting what **will** happen, with the skill you already have: SQL
- You don't need to wait for a data scientist, or move the data anywhere - it stays in the warehouse
- The model sits in your dataset next to your tables and views, and its predictions are just another table you can report on

---

## The Business Problem

The thelook_ecommerce team wants to know: **which order items are likely to be returned?**

If they can predict returns early, the business can:

- Flag high-risk orders for review
- Adjust inventory planning
- Target customers with proactive support

This is a **classification problem** - for each order item, predict whether it will be returned (yes/no).

!!! warning "Use your own dataset"
    In every query below, replace `yourname_bq` with the dataset you created in Lab 2, e.g. `sarah_bq`. If you see `Not found: Dataset ingwane-da4m5:yourname_bq`, you've missed one.

---

## Part 1: Target Variable

*Explore the Target Variable*

First, understand what you are predicting. The `order_items` table has a `status` column.

```sql
SELECT
  status,
  COUNT(*) AS item_count,
  ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER (), 2) AS pct
FROM `bigquery-public-data.thelook_ecommerce.order_items`
GROUP BY status
ORDER BY item_count DESC;
```

??? question "How many items have been returned? What percentage of all items is that?"
    - 18,420 items Returned
    - That is 10.15%

We want to create a binary label:

- `1` if the item was returned
- `0` for everything else (Complete, Shipped, Processing, Cancelled).

---

## Part 2: Training Dataset

*Build the Training Dataset*

A good ML model needs good features - columns that are likely to help predict the outcome.

Think about what might influence whether an item gets returned:

- The **price** (expensive items returned more?)
- The **product category** (clothing returned more than electronics?)
- The **customer's age and gender**
- The **time of year** (post-Christmas returns spike?)

Create a training table in your dataset:

```sql
CREATE OR REPLACE TABLE `yourname_bq.returns_training_data` AS
SELECT
  -- Label: what we are predicting
  IF(oi.status = 'Returned', 1, 0)              AS is_returned,

  -- Product features
  p.category,
  p.department,
  p.brand,
  ROUND(oi.sale_price, 2)                        AS sale_price,
  ROUND(p.cost, 2)                               AS product_cost,
  ROUND(oi.sale_price - p.cost, 2)               AS profit,
  ROUND(oi.sale_price / NULLIF(p.retail_price,0), 4) AS discount_ratio,

  -- Customer features
  u.age,
  u.gender,
  u.country,

  -- Time features
  EXTRACT(MONTH FROM oi.created_at)              AS order_month,
  EXTRACT(DAYOFWEEK FROM oi.created_at)          AS order_day_of_week

FROM `bigquery-public-data.thelook_ecommerce.order_items` oi
JOIN `bigquery-public-data.thelook_ecommerce.products` p
  ON oi.product_id = p.id
JOIN `bigquery-public-data.thelook_ecommerce.users` u
  ON oi.user_id = u.id
-- Exclude items still in progress - outcome is not yet known
WHERE oi.status NOT IN ('Processing', 'Shipped');
```

Once created, check the balance:

```sql
SELECT
  is_returned,
  COUNT(*) AS count,
  ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER (), 2) AS pct
FROM `yourname_bq.returns_training_data`
GROUP BY is_returned;
```

You should see something like this:

| is_returned | pct |
|---|---|
| 0 (not returned) | about 80 |
| 1 (returned) | about 20 |

!!! note "Why this matters"
    - 1 item in 5 was returned. Remember that **20%**: you need it to judge the model in Lab 4.2
    - A model that always says "not returned" would be right 80% of the time, and completely useless: it never finds a return
    - This is why accuracy alone is not enough to evaluate a model.

---

## Part 3: Train the Model

Now train a **logistic regression** model - the standard starting point for binary classification problems.

```sql
CREATE OR REPLACE MODEL `yourname_bq.model_returns`
OPTIONS (
  model_type           = 'logistic_reg',
  input_label_cols     = ['is_returned'],
  auto_class_weights   = TRUE,
  data_split_method    = 'AUTO_SPLIT',
  max_iterations       = 20,
  l2_reg               = 0.1
) AS
SELECT *
FROM `yourname_bq.returns_training_data`;
```

**What these options mean:**

| Option             | Value          | Meaning                                                          |
|--------------------|----------------|------------------------------------------------------------------|
| model_type         | `logistic_reg` | Binary classification model                                      |
| input_label_cols   | `is_returned`  | The column we are predicting                                     |
| auto_class_weights | `TRUE`         | Gives the rarer returns as much weight as everything else        |
| data_split_method  | `AUTO_SPLIT`   | BigQuery holds back some rows for testing (about 10,000 here)    |
| max_iterations     | `20`           | How many training rounds to run                                  |
| l2_reg             | `0.1`          | Regularisation - prevents the model overfitting to training data |

!!! note "Training takes 2-4 minutes."
    - While you wait, look back at the percentages from Part 2: what accuracy would a model get by always guessing "not returned"?

You will see the model appear in your dataset in the left panel with a different icon - it is stored alongside your tables and views.

---

## Stop here

In the chat, post the **percentage of items that were returned** (the `pct` value where `is_returned` is 1, from the second query in Part 2). Then check your model has started training. We evaluate it together in **Lab 4.2**.
