## 1.1 - Step 1: Create database and load Sales.txt

**File: Day 1 - Building simple DW/Step 1 - Create database and load dataset.txt**

- Demo on your screen, explaining each line; learners watch first
- Create `DW_Sales`, then Import Flat File: right-click the database -> Tasks -> Import Flat File, browse to `Sales.txt`, table name `Sales`, keep "Use Rich Data Type Detection" ticked
- Rename to `StagingSales` - the naming convention for a staging table
- `SELECT TOP 5 *` - get into the habit of TOP with large tables
- Count: 744 rows
- The file's opening text says Activities 2 and 3 are "tomorrow and day after tomorrow". In this module Wednesday is Google Colab, not SSIS - say so
- Data: a detergent company's sales, 2011-2012. 238 of the 744 rows have Region and Country "Unknown" - point it out, don't fix it
