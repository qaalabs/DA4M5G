## 👥 Design a Data Warehouse

**File: DA4M5-Design-Data-Warehouse.pdf** (pages 1-2)

- Visit each room. Questions to nudge with:
  - What is one row of your fact table? (an order line - SalesOrderDetail)
  - Which measures? (only order quantity and sales amount)
  - Do you need a customer table? (no - lowest level is city)
  - Where does sales territory go, and what about countries that have none?
  - Product subcategory and category: columns in dimProduct, or tables of their own? Either is allowed - be ready to defend it
- Groups that finish: which of today's design choices (surrogate keys, denormalising, dimDate) did you use?
