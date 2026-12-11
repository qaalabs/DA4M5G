## 2.3 - Step 2: Create the dim tables

**File: Day 2 - Building Superstore DW manually/Step 2 - Create dim tables.txt** (TASK 2)

- Learners design and create four dim tables: dimShipMode (2 fields), dimGeog (6), dimProduct (5), dimCustomer (4), each with a surrogate key
- Same pattern as Monday: explore with `SELECT DISTINCT` and `MAX(LEN(...))`, then `CREATE TABLE`
- dimCustomer includes `Segment` on purpose - it will be discussed after
- Use the status signals in the file (Green Working / Done Star / Red Help). Nobody presents; the walkthrough follows the break
- Strong learners who finish: which columns could be a business key for each table? Are they unique? (Don't confirm - it's the trap later)
