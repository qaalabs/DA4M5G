# Day 4: BigQuery - Trainer Notes

---

## Before the Day

### GCP Setup Checklist
- [ ] Grant the Google Group `roles/bigquery.user` (to create datasets)
- [ ] Confirm existing roles: `BigQuery Data Editor`, `BigQuery Job User`, `BigQuery Read Session User`
- [ ] Verify you can access `bigquery-public-data.thelook_ecommerce` in the console
- [ ] Set a billing budget alert at £5-10 for peace of mind (GCP Billing → Budgets & Alerts)
- [ ] Have the BigQuery console URL ready to share: https://console.cloud.google.com/bigquery

### Know Your Learners
- They built a snowflake schema (Day 1) and the Superstore star schema (Day 2) in SQL Server, then rebuilt the same star schema in Colab and loaded it into their own BigQuery dataset `yourname_dw` (Day 3)
- SQL confidence varies a lot - some will not be confident writing joins
- They met the BigQuery console on Day 3: their own warehouse at the end of Notebook 3, then Lab 1 (console and cost)
- They are all in the same GCP project. Labs 2 and 4 (and Lab 3's materialized view) use a sandbox dataset `yourname_bq`, created at the start of Lab 2; Lab 3 uses their warehouse `yourname_dw`

---

## Day Overview (Paste into Welcome Slide)

| Time | Session | Lab |
|------|---------|-----|
| 9:30 | Welcome | Day overview |
| 9:40 | Session 1 | Lab 2 - Partitioning & Clustering |
| 10:40 | Break | |
| 11:00 | Session 2 | Lab 2 debrief, then Lab 3 - A Reporting Layer on Your Warehouse (to Cube1) |
| 12:20 | Lunch | |
| 13:20 | Session 3 | Lab 3 - Cube2, Cube3 and materialized views |
| 14:30 | Break | |
| 14:50 | Session 4 | Lab 4 - BigQuery ML |
| 15:50 | Wrap-up | Daily wrap |

---

## Welcome (9:30-9:40)

- Recap Days 1-3: SSMS snowflake → Superstore star schema → the same warehouse in BigQuery via Colab (`yourname_dw`)
- Today stays entirely in the **BigQuery console** - no Colab
- Key theme for the day: **BigQuery charges by bytes scanned, not by rows returned** - this drives every decision in Labs 1 and 2
- Remind them to create their dataset named `yourname_bq` at the start of Lab 2

---

## Lab 1 - Console & Cost Awareness (run on Day 3)

**Watch out for:**
- Learners clicking **Preview** on a table and assuming it ran a query - Preview is free, it does not scan data
- `SELECT *` habit from SQL Server - this is the first thing to challenge today
- The `LIMIT` misconception - most learners assume LIMIT reduces cost. Let them discover this themselves in Query 1 vs Query 2

**Good discussion points:**
- After Query 1 vs Query 2: *"Why does BigQuery scan more data even though we got the same 10 rows?"* - columnar storage explanation
- The cost table exercise is a good anchor: get a few learners to share their numbers
- `INFORMATION_SCHEMA.JOBS_BY_USER` is a favourite - they can see their own query history in real time

**Timing:**
- Parts 1-3 should take 40-45 mins
- Parts 4-5 are lighter - fine if fast finishers get there and others don't
- Stretch tasks are genuinely stretching - don't worry if nobody reaches them

---

## Lab 2 - Partitioning & Clustering

**Watch out for:**
- The `CREATE TABLE ... AS SELECT` step takes 30-60 seconds - warn them so they don't think it has hung
- **Partition pruning breaking** (Part 3) is the most important concept - make sure everyone runs both Query C and Query D and sees the difference
- Why Query D doesn't prune - keep it simple: *"once the date is text, BigQuery can't tell which partitions to read"*. Not every function breaks pruning: `TIMESTAMP_TRUNC(created_at, MONTH)` was tested on 2026-12-16 and does prune (9.65 KB for one month, against 1.38 MB for the whole column)

**Good discussion points:**
- After filling in the comparison table: ask a few learners to share their numbers - the difference between unpartitioned and partitioned is always striking
- *"When would you NOT partition?"* - very small tables, or tables that are always queried in full. Good to get them thinking critically
- The library analogy (floors by genre, books sorted by author) lands well if they need a non-technical explanation

**Timing:**
- Parts 1-4 run before the morning break, the debrief after it
- Parts 5-6 are for faster learners
- The stretch task about `require_partition_filter` is worth flagging verbally - it is commonly used in production to prevent accidental full-table scans

---

## Lab 3 - A Reporting Layer on Your Warehouse

**Context to set at 11:10:**
- This is DA4M5 Activity 4 (reporting cubes) on their own warehouse, `yourname_dw`. Check everyone has the seven tables from Wednesday; anyone missing them re-runs Notebook 3
- Draw the architecture before they start: staging → warehouse → reporting layer (cubes) → reporting tool
- "Why build a warehouse at all? For reporting." The tool reads cubes, not the fact table

**Watch out for:**
- Forgetting to replace `yourname_dw` with their own dataset name - the most common error
- Task 1: the spec as written gives 4,904 rows; with Year and Customer_SK added, 4,983 (the hint explains why)
- Task 2: 3,856 rows both ways, but BigQuery's `EXTRACT(WEEK)` starts at week 0 and dimDate (SQL Server rules) at week 1 - a good illustration of why dimDate exists
- The materialized view (Part 5) takes 1-2 minutes to build the first time - normal, not broken
- SELECT A vs SELECT B: on 9,994 rows there is no visible speed difference. Be honest about it; the point is scale (Lab 1's bytes)

**Good discussion points:**
- "Your query on staging gave the same answer - so why build the warehouse and the cubes?"
- "Where have you seen business logic encoded in the wrong place?" - spreadsheets with hidden formulas, two reports giving different numbers
- "If a dashboard refreshes every hour, how fresh does the data need to be?" (materialized views)

**Timing:**
- Parts 1-4 are must-complete: Cube1, Cube2 and Cube3 are tested on Friday and used for Friday's reports
- Part 5 (materialized view, on Lab 2's `order_items_baseline`) can become a demo if time is short
- Stretch tasks are for fast finishers

---

## Lab 4 - BigQuery ML

**Set the scene before they start:**
- This is intentionally a taster - ML is a deep field. The point is to show that **as a data analyst you can build and use a model without leaving SQL**
- The business problem (predicting returns) is realistic - this kind of model exists in real e-commerce companies

**Watch out for:**
- Model training takes **2-4 minutes** - warn them explicitly, otherwise they will assume it has failed. Tell them to read Part 4 while they wait
- Expect a weak model: `thelook` is made-up data. `auto_class_weights` stops it predicting "not returned" for nearly everything, but it is no better than a coin toss. Tested 2026-12-16: recall 0.49, precision 0.20, accuracy 0.51, ROC AUC 0.50 (without the setting: recall 0.0, accuracy 0.80, ROC AUC 0.50). Precision of 0.20 is what you would get by flagging items at random, because 20% are returns
- The prediction query in Part 6 is long - reassure them they do not need to memorise it, it is a template
- `predicted_is_returned_probs[OFFSET(1)].prob` looks odd - explain briefly: BQML returns an array of probabilities for each class, `OFFSET(1)` gets the probability for class `1` (returned)
- Some learners will want to dive deep into the ML theory - acknowledge it is interesting and point them towards Google's ML Crash Course, but keep the lab moving

**Good discussion points:**
- After Part 2 class balance check: *"If about 80% of items are not returned, what accuracy would a model get by always predicting 'not returned'?"* - introduces why accuracy alone is misleading
- After Part 5 (model weights): *"Does this make sense to you as a business person? Are there any surprises?"*
- Part 7 (risk tiers) is a good closer: *"Who in the business would consume this table? What would they do with it?"*

**Timing:**
- Parts 1-4 are essential - get everyone through training and evaluation
- Parts 5-7 are the payoff - aim to get there but Part 7 can be a demo if time is tight
- Stretch task 2 (`boosted_tree_classifier`) is a good one for fast finishers - the contrast with logistic regression is instructive

---

## Wrap-up (15:50-16:00)

**Key messages to land:**
1. BigQuery charges by bytes scanned - column selection and partitioning are your main levers
2. A reporting layer of views (cubes) sits between the warehouse and the reporting tool; materialized views store summaries for speed
3. BigQuery ML puts simple models within reach of SQL - no Python needed

**Preview for Day 5:**
- Tomorrow: test your own warehouse and cubes against staging (DA4M5 Activity 5), then build reports on the cubes in Looker Studio
- Keep `yourname_dw` and its cubes - tomorrow depends on them
- Good bridge question: *"What was easier in BigQuery today vs SSMS on Days 1-2? What was harder?"*

---

## Common Questions & Answers

**"Is BigQuery only for Google Cloud?"**
Yes - it is a GCP-managed service. Microsoft has Fabric (and Synapse Analytics before it), AWS has Redshift.

**"How does this compare to what we did in Colab?"**
Colab used Python (pandas/BigQuery client library) to interact with BigQuery programmatically. Today you are using the console directly - same underlying service, different interface.

**"Can BigQuery connect to other tools?"**
Yes - Looker Studio, Power BI, Tableau, dbt, and many others connect natively to BigQuery.

**"Is BigQuery ML production-ready?"**
Yes for straightforward models. For complex deep learning or custom architectures, teams typically use Vertex AI - but BQML is widely used in production for exactly the kind of classification model they built today.

**"What is the difference between a view and a stored procedure?"**
A view is a saved SELECT query - read only. A stored procedure (BigQuery calls them procedures) can contain INSERT, UPDATE, DELETE, and control flow logic. BigQuery supports both.
