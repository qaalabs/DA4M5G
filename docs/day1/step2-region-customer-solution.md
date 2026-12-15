# Step 2 solution: Region and Customer (trainer)

**File:** `Day 1 - Building simple DW/solutions/Solution ~ Step 2 - Create and populate dim tables.txt` (Region, Customer)

## Region

- The same four moves as SalesChannel
- `MAX(LEN(Region))` is 33 - "Central America and the Caribbean"
- Note the DROP of Country first: Country will depend on Region

## Customer

- `custId` is the primary key, with no IDENTITY: the business key is the key
- Not a recommendation, just a second technique

## The question to ask

744 customers and 744 rows in staging. What does that tell you?

Every sale is a different customer, so Customer is as big as the fact table, and a poor dimension to report on.
