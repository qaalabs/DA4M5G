# Notebooks - Wednesday (Day 3)

Three Colab notebooks that rebuild Tuesday's SQL Server warehouse (`DW_Superstore_Manual`) in pandas and load it into BigQuery. Same tables, columns and row counts as Tuesday:

| Table | Rows |
|---|---|
| SuperstoreStaging | 9,994 |
| dimShipMode | 4 |
| dimGeog | 632 |
| dimProduct | 1,894 |
| dimCustomer | 794 |
| dimDate | 1,458 |
| FACTOrderItem | 9,994 |

- `nbN_learner.ipynb` - what learners get. Task cells are empty; each task has an empty "✅ TASK N SOLUTION" heading for the trainer to paste the solution under.
- `nbN_solution.ipynb` - the same notebook with every task answered. All code cells have been run end to end (BigQuery calls stubbed, SQL checked against the same tables).
- The paste-in solutions are in `labs-ingwane/da4m5g/solutions/nbN.txt`.

The data is read from `https://storage.googleapis.com/ingwane-da4/Superstore.csv`, the same file learners load into SQL Server on Tuesday.

## GCP setup before Wednesday

Notebook 3 has each learner create their **own** dataset, `yourname_dw` (location US), and load the seven tables into it. That dataset is then used on Thursday (reporting layer) and Friday (testing). Thursday's Lab 1 sandbox `yourname_bq` is separate.

1. **Project** - the notebooks use `ingwane-da4-611`. Check it exists and has billing before the day; if you use a different project, change `PROJECT_ID` in Notebook 3 (and the console step text).
2. **BigQuery API** - enabled in the project.
3. **Roles for learners** (grant to the learners' Google Group, or to each Gmail address):
    - **BigQuery User** (`roles/bigquery.user`) - lets them create their own dataset and run jobs
    - **BigQuery Data Editor** - create and replace tables
    - **BigQuery Job User** - run queries and load jobs
    - **BigQuery Read Session User** - read results back through the Storage API (used by `to_dataframe()`)
4. **Sign-in** - learners sign in with the Google account that has those roles. Colab asks for access to Google Drive and their profile; they click Allow.

No shared dataset is needed any more. The old `superstore_dw` dataset (if it still exists) is not used.
