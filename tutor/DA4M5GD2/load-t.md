## 2.1 - Step 1: Load Superstore.csv (BULK INSERT)

**File: Day 2 - Building Superstore DW manually/Step 1 - Create database and load dataset.txt**

- Demo only: learners watch, then run it
- `DW_Superstore_Manual`. This time the staging table is created **first** - BULK INSERT needs a table to load into
- `SET DATEFORMAT dmy` - the dates in the file are day/month/year
- `BULK INSERT ... WITH (FORMAT = 'CSV', FIRSTROW = 2)` - skip the header row; FORMAT = 'CSV' copes with commas inside quoted product names
- Count: 9,994
- Superstore: a US office supplies retailer, orders 2014-2017. Each row is an **order line**, not an order
- The file's "build the same DW twice" list has only the manual bullet. Fill in the second: Wednesday, in Google Colab, loaded into BigQuery
