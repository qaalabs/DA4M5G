# Step 1: Load Superstore.csv with BULK INSERT (trainer)

**File:** `Day 2 - Building Superstore DW manually/Step 1 - Create database and load dataset.txt`

**Data:** `Superstore.csv`, a US office supplies retailer, orders 2014-2017. 9,994 rows. Each row is an **order line**, not an order (5,010 orders).

## Demo

- `DW_Superstore_Manual`. This time the staging table is created **first** - BULK INSERT needs a table to load into
- `SET DATEFORMAT dmy` - the dates in the file are day/month/year
- `BULK INSERT ... WITH (FORMAT = 'CSV', FIRSTROW = 2)` - skip the header row. `FORMAT = 'CSV'` copes with commas inside quoted product names
- Count: 9,994

## Known fault in the file

The "build the same DW twice" list has only the manual bullet, left over from the SSIS version. The second is Wednesday: Google Colab, loaded into BigQuery.
