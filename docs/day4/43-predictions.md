# Lab 4.3: Weights and Predictions

You need `model_returns` from **Lab 4.1**. In every query, replace `yourname_bq` with your own dataset name.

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

To use predictions in a report, save them as a table in the warehouse. A dashboard in Looker Studio or Tableau can then read them like any other table:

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
| Using predictions  | Save them as a table - dashboards and reports read them like any other table   |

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
