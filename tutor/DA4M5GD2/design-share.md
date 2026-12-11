## Design a Data Warehouse - share

- Each group shares its diagram for 3-4 minutes. Others ask one question each
- What a good answer has:
  - **Fact** at order-line grain with OrderQty and SalesAmount, plus keys to date, geography and product
  - **dimDate**: day, month, quarter, year - no week, no time
  - **dimGeography**: city, state/province, sales territory, country, denormalised into one table. Territory needs a value such as "N/A" outside the US and Canada (or nullable) - it will be filled for Europe and Asia later
  - **dimProduct**: name, colour, size, class, style, product line
  - **No customer dimension**
- Product is where the groups differ. Page 3 of the PDF shows three valid options: one product table with subcategory and category as columns (a star, 4 tables); product with links to subcategory and category tables; separate tables for each (a snowflake, up to 6). Show page 3 now
- Link to the week: Tuesday's Superstore warehouse made the same choices - Segment inside dimCustomer, Category inside dimProduct, one dimGeog
