# Day 4: BigQuery - Trainer Notes

---

## Before the Day

### GCP Setup Checklist
- [ ] Grant the Google Group `roles/bigquery.user` (to create datasets)
- [ ] Confirm existing roles: `BigQuery Data Editor`, `BigQuery Job User`, `BigQuery Read Session User`
- [ ] Verify you can access `bigquery-public-data.thelook_ecommerce` in the console
- [ ] Set a billing budget alert at £5–10 for peace of mind (GCP Billing → Budgets & Alerts)
- [ ] Have the BigQuery console URL ready to share: https://console.cloud.google.com/bigquery

### Know Your Learners
- They have built snowflake and star schemas in SSMS (Day 1) and star schema in BigQuery via Colab (Days 2–3)
- They are comfortable with SQL
- They have NOT used the BigQuery console UI directly before
- They will all be in the same GCP project - each creates their own dataset (`yourname_bq`)

---

## Day Overview (Paste into Welcome Slide)

| Time | Session | Lab |
|------|---------|-----|
| 9:30 | Welcome | Day overview |
| 9:40 | Session 1 | Lab 1 - Console & Cost Awareness |
| 10:40 | Break | |
| 11:00 | Session 2 | Lab 2 - Partitioning & Clustering |
| 12:10 | Lunch | |
| 13:20 | Session 3 | Lab 3 - Views & Materialized Views |
| 14:30 | Break | |
| 14:50 | Session 4 | Lab 4 - BigQuery ML |
| 15:50 | Wrap-up | Daily wrap |

---

## Welcome (9:30–9:40)

- Recap Days 1–3: SSMS → star schema → BigQuery via Colab
- Today stays entirely in the **BigQuery console** - no Colab
- Key theme for the day: **BigQuery charges by bytes scanned, not by rows returned** - this drives every decision in Labs 1 and 2
- Remind them to create their dataset named `yourname_bq` at the start of Lab 1

---

## Lab 1 - Console & Cost Awareness

**Watch out for:**
- Learners clicking **Preview** on a table and assuming it ran a query - Preview is free, it does not scan data
- `SELECT *` habit from SQL Server - this is the first thing to challenge today
- The `LIMIT` misconception - most learners assume LIMIT reduces cost. Let them discover this themselves in Query 1 vs Query 2

**Good discussion points:**
- After Query 1 vs Query 2: *"Why does BigQuery scan more data even though we got the same 10 rows?"* - columnar storage explanation
- The cost table exercise is a good anchor: get a few learners to share their numbers
- `INFORMATION_SCHEMA.JOBS_BY_USER` is a favourite - they can see their own query history in real time

**Timing:**
- Parts 1–3 should take 40–45 mins
- Parts 4–5 are lighter - fine if fast finishers get there and others don't
- Stretch tasks are genuinely stretching - don't worry if nobody reaches them

---

## Lab 2 - Partitioning & Clustering

**Watch out for:**
- The `CREATE TABLE ... AS SELECT` step takes 30–60 seconds - warn them so they don't think it has hung
- **Partition pruning breaking** (Part 3) is the most important concept - make sure everyone runs both Query C and Query D and sees the difference
- Learners may get confused about why `TIMESTAMP_TRUNC` breaks pruning - keep the explanation simple: *"BigQuery needs to see the column on its own, not wrapped in anything"*

**Good discussion points:**
- After filling in the comparison table: ask a few learners to share their numbers - the difference between unpartitioned and partitioned is always striking
- *"When would you NOT partition?"* - very small tables, or tables that are always queried in full. Good to get them thinking critically
- The library analogy (floors by genre, books sorted by author) lands well if they need a non-technical explanation

**Timing:**
- Parts 1–4 fit the 70 mins comfortably
- Parts 5–6 are for faster learners
- The stretch task about `require_partition_filter` is worth flagging verbally - it is commonly used in production to prevent accidental full-table scans

---

## Lab 3 - Views & Materialized Views

**Context to set after lunch:**
- This lab is about building the **reporting layer** - the layer that sits between the warehouse tables and the business users
- Connect it back to Days 1–2: they built the tables, now they are building what analysts actually query
- The architecture diagram in Part 6 is a good thing to draw on a whiteboard before they start

**Watch out for:**
- Materialized views have **SQL restrictions** - no JOINs across datasets, limited functions. The lab uses `thelook_ecommerce` (one dataset) so this is fine, but learners may try variations that fail. The error messages are not always obvious
- The materialized view takes 1–2 minutes to build the first time - normal, not broken
- `NULLIF(p.cost, 0)` in the profit margin calculation - worth explaining why: division by zero protection

**Good discussion points:**
- *"Where have you seen business logic encoded in the wrong place?"* - gets them thinking about spreadsheets with hidden formulas, reports that give different numbers
- The staleness discussion (Part 5) is a real trade-off: *"If a dashboard refreshes every hour, how fresh does the data need to be?"*
- Part 4 (smart matching / automatic query rewriting) often surprises people - it may or may not trigger, but worth showing the Execution Details tab regardless

**Timing:**
- Parts 1–3 are the core - prioritise these
- Parts 4–5 are interesting but not essential
- Part 6 is a nice wrap-up to the session - the `vw_monthly_performance` query gives them something satisfying to end on

---

## Lab 4 - BigQuery ML

**Set the scene before they start:**
- This is intentionally a taster - ML is a deep field. The point is to show that **as a data engineer you can build and deploy a model without leaving SQL**
- The business problem (predicting returns) is realistic - this kind of model exists in real e-commerce companies

**Watch out for:**
- Model training takes **2–4 minutes** - warn them explicitly, otherwise they will assume it has failed. Tell them to read Part 4 while they wait
- The prediction query in Part 6 is long - reassure them they do not need to memorise it, it is a template
- `predicted_is_returned_probs[OFFSET(1)].prob` looks odd - explain briefly: BQML returns an array of probabilities for each class, `OFFSET(1)` gets the probability for class `1` (returned)
- Some learners will want to dive deep into the ML theory - acknowledge it is interesting and point them towards Google's ML Crash Course, but keep the lab moving

**Good discussion points:**
- After Part 2 class balance check: *"If 85% of items are not returned, what accuracy would a model get by always predicting 'not returned'?"* - introduces why accuracy alone is misleading
- After Part 5 (model weights): *"Does this make sense to you as a business person? Are there any surprises?"*
- Part 7 (risk tiers) is a good closer: *"Who in the business would consume this table? What would they do with it?"*

**Timing:**
- Parts 1–4 are essential - get everyone through training and evaluation
- Parts 5–7 are the payoff - aim to get there but Part 7 can be a demo if time is tight
- Stretch task 2 (`boosted_tree_classifier`) is a good one for fast finishers - the contrast with logistic regression is instructive

---

## Wrap-up (15:50–16:00)

**Key messages to land:**
1. BigQuery charges by bytes scanned - column selection and partitioning are your main levers
2. Views and materialized views are how you build a clean reporting layer
3. BigQuery ML means data engineers can contribute to ML pipelines without Python

**Preview for Day 5:**
- Tomorrow: MS Fabric - Microsoft's answer to the modern data lakehouse
- Same concepts (data warehouse, schemas, reporting layer) - different platform
- Good bridge question: *"What was easier in BigQuery today vs SSMS on Days 1–2? What was harder?"*

---

## Common Questions & Answers

**"Is BigQuery only for Google Cloud?"**
Yes - it is a GCP-managed service. Azure has Synapse Analytics, AWS has Redshift. MS Fabric (Day 5) is Microsoft's equivalent.

**"How does this compare to what we did in Colab?"**
Colab used Python (pandas/BigQuery client library) to interact with BigQuery programmatically. Today you are using the console directly - same underlying service, different interface.

**"Can BigQuery connect to other tools?"**
Yes - Looker Studio, Power BI, Tableau, dbt, and many others connect natively to BigQuery.

**"Is BigQuery ML production-ready?"**
Yes for straightforward models. For complex deep learning or custom architectures, teams typically use Vertex AI - but BQML is widely used in production for exactly the kind of classification model they built today.

**"What is the difference between a view and a stored procedure?"**
A view is a saved SELECT query - read only. A stored procedure (BigQuery calls them procedures) can contain INSERT, UPDATE, DELETE, and control flow logic. BigQuery supports both.
