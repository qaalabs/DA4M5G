# Step 1: Create the database and load Sales.txt (trainer)

**File:** `Day 1 - Building simple DW/Step 1 - Create database and load dataset.txt`

**Data:** `Sales.txt`, a detergent company's sales, 2011-2012. 744 rows.

## Demo

1. Create `DW_Sales` from the template code at the top of the file
2. Import Flat File: right-click the database -> Tasks -> Import Flat File, browse to `Sales.txt`, table name `Sales`, keep "Use Rich Data Type Detection" ticked
3. Rename the table to `StagingSales` - the naming convention for a staging table
4. `SELECT TOP 5 *` - get into the habit of TOP with large tables
5. Count: 744 rows

## Points to make

- 238 of the 744 rows have Region and Country "Unknown". Point it out, don't fix it
- In real life you'd check data types at this point. The file skips it because the focus is building the warehouse

## Known fault in the file

The opening text says Activities 2 and 3 are "tomorrow and day after tomorrow", left over from the SSIS version. In this module Wednesday is Google Colab - say so.
