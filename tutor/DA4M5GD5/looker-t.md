## From Tableau to Looker Studio

**Lab: docs/day5/lab5-looker-studio.md**

- The DA4M5 "DW to PowerBI" message, with Looker Studio in place of PowerBI: the database aggregates, the reporting tool visualises. Never load the fact table into the tool
- Ask the room: "A pie chart of sales by customer segment - how many rows does the tool need?" Run it in BigQuery to show the answer is three:

```sql
SELECT c.CustomerSegment,
       ROUND(SUM(f.Sales), 0) AS Total_Sales
FROM `yourname_dw.FACTOrderItem` f
JOIN `yourname_dw.dimCustomer`   c ON f.Customer_SK = c.Customer_SK
GROUP BY c.CustomerSegment
ORDER BY Total_Sales DESC;
```

- Walk the Tableau to Looker Studio table in the lab Background. Call out the colours: in Looker Studio green is dimension, blue is metric
- Demo the connection on **Cube3** (12 rows, built in Lab 3), not the MegaCube, so Part 1 stays the learners' task: Blank report -> BigQuery -> My projects -> project -> `yourname_dw` -> Cube3 -> Add. Make one column chart of sales by year, broken down by category
- Show the first-time screens (country, terms, Authorize) - every learner will hit them
- Set up the task: five questions (Task 4 A-E), one view to answer them all
