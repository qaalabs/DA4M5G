# Step 1: Load the staging table

**File:** `Day 1 - Building simple DW/Step 1 - Create database and load dataset.txt`

Repeat what you've just watched on your own VM. Run the code by **selecting** it and pressing F5 - never run the whole file.

## Steps

1. Create the `DW_Sales` database with the template code at the top of the file
2. Right-click `DW_Sales` -> Tasks -> Import Flat File. Browse to `Sales.txt`, leave the table name as `Sales`, keep "Use Rich Data Type Detection" ticked, then Next until Finish
3. Rename the table to `StagingSales`
4. Preview it with `SELECT TOP 5 * FROM StagingSales`

## Check

```sql
SELECT COUNT(*) FROM StagingSales   -- 744
```

## If something goes wrong

- **The wizard can't find the file:** check where you saved `Sales.txt`
- **The table was imported as `Sales_1`:** an earlier attempt left `Sales` behind. Drop both tables and import again

## Finished early?

Look at the columns in `StagingSales`. Which ones describe a customer? A product? The sale itself?
