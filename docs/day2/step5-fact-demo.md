# Step 5: Create FACTOrderItem (trainer)

**File:** `Day 2 - Building Superstore DW manually/Step 5 - Create and populate FACTs table.txt` (from the top to "How to approach this task")

Share your screen and demo it, then learners run the same section on their VM, ending with the CREATE TABLE.

## Grain

- SuperstoreStaging, and so the fact table, is an **order item** table, not an orders table
- Each row is one item sold within an order, like a line on a receipt
- `COUNT(DISTINCT Order_ID)` gives 5,010 orders; `COUNT(DISTINCT Row_ID)` gives 9,994 lines

## Checking the data before designing

| Check | Result | Design decision |
|---|---|---|
| `MIN(LEN(Order_ID)), MAX(LEN(Order_ID))` | 14 and 14 | `Order_Id CHAR(14)` |
| `DISTINCT CAST(Ship_Date AS TIME)` | time part not used | `ShipDate DATE` |
| `DISTINCT Discount` | at most two decimal places, largest 0.80 | `Discount DECIMAL(5,2)` |

## The table

- 13 fields: `Fact_SK` (IDENTITY) plus the 12 that learners' SELECT must return in TASK 5
- Every dim joins straight to the fact by its surrogate key: a **star**
- Measures: Sales, Qty, Discount, Profit
- Only the order date gets a key into dimDate. `ShipDate` stays a plain date - Friday's testing comes back to this
