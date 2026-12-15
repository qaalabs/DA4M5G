## Notebook 2 - Check your counts, then dimDate

- Chat checkpoint: "type your dimCustomer and dimGeog counts" (794, 632). Paste the solutions from `solutions/nb2.txt` for anyone who is out
- Demo dimDate: it is generated, not extracted. `pd.date_range` replaces Tuesday's WHILE loop. Run the three cells together: 1,458 days, of which 1,237 have orders
- The Week column copies SQL Server's DATEPART(WEEK): week 1 starts on 1 January and a new week starts each Sunday. Not ISO weeks - only mention it if asked
