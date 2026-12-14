# Step 2: Create the SalesChannel dim table

**File:** `Day 1 - Building simple DW/Step 2 - Create and populate dim tables.txt` (the SalesChannel section, above TASK 1)

Run the SalesChannel section yourself, one statement at a time, and read the comments as you go.

## The four moves

1. `SELECT DISTINCT` - see which values exist
2. `MAX(LEN(...))` - find how long the column needs to be
3. `CREATE TABLE` - with a surrogate key: `Channel_SK BIGINT IDENTITY(1,1) PRIMARY KEY`
4. `INSERT INTO ... SELECT DISTINCT ...` - fill it

## Check

```sql
SELECT * FROM SalesChannel   -- 3 rows: Direct, Online, Retail
```

**Got 6 rows?** The INSERT ran twice. Drop the table, create it again and insert once: a dim table holds each value only once.
