## 2.10 - Step 5 solution: 9,994 or 10,372?

**File: Day 2 - Building Superstore DW manually/solutions/Solution ~ Step 5 - Create and populate FACTs table.txt**

- Run the "first attempt" SELECT: 10,372 rows. The fact table must equal staging: 9,994. Where do the extra rows come from?
- Two business keys aren't unique in their dims:
  - `ProductId` - 32 product IDs carry two names, so those rows match two dimProduct rows. Fixing only this gives 10,033
  - `PostalCode` - 92024 is both Encinitas and San Diego. Fixing only this gives 10,331
- The fix: join on two fields - `ProductId AND ProductName`, `PostalCode AND City`. 9,994
- This is why we don't trust business keys, and why we always count
- The solution file has three lone `-` lines (41-43) under "What went wrong?". They are syntax errors if run - skip them
- Final check: the UNION ALL query - 9,994 / 4 / 632 / 1,894 / 794 / 1,458 / 9,994. These are the numbers Wednesday's notebooks must reproduce
- Then the ERD: database diagram of all seven tables - a star
