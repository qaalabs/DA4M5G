## Data Studio on your reporting layer

- On their own: connect, then charts A to C
- Can't connect after 5 minutes? Use the fallback below and carry on

Common problems:

| Symptom | Fix |
|---|---|
| Data Studio says the service is not available for the account | Data Studio is switched off for the learner's organisation. Admin console -> Apps -> Additional Google services -> Data Studio -> On. If it can't be fixed quickly, the learner uses the fallback below |
| No projects, or no `yourname_dw`, under My projects | Wrong Google account in the browser, or BigQuery roles missing. Check the same account works in the BigQuery console |
| `Year` adds up, or shows as 2,014 | Edit the data source: Year -> Date & Time -> Year; MonthStart -> Year Month |
| Totals don't match the expected results | The MegaCube is missing a join or a GROUP BY column. Check it gives 1,499 rows and 2,297,200.86 sales in BigQuery first |
| Top 5 months chart shows all months | Sort by Total_Sales descending and set the number of bars (or rows per page) to 5 |

Fallback without Data Studio: run each question as a query on the MegaCube in the BigQuery console and use the **Chart** tab on the results. They can also make the charts in the Google Sheet from this morning.

Stretch answers:
- Profit margin: Furniture 2.5%, Office Supplies 17.0%, Technology 17.4%. AVG of row-level margins weights a tiny month the same as a huge one: ratios must be SUM / SUM
- One view or many: one MegaCube is easier to manage and answers new questions (yearly sales by region); small views are cheaper per chart. Both are better than the fact table
- FACTOrderItem directly: only surrogate keys and measures - no region, category or year. To make it work you'd blend in four dimension tables, which is rebuilding the warehouse in the tool
- Owner's credentials: viewers see the data through the owner's access, so sharing the report shares the data. Viewer's credentials make each viewer need their own BigQuery access
