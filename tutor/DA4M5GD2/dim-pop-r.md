## 2.3.2 - Step 3 solution: why 632 and 1,894?

**File: Day 2 - Building Superstore DW manually/solutions/Solution ~ Step 3 - Populate dim tables.txt**

- Open with the hunt (all learners, answers in the chat): 631 postal codes, but dimGeog has 632 rows - which postal code? Answer: 92024, San Diego and Encinitas
- Then share your screen and step through the solution file; learners follow in their own copy
- TRUNCATE vs DELETE: which one resets IDENTITY?
- Run the UNION ALL check - Friday's testing starts here
- dimProduct is 1,894, not the 1,862 from the Step 2 solution: run the last query in the file - 32 Product IDs have two names. That's why we don't trust the business key
- Detail: `docs/day2/step3-solution.md`
