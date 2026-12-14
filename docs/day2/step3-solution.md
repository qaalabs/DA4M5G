# Step 3 solution: check the row counts (trainer)

**File:** `Day 2 - Building Superstore DW manually/solutions/Solution ~ Step 3 - Populate dim tables.txt`

- **TRUNCATE vs DELETE:** TRUNCATE resets the IDENTITY counter, DELETE doesn't. After a DELETE the keys start at 5, 633 and so on. Use TRUNCATE for a clean restart
- **dimGeog:** DISTINCT on all five fields - a city name alone isn't a location (Springfield is in Virginia, Ohio, Oregon and Missouri)
- **dimProduct:** DISTINCT on ID, name, category and sub-category gives 1,894, not 1,862. Some product IDs carry two different names. Which is right? We can't tell, so we keep both, each with its own SK
- **dimCustomer:** 794
- The UNION ALL check at the end compares actual and expected in one result. This habit - counting against a known figure - becomes Friday's testing
