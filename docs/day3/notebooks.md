# Today's notebooks

Today you build Tuesday's warehouse again, in Python, and load it into BigQuery. You work in three Google Colab notebooks.

## Open a notebook

Sign in to your browser with the Google account that has been added to the course project, then open:

- [Notebook 1 - Colab and the staging table](https://colab.research.google.com/github/QAADA4/M5G/blob/main/nb1_learner.ipynb)
- [Notebook 2 - Building the warehouse in Python](https://colab.research.google.com/github/QAADA4/M5G/blob/main/nb2_learner.ipynb)
- [Notebook 3 - Loading the warehouse into BigQuery](https://colab.research.google.com/github/QAADA4/M5G/blob/main/nb3_learner.ipynb)

Or in Colab: **File -> Open notebook -> GitHub**, type `QAADA4/M5G` and pick the notebook.

!!! warning "Save a copy first"
    A notebook opened from GitHub is not saved anywhere. Straight away, click **File -> Save a copy in Drive** and work in the copy.

## If Colab disconnects

Each Colab session is a fresh machine. After a disconnect, click **Runtime -> Run before** on the cell you were working on, then carry on.

## Today's targets

The same tables and counts as Tuesday. If a number differs, something is wrong.

| Table | Rows |
|---|---|
| SuperstoreStaging | 9,994 |
| dimShipMode | 4 |
| dimGeog | 632 |
| dimProduct | 1,894 |
| dimCustomer | 794 |
| dimDate | 1,458 |
| FACTOrderItem | 9,994 |

## Your BigQuery dataset

Notebook 3 creates your own dataset, `yourname_dw` (lowercase, no spaces, for example `sarah_dw`). Use the same name all week: Thursday and Friday work on it.
