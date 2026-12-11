## 2.5 - Step 3: Populate the dim tables

**File: Day 2 - Building Superstore DW manually/Step 3 - Populate dim tables.txt** (TASK 3)

- If anyone's tables are broken, they run the Step 2 solution first
- Learners populate all four with `INSERT ... SELECT DISTINCT`. Targets: dimShipMode 4, dimGeog 632, dimProduct 1,894, dimCustomer 794
- The hint in the file: a row in dimGeog is unique on more than one field. Same for dimProduct
- Too many rows? Probably an INSERT run twice. TRUNCATE and insert again
