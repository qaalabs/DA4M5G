## Same warehouse? Compare with Tuesday's counts

- Paste the Task 3 solution, then one question: is this the same warehouse as Tuesday's? Counts, columns and joins all match
- One difference to draw out: Customer_SK values. Three Customer IDs are in mixed case (`Dl-13600`, `Co-12640`, `Dp-13240`). SQL Server sorts ignoring case and pandas does not, so 46 customers get a different surrogate key. Counts and joins are unaffected
- Why it does not matter: a surrogate key has no meaning outside its own warehouse. Why it might: anything that stored Tuesday's keys would now be wrong
- Keep the mixed-case IDs for Friday's testing
