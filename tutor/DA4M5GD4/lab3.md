## Lab 3 - Cubes on your warehouse

- This replaces DA4M5 Activity 4 (Cube0, Tasks 1-3) on their own warehouse
- Parts 1-4 are must-complete: Cube1, Cube2 and Cube3 are tested on Friday and feed Friday's reports. Part 5 (materialized view, on Lab 2's `order_items_baseline`) can be cut to a demo
- Task 1 trap: following the spec word for word gives 4,904 rows; adding Year (quarters from different years merge) and Customer_SK (customers who share a name merge) gives 4,983. The hint explains it
- Task 2: 3,856 rows both ways, but BigQuery's `EXTRACT(WEEK)` numbers weeks from 0 while dimDate (SQL Server rules) starts at 1. Good illustration of why dimDate exists - the business's week is defined once
- Task 3c builds Cube3 from Cube2 - a summary of a summary
- Solutions are in collapsible boxes in the lab. Encourage them to try first; for learners not confident with SQL, pair them and let them work from the solution, comparing the warehouse and staging results
- The materialized view build takes 1-2 minutes - normal
