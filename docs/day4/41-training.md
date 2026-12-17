# BigQuery ML - Part A: Prepare and Train

!!! abstract "S11: Apply predictive analytics in the collation and use of data."

## Learning Objectives

By the end of BigQuery ML (Parts A to C) you will be able to:

- Explain what BigQuery ML is and why it matters for data analysts
- Prepare a training dataset from your own warehouse using SQL
- Train a classification model entirely inside BigQuery
- Evaluate the model on a year of orders it has never seen
- Use the model to make predictions and test "what if" questions

---

## Background

Traditionally, machine learning required:

1. Exporting data from the warehouse
2. A data scientist writing Python (pandas, scikit-learn)
3. Training a model on a separate compute platform
4. Importing predictions back into the warehouse

**BigQuery ML removes all of that.** You train, evaluate and predict entirely in SQL. The model lives in your dataset, next to your tables and cubes.

For a data analyst, this matters because:

- You can go from describing what **has** happened to predicting what **will** happen, with the skill you already have: SQL
- You don't need to move the data anywhere - it stays in the warehouse
- The predictions are just another table you can report on

---

## The Business Problem

Superstore made a profit of about $286,000 over four years. But some order lines **lost** money: about $156,000 in total.

The sales team wants to know: **will this order line lose money?** If they know before they agree the sale, they can do something about it.

This is a **classification problem**: for each order line, predict yes or no.

!!! warning "Use your own dataset"
    In every query below, replace `yourname_dw` with your own warehouse dataset, e.g. `sarah_dw`. It's the one you loaded on Wednesday and built your cubes on.

---

## Target Variable

First, look at what you are predicting. An order line lost money if its `Profit` is below zero.

```sql
SELECT
  IF(Profit < 0, 1, 0)                                AS is_loss,
  COUNT(*)                                            AS order_lines,
  ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER (), 1)  AS pct,
  ROUND(SUM(Profit), 0)                               AS total_profit
FROM `yourname_dw.FACTOrderItem`
GROUP BY is_loss
ORDER BY is_loss;
```

??? question "How many order lines lost money? What percentage is that?"
    - 1,871 of the 9,994 order lines
    - That is 18.7%, nearly 1 in 5

`is_loss` is the **label**: `1` if the line lost money, `0` if it didn't.

---

## Training Dataset

The model also needs **features**: columns that might help it predict the label. Use things the sales team knows **before** they agree the sale:

- The **product** sub-category
- The **customer's** segment and region
- The **ship mode**
- The **discount** and the **quantity**

Your star schema has all of them. Join the fact table to its dimensions, as you did for the cubes:

```sql
CREATE OR REPLACE TABLE `yourname_dw.LossModelData` AS
SELECT
  f.Fact_SK,
  d.Year AS OrderYear,

  -- Label: what we are predicting
  IF(f.Profit < 0, 1, 0) AS is_loss,

  -- Features: what we know before the sale
  p.ProductSubCategory,
  c.CustomerSegment,
  g.Region,
  s.ShipMode,
  f.Discount,
  f.Qty
FROM `yourname_dw.FACTOrderItem` f
JOIN `yourname_dw.dimProduct`  p ON f.Product_SK   = p.Product_SK
JOIN `yourname_dw.dimCustomer` c ON f.Customer_SK  = c.Customer_SK
JOIN `yourname_dw.dimGeog`     g ON f.Geog_SK      = g.Geog_SK
JOIN `yourname_dw.dimShipMode` s ON f.ShipMode_SK  = s.ShipMode_SK
JOIN `yourname_dw.dimDate`     d ON f.OrderDate_SK = d.Date_SK;
```

!!! note "Why isn't `Profit` a feature?"
    Because it **is** the answer. Nobody knows the profit before the sale, so a model that used it would look perfect and be no help to anyone.

Check how many rows you have for each year:

```sql
SELECT
  OrderYear,
  COUNT(*)                     AS order_lines,
  ROUND(AVG(is_loss) * 100, 1) AS pct_loss
FROM `yourname_dw.LossModelData`
GROUP BY OrderYear
ORDER BY OrderYear;
```

We train on **2014 to 2016** (6,682 rows) and keep **2017** (3,312 rows) back. Then we can test the model on a year it has never seen.

---

## Train the Model

Now train a **logistic regression** model, the standard starting point for yes/no predictions.

```sql
CREATE OR REPLACE MODEL `yourname_dw.model_loss`
OPTIONS (
  model_type         = 'logistic_reg',
  input_label_cols   = ['is_loss'],
  auto_class_weights = TRUE,
  data_split_method  = 'NO_SPLIT',
  max_iterations     = 20,
  early_stop         = FALSE
) AS
SELECT
  is_loss,
  ProductSubCategory, CustomerSegment, Region, ShipMode, Discount, Qty
FROM `yourname_dw.LossModelData`
WHERE OrderYear < 2017;
```

**What these options mean:**

| Option             | Value          | Meaning                                                           |
|--------------------|----------------|-------------------------------------------------------------------|
| model_type         | `logistic_reg` | A yes/no prediction model                                         |
| input_label_cols   | `is_loss`      | The column we are predicting                                      |
| auto_class_weights | `TRUE`         | Gives the rarer loss-making lines as much weight as the others    |
| data_split_method  | `NO_SPLIT`     | Train on every row we give it - we have kept 2017 back ourselves  |
| max_iterations     | `20`           | How many training rounds to run                                   |
| early_stop         | `FALSE`        | Run all 20 rounds                                                 |

!!! note "Training can take a few minutes."
    While you wait: 81% of the 2017 lines did **not** lose money. How accurate would you be if you always guessed "no loss"?

The model appears in your dataset in the left panel, next to your tables and cubes. Click **Refresh** if you can't see it.

---

## Stop here

In the chat, post the **percentage of order lines that lost money** (from **Target Variable**). Then check your model has started training. We evaluate it together in **Part B**.
