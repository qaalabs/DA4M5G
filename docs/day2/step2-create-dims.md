# Step 2 - TASK 2: Create the dim tables

**File:** `Day 2 - Building Superstore DW manually/Step 2 - Create dim tables.txt`

Where you are: flat file -> staging table (done) -> **dim tables** -> fact table

Design and create four dim tables. Use the same pattern as Monday - the difference today is that **every** table gets a surrogate key, even where Monday used the business key.

| Table | Fields (including the SK) |
|---|---|
| dimShipMode | 2 |
| dimGeog | 6 |
| dimProduct | 5 |
| dimCustomer | 4 |

## Before you write any CREATE TABLE

- Explore `SuperstoreStaging` with `SELECT DISTINCT` and decide which fields belong in each table
- Size each text column with `MAX(LEN(...))`
- Include `Segment` in dimCustomer - a deliberate design decision, discussed after the task

## Status - post it in the WebEx chat

- **Green Working:** dimShipMode created
- **Done Star:** all four created
- **Red Help:** stuck - that's fine, the solution walkthrough is coming

Nobody presents. The model solution is shown step by step after the break.

## Finished early?

Which column could be a business key for each table? Is it unique?
