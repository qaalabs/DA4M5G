# Lab 4.2: Evaluate the Model

!!! abstract "S10: Apply statistical methodologies to data analysis tasks."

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

### What you should see

Your numbers should be close to these:

| precision | recall | accuracy | f1_score | log_loss | roc_auc |
|---|---|---|---|---|---|
| 0.20 | 0.49 | 0.51 | 0.28 | 0.69 | 0.50 |

### What that means

Imagine 100 items. 20 of them were returned.

- The model flags about **49** items as "will be returned"
- Only about **10** of those 49 really were: that is the **precision**, 0.20
- It found 10 of the 20 returns and missed the other 10: that is the **recall**, 0.49
- Counting both kinds of right answer, it got about 51 of the 100 right: that is the **accuracy**, 0.51

### Is it any good?

**No. It is no better than tossing a coin.**

- 20% of all items are returned. If you flagged items at random, 20% of them would be returns too. The model does no better than that
- A ROC AUC of 0.50 says the same thing: 0.5 is guessing, 1.0 is perfect

**Why?** `thelook_ecommerce` is made-up data. Price, category and age don't really affect who returns what, so there is no pattern to find. You did nothing wrong.

### Would always guessing "not returned" be better?

| | Accuracy | Returns found |
|---|---|---|
| Always guess "not returned" | **80%** | **None** |
| Your model | 51% | About half |

The 80% looks better, but it never finds a single return, which was the whole job.

!!! success "The point"
    - **Never trust accuracy on its own.** Ask what you would get by always guessing the same answer
    - **Finding out that a model isn't good enough is a useful result.** It stops the business acting on bad predictions

### Training progress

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
