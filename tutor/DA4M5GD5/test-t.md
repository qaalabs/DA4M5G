## 5.2 - Your first test: staging vs fact

- Demo Part 1 of the testing page on your screen; learners run it after you
- Row counts: pass
- Totals: Quantity matches everywhere; Sales differs in the late decimals between staging, fact and cubes. Ask why before opening the hint. Show `SELECT 0.1 + 0.2` - BigQuery returns 0.30000000000000004
- Point: tests on FLOAT64 compare rounded values; money is better stored as NUMERIC
- Distinct order dates: 1,237 both ways, even though one is a date and the other a key
