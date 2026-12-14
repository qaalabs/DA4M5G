# Step 3: Create and populate the fact table (trainer)

**File:** `Day 1 - Building simple DW/Step 3 - Create and populate FACTs table.txt`

## The build order

input file -> staging table -> dim tables -> fact table. Populating the fact table needs staging **and** the dims.

## Demo

- Two checks before designing:
    - `productSold` and `productId` are identical (0 rows differ), so keep one
    - `dateSold` has no time part, so it becomes DATE
- Build the SELECT first, shaped like the empty fact table, then wrap it in INSERT. Skip `FACT_SK` - it is IDENTITY
- The joins swap text for keys: `salesChannel` -> `Channel_SK`, `Country` -> `Country_SK`
- The fact table must have **exactly** as many rows as staging: 744
- Every dim value came from staging, so every row finds a match: inner, left, right and full joins all give the same result here
