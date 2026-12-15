# Step 3 solution: why 632 and 1,894? (trainer)

**File:** `Day 2 - Building Superstore DW manually/solutions/Solution ~ Step 3 - Populate dim tables.txt`

## Open with the hunt

Fast finishers already have this question on the learner page; now everyone tries it. Answers in the chat:

> There are 631 different postal codes, but dimGeog has 632 rows. Which postal code causes it?

```sql
SELECT PostalCode, COUNT(*) AS Locations
FROM dimGeog
GROUP BY PostalCode
HAVING COUNT(*) > 1
```

One row: **92024**, which is both San Diego and Encinitas. A postal code is not a unique key for a location, so dimGeog keeps both. Learners find this one themselves; you show the product one from the solution file.

## The solution file

- **TRUNCATE vs DELETE:** TRUNCATE resets the IDENTITY counter, DELETE doesn't. After a DELETE the keys start at 5, 633 and so on. Use TRUNCATE for a clean restart
- **dimGeog:** DISTINCT on all five fields - a city name alone isn't a location (Springfield is in Virginia, Ohio, Oregon and Missouri)
- **dimProduct:** DISTINCT on ID, name, category and sub-category gives 1,894, not 1,862. Some product IDs carry two different names: the last query in the solution file lists them (32 IDs, 1,862 + 32 = 1,894). Which is right? We can't tell, so we keep both, each with its own SK
- **dimCustomer:** 794
- The UNION ALL check at the end compares actual and expected in one result. This habit - counting against a known figure - becomes Friday's testing
