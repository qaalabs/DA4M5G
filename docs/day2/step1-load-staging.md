# Step 1: Load the staging table

**File:** `Day 2 - Building Superstore DW manually/Step 1 - Create database and load dataset.txt`

Run Step 1 on your VM, one section at a time.

## Steps

1. Create the `DW_Superstore_Manual` database
2. Create the `SuperstoreStaging` table - BULK INSERT needs a table to load into
3. Run `SET DATEFORMAT dmy` - the dates in the file are day/month/year
4. Run the BULK INSERT

## Check

```sql
SELECT COUNT(*) FROM SuperstoreStaging   -- 9,994
```

## If something goes wrong

- **"Cannot bulk load... file does not exist":** `Superstore.csv` isn't at `C:\Superstore.csv`
- **Date conversion errors:** `SET DATEFORMAT dmy` wasn't run first. It must run in the same session as the BULK INSERT
