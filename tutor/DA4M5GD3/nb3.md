## Notebook 3 - Load and query your warehouse in BigQuery

- Steps 1-4, then Task 1. Step 3 loads all seven tables, including staging (needed for Friday's tests). `WRITE_TRUNCATE` makes it safe to re-run
- As tables load, have learners open https://console.cloud.google.com/bigquery in another tab and watch them appear
- Step 4: the `run()` helper sets their dataset as the default, so the SQL reads like Tuesday's (`FROM FACTOrderItem`)
- Checkpoint at 10 min: "type how many tables are in your `_dw` dataset" (7). Sign-in or role problems show up here
- Task 1: four SQL questions. Anyone stuck pastes the solution from `solutions/nb3.txt` - the answers come at NB3-REVIEW anyway. Question 4 (days to ship by ship mode) is a stretch
