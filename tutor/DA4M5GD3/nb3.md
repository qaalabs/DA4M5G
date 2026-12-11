## Notebook 3 - Load and query your warehouse in BigQuery

- Step 3 loads all seven tables, including staging (needed for Friday's tests). `WRITE_TRUNCATE` makes it safe to re-run
- As tables load, have learners open https://console.cloud.google.com/bigquery in another tab and watch them appear
- Step 4: the `run()` helper sets their dataset as the default, so the SQL reads like Tuesday's (`FROM FACTOrderItem`). Tuesday's final-check query runs unchanged in BigQuery
- Task 1: four SQL questions. Many learners are not confident with SQL - pair them up if needed. Question 4 (days to ship by ship mode) is a stretch
- Paste the solutions from `solutions/nb3.txt`
- Step 5: the console. Explorer tree, schema / details / preview tabs, a query with the full `project.dataset.table` name
