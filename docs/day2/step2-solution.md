# Step 2 solution: when the business key isn't unique (trainer)

**File:** `Day 2 - Building Superstore DW manually/solutions/Solution ~ Step 2 - Create dim tables.txt`

- **Every** table gets a surrogate key, even where a business key exists. `ProductId` and `CustomerId` are kept as ordinary columns for searching
- **dimProduct:** why not key on `ProductId`? The solution file runs `SELECT COUNT(DISTINCT Product_ID)` just above the business-key note: 1,862. dimProduct will end up with 1,894 rows - leave that hanging
- **dimCustomer** with `CustomerSegment` breaks 3NF: segment should be its own table. In a warehouse we denormalise on purpose - one fewer join for every report. That is what keeps this a **star**
- **dimGeog:** `Country` has a single value (United States), but keep it - the business may expand
- `PostalCode CHAR(5)`, not a number: postal codes can start with 0. Friday's testing finds some in the file that have already lost it
