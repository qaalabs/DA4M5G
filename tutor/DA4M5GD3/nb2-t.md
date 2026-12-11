## Notebook 2 - SQL to pandas: dimShipMode and dimProduct

- Start with the T-SQL to pandas table at the top of the notebook
- Demo dimShipMode slowly - it is the template for every dimension: distinct rows and sort (`SELECT DISTINCT ... ORDER BY`), add the surrogate key (`IDENTITY(1,1)`), rename to Tuesday's column names
- Demo dimProduct: the DISTINCT covers all four columns, not just Product_ID. Run the comparison cell - de-duplicating on Product_ID alone silently loses 32 product names
- Learners run both cells after you
