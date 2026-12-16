# Lab 4.2: Evaluate the Model

You need `model_returns` from **Lab 4.1** - training must have finished. In every query, replace `yourname_bq` with your own dataset name.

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

## Stop here

Post your **recall** in the chat. Next: **Lab 4.3: Weights and Predictions**.
