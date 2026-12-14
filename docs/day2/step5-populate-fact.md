# Step 5 - TASK 5: Populate the fact table

**File:** `Day 2 - Building Superstore DW manually/Step 5 - Create and populate FACTs table.txt`

Where you are: flat file -> staging table -> dim tables -> **fact table**

Populate `FACTOrderItem` from `SuperstoreStaging` by joining to the dim tables.

## Before you start

Check every count:

| Table | Rows |
|---|---|
| SuperstoreStaging | 9,994 |
| dimShipMode | 4 |
| dimGeog | 632 |
| dimProduct | 1,894 |
| dimCustomer | 794 |
| dimDate | 1,458 |

## How to approach it

1. Write a SELECT that returns rows shaped like `FACTOrderItem` - 12 fields, skipping `Fact_SK` (it is generated)
2. Check the SELECT's row count. How many rows should it return?
3. Only when the count is right, turn the SELECT into `INSERT INTO FACTOrderItem`

There is a trap in this task, and the row count is how you'll spot it. Think carefully about your JOIN conditions before you assume you're done.

## Status - post it in the WebEx chat

- **Green Working:** your SELECT returns the right number of rows
- **Done Star:** your INSERT has finished with the right count
- **Red Help:** stuck - the solution walkthrough is coming
