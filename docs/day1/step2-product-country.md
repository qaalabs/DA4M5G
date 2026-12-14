# Step 2 - TASK 1: Product and Country

**File:** `Day 1 - Building simple DW/Step 2 - Create and populate dim tables.txt` (TASK 1)

Carry on with TASK 1: two more dim tables.

| Table | Fields (including the key) | Rows |
|---|---|---|
| Product | 4 | 9 |
| Country | 3 | 150 |

## Notes

- **Product:** don't create a surrogate key. Use the existing product ID. Which columns describe a product, and which describe a sale?
- **Country:** must reference its region by `Region_SK`, not by name. You'll need to join to Region while you populate it

Country is the hardest of the five. It's fine not to finish - the solution comes next.
