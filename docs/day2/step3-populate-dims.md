# Step 3 - TASK 3: Populate the dim tables

**File:** `Day 2 - Building Superstore DW manually/Step 3 - Populate dim tables.txt`

Where you are: flat file -> staging table (done) -> dim tables (done) -> **populate dims** -> fact table

If your Step 2 tables are broken, run the Step 2 solution first.

Fill all four dim tables from `SuperstoreStaging` with `INSERT INTO ... SELECT DISTINCT ...` - the same pattern as Monday.

## Targets

| Table | Rows |
|---|---|
| dimShipMode | 4 |
| dimGeog | 632 |
| dimProduct | 1,894 |
| dimCustomer | 794 |

## Hint

Think carefully about what makes a row unique in dimGeog. It isn't just one field. The same goes for dimProduct.

## Too many rows?

Probably an INSERT run twice. `TRUNCATE TABLE` and insert again.

## Status - post it in the WebEx chat

- **Green Working:** dimShipMode populated
- **Done Star:** all four populated, with the right counts
- **Red Help:** stuck - the solution walkthrough is coming

## Finished early?

1. There are 631 different postal codes in `SuperstoreStaging`, but dimGeog has 632 rows. Find the postal code that causes it.
2. There are 1,862 different Product IDs in `SuperstoreStaging`, but dimProduct has 1,894 rows. Why the extra 32? Find a Product ID that appears more than once in dimProduct, and post it with its product names in the chat.
