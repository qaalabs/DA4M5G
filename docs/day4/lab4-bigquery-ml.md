# Lab 4: BigQuery ML - Predicting Order Returns

## Learning Objectives

By the end of this lab you will be able to:

- Explain what BigQuery ML is and why it matters for data engineers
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

For a data engineer, this is powerful because:

- You can build and deploy ML models using skills you already have (SQL)
- The data never leaves BigQuery - no pipelines, no security headaches
- Models are versioned and stored like any other object in your dataset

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

!!! note "Note the ratio ~ 80 vs 20"
    - If 90% of items are NOT returned, a model that always predicts "not returned" would be 90% accurate but completely useless.
    - This is why accuracy alone is not enough to evaluate a model.

---

## Part 3: Train the Model

Now train a **logistic regression** model - the standard starting point for binary classification problems.

```sql
CREATE OR REPLACE MODEL `yourname_bq.model_returns`
OPTIONS (
  model_type           = 'logistic_reg',
  input_label_cols     = ['is_returned'],
  data_split_method    = 'AUTO_SPLIT',
  max_iterations       = 20,
  l2_reg               = 0.1
) AS
SELECT *
FROM `yourname_bq.returns_training_data`;
```

**What these options mean:**

| Option            | Value          | Meaning                                                          |
|-------------------|----------------|------------------------------------------------------------------|
| model_type        | `logistic_reg` | Binary classification model                                      |
| input_label_cols  | `is_returned`  | The column we are predicting                                     |
| data_split_method | `AUTO_SPLIT`   | BigQuery automatically holds back 20% for testing                |
| max_iterations    | `20`           | How many training rounds to run                                  |
| l2_reg            | `0.1`          | Regularisation - prevents the model overfitting to training data |

!!! note "Training takes 2–4 minutes."
    - While you wait, read Part 4 so you are ready to interpret the results.

You will see the model appear in your dataset in the left panel with a different icon - it is stored alongside your tables and views.

---

## Part 4: Evaluate the Model

Once training completes, evaluate how well the model performs on the held-back test data:

```sql
SELECT *
FROM ML.EVALUATE(MODEL `yourname_bq.model_returns`);
```

You will see several metrics. Here is how to read them:

| Metric        | What it means                                                  | Good value          |
|---------------|----------------------------------------------------------------|---------------------|
| **Precision** | Of all items predicted as returned, how many actually were?    | Higher is better    |
| **Recall**    | Of all items that were returned, how many did the model catch? | Higher is better    |
| **F1 Score**  | Balance between precision and recall                           | Closer to 1.0       |
| **ROC AUC**   | Overall ability to distinguish returned vs not returned        | > 0.7 is reasonable |
| **Log Loss**  | How confident the model is in its wrong predictions            | Lower is better     |

!!! info "For a returns prediction model, **recall** matters more than precision."
    - The business would rather flag a few extra orders for review (false positives) than miss actual returns (false negatives).
    - This trade-off is a business decision, not a technical one.

You can also look at the training progress:

```sql
SELECT *
FROM ML.TRAINING_INFO(MODEL `yourname_bq.model_returns`)
ORDER BY iteration;
```

!!! note "Watch how the loss decreases over iterations - this is the model learning."

---

## Part 5: What the Model Learned

*Understand What the Model Learned*

Which features had the most influence on predictions?

```sql
SELECT
  processed_input,
  weight
FROM ML.WEIGHTS(MODEL `yourname_bq.model_returns`)
ORDER BY ABS(weight) DESC
LIMIT 20;
```

!!! info "Explanation of the weights:"
    - Positive weights push the model towards predicting a return.
    - Negative weights push away from it.

!!! question "Which features matter most? Does this make business sense?"

---

## Part 6: Make Predictions

Now use the model to score new orders. Use recently shipped items - items where the outcome is not yet known:

```sql
SELECT
  oi.id                                         AS order_item_id,
  oi.order_id,
  p.name                                        AS product_name,
  p.category,
  oi.sale_price,
  u.country,
  pred.predicted_is_returned,
  ROUND(pred.predicted_is_returned_probs[OFFSET(1)].prob, 4) AS return_probability
FROM
  ML.PREDICT(
    MODEL `yourname_bq.model_returns`,
    (
      SELECT
        oi.id,
        oi.order_id,
        p.category,
        p.department,
        p.brand,
        ROUND(oi.sale_price, 2)                        AS sale_price,
        ROUND(p.cost, 2)                               AS product_cost,
        ROUND(oi.sale_price - p.cost, 2)               AS profit,
        ROUND(oi.sale_price / NULLIF(p.retail_price,0), 4) AS discount_ratio,
        u.age,
        u.gender,
        u.country,
        EXTRACT(MONTH FROM oi.created_at)              AS order_month,
        EXTRACT(DAYOFWEEK FROM oi.created_at)          AS order_day_of_week
      FROM `bigquery-public-data.thelook_ecommerce.order_items` oi
      JOIN `bigquery-public-data.thelook_ecommerce.products` p
        ON oi.product_id = p.id
      JOIN `bigquery-public-data.thelook_ecommerce.users` u
        ON oi.user_id = u.id
      WHERE oi.status = 'Shipped'
    )
  ) AS pred
JOIN `bigquery-public-data.thelook_ecommerce.order_items` oi ON pred.id = oi.id
JOIN `bigquery-public-data.thelook_ecommerce.products` p ON oi.product_id = p.id
JOIN `bigquery-public-data.thelook_ecommerce.users` u ON oi.user_id = u.id
ORDER BY return_probability DESC
LIMIT 50;
```

!!! note "Notice: `ORDER BY return_probability DESC`"
    - The top 50 rows are the shipped orders most likely to be returned.
    - A business might use this list to proactively contact customers 
    - Or to flag orders for warehouse teams

---

## Part 7: Save Predictions as a Table

In a real pipeline, you would save predictions back into the warehouse for dashboards and downstream use:

```sql
CREATE OR REPLACE TABLE `yourname_bq.returns_predictions` AS
SELECT
  pred.id                                       AS order_item_id,
  pred.predicted_is_returned,
  ROUND(pred.predicted_is_returned_probs[OFFSET(1)].prob, 4) AS return_probability,
  CASE
    WHEN pred.predicted_is_returned_probs[OFFSET(1)].prob >= 0.7 THEN 'High Risk'
    WHEN pred.predicted_is_returned_probs[OFFSET(1)].prob >= 0.4 THEN 'Medium Risk'
    ELSE 'Low Risk'
  END                                           AS risk_tier
FROM
  ML.PREDICT(
    MODEL `yourname_bq.model_returns`,
    (
      SELECT
        oi.id,
        p.category,
        p.department,
        p.brand,
        ROUND(oi.sale_price, 2)                        AS sale_price,
        ROUND(p.cost, 2)                               AS product_cost,
        ROUND(oi.sale_price - p.cost, 2)               AS profit,
        ROUND(oi.sale_price / NULLIF(p.retail_price,0), 4) AS discount_ratio,
        u.age,
        u.gender,
        u.country,
        EXTRACT(MONTH FROM oi.created_at)              AS order_month,
        EXTRACT(DAYOFWEEK FROM oi.created_at)          AS order_day_of_week
      FROM `bigquery-public-data.thelook_ecommerce.order_items` oi
      JOIN `bigquery-public-data.thelook_ecommerce.products` p
        ON oi.product_id = p.id
      JOIN `bigquery-public-data.thelook_ecommerce.users` u
        ON oi.user_id = u.id
      WHERE oi.status = 'Shipped'
    )
  ) AS pred;
```

Check the risk distribution:

```sql
SELECT
  risk_tier,
  COUNT(*) AS order_count,
  ROUND(AVG(return_probability) * 100, 1) AS avg_return_prob_pct
FROM `yourname_bq.returns_predictions`
GROUP BY risk_tier
ORDER BY avg_return_prob_pct DESC;
```

---

## Summary

| Concept            | Key Point                                                                      |
|--------------------|--------------------------------------------------------------------------------|
| BigQuery ML        | Train and predict in SQL - no data movement, no Python required                |
| Training data      | Label + features - quality of features matters more than model complexity      |
| AUTO_SPLIT         | BigQuery automatically splits data into training and test sets                 |
| Evaluation metrics | Accuracy alone is misleading - use precision, recall, F1, and AUC              |
| Predictions        | `ML.PREDICT` returns a probability score - you choose the threshold for action |
| Production pattern | Save predictions as a table - feed downstream dashboards and pipelines         |

---

## Stretch Tasks

1. **Improve the model:** Add `p.retail_price` and `o.num_of_item` as features. Does the AUC improve? Retrain with `CREATE OR REPLACE MODEL` to overwrite.

2. **Try a different model type:** Change `model_type` to `'boosted_tree_classifier'` - a more powerful algorithm. Compare its AUC and F1 score to logistic regression. Note that it will take longer to train.

3. **Threshold tuning:** The default prediction threshold is 0.5. Query `returns_predictions` to see how many orders are flagged at thresholds of 0.3, 0.5, and 0.7. What is the trade-off?

4. **Explainability:** Use `ML.EXPLAIN_PREDICT` instead of `ML.PREDICT` to see which features drove the prediction for each individual order item:

```sql
SELECT *
FROM ML.EXPLAIN_PREDICT(
  MODEL `yourname_bq.model_returns`,
  (SELECT * FROM `yourname_bq.returns_training_data` LIMIT 10),
  STRUCT(5 AS top_k_features)
);
```

---

*End of Day 4*
