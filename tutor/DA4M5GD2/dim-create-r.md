## 2.2.2 - Step 2 solution: when the business key isn't unique

**File: Day 2 - Building Superstore DW manually/solutions/Solution ~ Step 2 - Create dim tables.txt**

- Share your screen with the solution file and step through it one table at a time; learners follow in their own copy
- Every table gets a surrogate key, even where a business key exists
- dimProduct: run the `COUNT(DISTINCT Product_ID)` line above the business-key note - 1,862. Say Step 3 gives 1,894 and leave it hanging
- Segment in dimCustomer: denormalising on purpose keeps it a star
- Detail: `docs/day2/step2-solution.md`
