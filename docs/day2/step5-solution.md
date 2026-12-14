# Step 5 solution: 9,994 or 10,372? (trainer)

**File:** `Day 2 - Building Superstore DW manually/solutions/Solution ~ Step 5 - Create and populate FACTs table.txt`

## The trap

- The "first attempt" SELECT gives 10,372 rows. The fact table must equal staging: 9,994
- Two business keys aren't unique in their dims:

| Key | Why it isn't unique | Fixing only this gives |
|---|---|---|
| `ProductId` | 32 product IDs carry two names, so those rows match two dimProduct rows | 10,033 |
| `PostalCode` | 92024 is both Encinitas and San Diego | 10,331 |

- The fix: join on two fields - `ProductId AND ProductName`, `PostalCode AND City`. 9,994
- This is why we don't trust business keys, and why we always count

## Final check

The UNION ALL query - Wednesday's notebooks must reproduce these numbers exactly:

| Staging | dimShipMode | dimGeog | dimProduct | dimCustomer | dimDate | FACTOrderItem |
|---|---|---|---|---|---|---|
| 9,994 | 4 | 632 | 1,894 | 794 | 1,458 | 9,994 |

Then the ERD: a database diagram of all seven tables - a star.
