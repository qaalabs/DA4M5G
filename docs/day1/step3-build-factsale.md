# Step 3: Build FACTSale

**File:** `Day 1 - Building simple DW/Step 3 - Create and populate FACTs table.txt`

Run Step 3 to the end, one section at a time.

Step 3 needs all five dim tables. If you didn't finish Step 2, run `Day 1 - Building simple DW/solutions/Solution ~ Step 2 - Create and populate dim tables.txt` first.

## Steps

1. Create the fact table `Sale`
2. Populate it with the INSERT ... SELECT
3. Check the count: 744
4. Rename the tables to `dimSalesChannel`, `dimCustomer`, `dimProduct`, `dimRegion`, `dimCountry` and `FACTSale`
5. Add the foreign keys
6. Draw the diagram: expand the database, right-click **Database Diagrams** -> **New Database Diagram**, and add all six tables

## Check

```sql
SELECT COUNT(*) FROM FACTSale   -- 744, the same as StagingSales
```

## If something goes wrong

- **More than 744 rows:** one of your dim tables has duplicate rows (an INSERT run twice). Check every dim table's count first
- **The foreign keys fail:** rename the tables before adding the keys
- **SSMS won't create the diagram:** run the `ALTER AUTHORIZATION ... TO SA` line in the file, then try again
