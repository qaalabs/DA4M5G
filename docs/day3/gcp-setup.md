# Day 3 GCP setup (trainer)

Do these before the delivery week, not on the morning. Notebook 3 (13:40) and the BigQuery console session (14:50) fail without them.

## Before the week

- `QAADA4/M5G` is pushed: the Colab links open the current notebooks
- GCP project `ingwane-da4m5`: billing linked, BigQuery API enabled
- The learners' Google group has BigQuery User, Data Editor, Job User and Read Session User on the project, The learners are added to the group on Day 3: emails collected at the welcome, added in the morning break, checked at 11:00. Add them before the week if you already have them. BigQuery User is the one that lets them create their own dataset
- Run Notebook 3 end to end with a learner-style account (not the project owner, who has every permission): sign-in, `yourname_dw` created, seven tables loaded
- With the same account, a query on `bigquery-public-data.thelook_ecommerce` runs (the console and cost page)
- Delete the test datasets afterwards, and any old `*_dw`/`*_bq` datasets from earlier cohorts

## After the week

- Delete the learners' `*_dw` and `*_bq` datasets and remove the cohort from IAM
- Never delete the project: its ID can't be reused
