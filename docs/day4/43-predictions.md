# BigQuery ML - Part C: Weights and Predictions

!!! abstract "S13: Use a range of analytical techniques such as data mining, time series forecasting and modelling techniques to identify and predict trends and patterns in data."

You need `model_loss` from **Part A**. In every query, replace `yourname_dw` with your own dataset name.

---

## What the Model Learned

Which features push an order line towards a loss?

```sql
SELECT
  w.processed_input                         AS feature,
  cat.category,
  ROUND(COALESCE(cat.weight, w.weight), 2)  AS feature_weight
FROM ML.WEIGHTS(MODEL `yourname_dw.model_loss`) AS w
LEFT JOIN UNNEST(w.category_weights) AS cat ON TRUE
WHERE w.processed_input != '__INTERCEPT__'
ORDER BY feature_weight DESC;
```

- A **positive** weight pushes towards a loss, a **negative** weight pushes away from it
- **Discount** should be at the top, by a long way

??? question "Does that make business sense? Check it against the real data"
    ```sql
    SELECT
      Discount,
      COUNT(*)                     AS order_lines,
      ROUND(AVG(is_loss) * 100, 1) AS pct_loss
    FROM `yourname_dw.LossModelData`
    GROUP BY Discount
    ORDER BY Discount;
    ```

    Yes. With no discount, **no** order line lost money. At 20% off, about 1 in 7 did. At 30% off it was 9 in 10, and from 45% off it was **every** line.

---

## Ask "What If?"

This is where a model beats a report. You can ask it about a sale that hasn't happened yet.

A customer wants 3 chairs. How big a discount can you offer?

```sql
SELECT
  Discount,
  predicted_is_loss,
  ROUND((SELECT prob FROM UNNEST(predicted_is_loss_probs) WHERE label = 1), 2) AS loss_score
FROM ML.PREDICT(
  MODEL `yourname_dw.model_loss`,
  (
    SELECT
      'Chairs'         AS ProductSubCategory,
      'Consumer'       AS CustomerSegment,
      'West'           AS Region,
      'Standard Class' AS ShipMode,
      Discount,
      3                AS Qty
    FROM UNNEST([0.0, 0.1, 0.2, 0.3, 0.4, 0.5]) AS Discount
  )
)
ORDER BY Discount;
```

| Column | Meaning |
|---|---|
| `predicted_is_loss` | The model's answer: 1 = will lose money, 0 = won't |
| `loss_score` | The score behind the answer, from 0 to 1. Above 0.5 becomes a 1 |

You should see the answer change from 0 to 1 at about **20%** off.

!!! tip "Try it"
    Change `'Chairs'` to `'Binders'` or `'Phones'`. Can you offer a bigger discount before the answer changes?

---

## Save Predictions as a Table

Now score every 2017 order line and save the result. A dashboard in Data Studio or Tableau can read it like any other table:

```sql
CREATE OR REPLACE TABLE `yourname_dw.LossPredictions` AS
WITH scored AS (
  SELECT
    Fact_SK,
    is_loss,
    ProductSubCategory,
    Region,
    Discount,
    (SELECT prob FROM UNNEST(predicted_is_loss_probs) WHERE label = 1) AS loss_score
  FROM ML.PREDICT(
    MODEL `yourname_dw.model_loss`,
    (SELECT * FROM `yourname_dw.LossModelData` WHERE OrderYear = 2017)
  )
)
SELECT
  *,
  CASE
    WHEN loss_score >= 0.9 THEN 'High Risk'
    WHEN loss_score >= 0.5 THEN 'Medium Risk'
    ELSE 'Low Risk'
  END AS risk_tier
FROM scored;
```

2017 is over, so you can check each risk tier against **what really happened**:

```sql
SELECT
  r.risk_tier,
  COUNT(*)                       AS order_lines,
  ROUND(AVG(r.is_loss) * 100, 1) AS pct_really_lost_money,
  ROUND(SUM(f.Profit), 0)        AS real_profit
FROM `yourname_dw.LossPredictions` r
JOIN `yourname_dw.FACTOrderItem` f ON r.Fact_SK = f.Fact_SK
GROUP BY r.risk_tier
ORDER BY pct_really_lost_money DESC;
```

You should see something close to this:

| risk_tier | order_lines | pct_really_lost_money | real_profit |
|---|---|---|---|
| High Risk | about 450 | about 98% | about -$47,000 |
| Medium Risk | about 300 | about 40% | close to 0 |
| Low Risk | about 2,550 | about 2% | about +$141,000 |

!!! question "Who in the business would use this table, and what would they do with it?"

!!! success "The point"
    - The High Risk lines lost about $47,000 in one year, and the model could have flagged them **before** the sale
    - The steps are the same with your own organisation's data: train, evaluate, predict, save as a table, report on it

!!! note "A pattern is not a guarantee"
    The model shows that big discounts and losses go together. It can't say what would happen if you stopped offering them: some customers might not buy at all. That decision still needs a person.

---

## Summary

| Concept            | Key Point                                                                      |
|--------------------|--------------------------------------------------------------------------------|
| BigQuery ML        | Train and predict in SQL - no data movement, no Python required                |
| Training data      | Label + features. Only use features you would know at the time                 |
| Testing            | Keep some data back, e.g. the latest year, and test the model on it            |
| Evaluation metrics | Compare with the simplest guess, and look at precision and recall too          |
| Predictions        | `ML.PREDICT` scores past rows, new rows or "what if" rows                      |
| Using predictions  | Save them as a table - dashboards and reports read them like any other table   |

---

## Stretch Tasks

1. **Move the threshold:** Lines scoring 0.5 or more count as a loss. Using `LossPredictions`, count how many lines are flagged at 0.3, 0.5 and 0.9, and how many of those really lost money. Which would you choose?

2. **Take the best feature away:** Train a second model, `model_loss_no_discount`, without `Discount`. Evaluate it on 2017. How much worse is it?

3. **Explain each prediction:** `ML.EXPLAIN_PREDICT` shows which features drove the answer for each order line:

```sql
SELECT *
FROM ML.EXPLAIN_PREDICT(
  MODEL `yourname_dw.model_loss`,
  (SELECT * FROM `yourname_dw.LossModelData` WHERE OrderYear = 2017 LIMIT 10),
  STRUCT(3 AS top_k_features)
);
```

---

*End of Day 4*
