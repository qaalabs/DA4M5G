## 2.7 - Step 4: dimDate

**File: Day 2 - Building Superstore DW manually/Step 4 - Create and populate dimDate table.txt**

- Demo only; learners run the code at the end
- Why: `WHERE YEAR(Order_Date) > 2014` puts a function on the column, so SQL Server can't use an index on it - a full table scan. Show it: Ctrl+M, run, find Table Scan in the execution plan. Press Ctrl+M again afterwards
- dimDate stores every date once, with its parts (day, week, month, quarter, year) already worked out. Reports join to it instead of calling date functions
- The WHILE loop must run as **one batch** - select from DECLARE to END together
- Range: MIN to MAX `Order_Date`, 3 Jan 2014 to 30 Dec 2017: 1,458 rows, but only 1,237 distinct order dates. Why? Days with no orders still get a row
- Week is `DATEPART(WEEK)`: week 1 starts on 1 January. (Thursday shows BigQuery numbers weeks differently - one reason the warehouse defines dates once)
- Leave a question hanging: the range comes from `Order_Date` only. What if we also wanted to report by ship date? (Friday's testing answers it)
