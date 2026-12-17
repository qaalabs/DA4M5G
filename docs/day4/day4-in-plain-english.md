# Day 4 in Plain English

Everything from today on one page. Keep it.

---

## The Day in Three Sentences

1. **Read less data, pay less.** BigQuery charges for the data a query reads.
2. **Add up once, reuse many times.** Reports should read ready-made summaries, not every order line.
3. **Check a prediction before you trust it.** A model always gives you an answer, even when it's guessing.

---

## Partitioning: Read Less Data

**The idea:** a partitioned table is split up by date, like a filing cabinet with one drawer per day. Ask for one day and BigQuery opens one drawer.

| The question | The table | Data read |
|---|---|---|
| Orders on 1 January 2023 | Not partitioned | 7.29 MB |
| Orders on 1 January 2023 | Partitioned by date | 1.64 KB |

Same answer, thousands of times less data.

**The catch:** you must filter on the date **as a date**. Turn it into text first and BigQuery opens every drawer:

| How you filter January to March 2023 | Data read |
|---|---|
| As a date | 30.34 KB |
| As text | 1.38 MB |

**Clustering** sorts what's inside each drawer, so BigQuery can skip even more.

**At work:** before you query a big table, look at its **Details** tab. If it's partitioned, filter on that column.

---

## Cubes: Add Up Once, Reuse Many Times

**The idea:** a **cube** is a summary with the totals already worked out, such as sales by region and year. You save it once, and every report reads it.

| Word | Plain English |
|---|---|
| **Dimension** | What you report by: region, year, category |
| **Measure** | The number you add up: sales, quantity |
| **Cube** | The totals for every combination |
| **View** | A saved query. It runs again each time you use it |
| **Materialized view** | A saved **result**. Quicker and cheaper to read |

The daily revenue report read **2.76 MB** from the table, but only **66.91 KB** from the materialized view.

**Why bother?** If everyone writes their own query, two reports can show two different totals. With one cube, everyone gets the same number.

**If the SQL was hard:** that's fine. The idea matters more than the joins. There's a picture in [What Is a Cube?](what-is-a-cube.md)

---

## BigQuery ML: Predict Before It Happens

**The idea:** a report tells you what **has** happened. A model predicts what **might** happen. You built one with SQL, on your own warehouse: will this order line lose money?

**What happened:** the model learned from 2014 to 2016, then predicted 2017, a year it had never seen.

| On 2017 orders | Right overall | Loss-making lines found |
|---|---|---|
| Always guess "no loss" | 81% | None |
| Your model | About 93% | More than 9 in 10 |

**What it learned:** big discounts lose money. You can ask it "what if we offered 20% off?" before you agree the sale.

**When someone shows you a model, ask:**

1. What would you get by always guessing the same answer?
2. How many of the things we care about did it find?
3. Was it tested on data it had never seen?

You don't need to build models to ask those questions.

---

## Tomorrow

You test your own warehouse and cubes, then build a report on them in Data Studio.

**Don't delete** `Cube1`, `Cube2`, `Cube3` or anything else in your `_dw` dataset.
