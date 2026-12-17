# BigQuery ML - Part B: Evaluate the Model

!!! abstract "S10: Apply statistical methodologies to data analysis tasks."

You need `model_loss` from **Part A** - training must have finished. In every query, replace `yourname_dw` with your own dataset name.

---

## How Good Is It?

The model learned from 2014 to 2016. Now test it on **2017**, which it has never seen:

```sql
SELECT *
FROM ML.EVALUATE(
  MODEL `yourname_dw.model_loss`,
  (SELECT * FROM `yourname_dw.LossModelData` WHERE OrderYear = 2017)
);
```

### What you should see

Your numbers should be close to these:

| precision | recall | accuracy | f1_score | roc_auc |
|---|---|---|---|---|
| about 0.75 | over 0.90 | about 0.93 | about 0.83 | about 0.98 |

### How to read them

| Metric        | What it means                                                     |
|---------------|-------------------------------------------------------------------|
| **Precision** | Of the lines it flagged as a loss, how many really were?          |
| **Recall**    | Of the lines that really lost money, how many did it find?        |
| **Accuracy**  | How often was it right overall?                                   |
| **F1 score**  | One score that balances precision and recall. 1.0 is perfect      |
| **ROC AUC**   | How well it tells the two groups apart. 0.5 is guessing, 1.0 is perfect |

`log_loss` is there too: lower is better, and it's mainly used to compare two models.

### What that means

In 2017 there were 3,312 order lines, and 620 of them lost money.

- The model flags about **740** lines as "will lose money"
- About **570** of those really did: that is the **precision**, about 3 in every 4
- So it found about 570 of the 620 loss-making lines: that is the **recall**, more than 9 in every 10

### Is it better than guessing?

Always compare a model with the simplest guess you could make:

| On 2017 orders | Accuracy | Loss-making lines found |
|---|---|---|
| Always guess "no loss" | 81% | None |
| Your model | **about 93%** | **More than 9 in 10** |

!!! success "The point"
    - The model learned from three years of orders, and the pattern still held in the fourth
    - Don't judge a model on accuracy alone: 81% sounds good, but that guess never finds a single loss

!!! info "Precision or recall: which matters more?"
    - A **false alarm** costs someone a minute to check a sale that was fine
    - A **missed loss** costs real money
    - So here recall matters more. That is a business decision, not a technical one

---

## Stop here

Post your **recall** in the chat. Next: **Part C: Weights and Predictions**.
