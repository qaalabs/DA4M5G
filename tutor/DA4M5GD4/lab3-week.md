## Cube2 - Same count, same weeks?

- 3,856 both ways - so are they the same? Run the hint's query on your screen
- BigQuery's `EXTRACT(WEEK)` numbers weeks from 0; dimDate (SQL Server rules, Tuesday) starts at 1. Most weeks are out by one
- Neither is wrong, but two reports would disagree. This is why dimDate exists: the business's week is defined once
