## 1.6 - Step 2 solution: Region and Customer

**File: Day 1 - Building simple DW/Step 2 - Create and populate dim tables.txt** (Region, Customer)

- Region: same four moves as SalesChannel. `MAX(LEN(Region))` is 33 - "Central America and the Caribbean". Note the DROP of Country first: Country will depend on Region
- Customer: `CustomerId` with no IDENTITY - the business key is the primary key
- Ask: 744 customers and 744 rows in staging. What does that tell you? (Every sale is a different customer - so Customer is as big as the fact table, and a poor dimension to report on)
