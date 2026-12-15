## 2.4.1 - Step 4: dimDate

**File: Day 2 - Building Superstore DW manually/Step 4 - Create and populate dimDate table.txt**

- Demo only; learners run the code at the end
- Show the problem first: a date function forces a table scan (execution plan)
- dimDate stores every date once, its parts already worked out
- Run the WHILE loop as one batch
- Ask: why 1,458 rows when there are only 1,237 order dates?
- Leave the ship-date question hanging for Friday
- Detail: `docs/day2/step4-dimdate-demo.md`
