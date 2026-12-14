# Design a Data Warehouse: answers (trainer)

**File:** `DA4M5-Design-Data-Warehouse.pdf`. Pages 1-2 are the brief (requirements and the source ERD: orders, order lines, products, addresses, territories). Page 3 holds the possible answers.

The two requirements that change the design: no customers ("lowest level would be city") and no weeks.

## Questions to nudge groups with

- What is one row of your fact table? (an order line - SalesOrderDetail)
- Which measures? (only order quantity and sales amount)
- Do you need a customer table? (no - lowest level is city)
- Where does sales territory go, and what about countries that have none?
- Product subcategory and category: columns in dimProduct, or tables of their own? (either is allowed - be ready to defend it)
- For groups that finish: which of today's design choices (surrogate keys, denormalising, dimDate) did you use?

## What a good answer has

- **Fact** at order-line grain with OrderQty and SalesAmount, plus keys to date, geography and product
- **dimDate:** day, month, quarter, year - no week, no time
- **dimGeography:** city, state/province, sales territory, country, denormalised into one table. Territory needs a value such as "N/A" outside the US and Canada (or nullable) - it will be filled for Europe and Asia later
- **dimProduct:** name, colour, size, class, style, product line
- **No customer dimension**

## Where groups differ

Product. Page 3 shows three valid options:

1. One product table with subcategory and category as columns - a star, 4 tables
2. Product with links to subcategory and category tables
3. Separate tables for each - a snowflake, up to 6

## The link to the week

Tuesday's Superstore warehouse made the same choices: Segment inside dimCustomer, Category inside dimProduct, one dimGeog.
