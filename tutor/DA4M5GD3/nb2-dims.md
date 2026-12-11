## Notebook 2 - dimCustomer, dimGeog and dimDate

- Task 1: learners build dimCustomer (794) and dimGeog (632) from Tuesday's SQL, shown in the task cell
- dimGeog: DISTINCT on all five columns, sorted by Country, Postal_Code, City, State, as Tuesday
- Paste the solutions from `solutions/nb2.txt` and walk through them
- dimDate is generated, not extracted. Run the three cells together: `pd.date_range` replaces Tuesday's WHILE loop. 1,458 days, of which 1,237 have orders
- The Week column copies SQL Server's DATEPART(WEEK): week 1 starts on 1 January and a new week starts each Sunday. Not the same as ISO weeks - only mention it if asked
