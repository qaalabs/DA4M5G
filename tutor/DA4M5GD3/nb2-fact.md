## Notebook 2 - Fact table and Tuesday's check

- The trap cell reproduces Tuesday's 10,372 rows with single-column joins
- The given cell does the three single-column joins (customer, ship mode, date). Each `.merge()` is a JOIN - point at the matching line of Tuesday's SQL
- Task 2: learners add the two-column joins for dimProduct and dimGeog (lists in `left_on`/`right_on`). Must stay at 9,994 rows
- The FACTOrderItem cell picks Tuesday's 13 columns (Fact_SK, Row_Id, Order_Id, the five keys, ShipDate, Sales, Qty, Discount, Profit)
- Tuesday's final check, in pandas: every table should show a tick
- Task 3: totals and missing keys. Question 2 needs rounding: Sales is a float, so totals can differ in the last decimals. This comes back on Friday when they test the warehouse
