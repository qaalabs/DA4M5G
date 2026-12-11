## Show your report

- Three or four learners share their report in WebEx. Ask each: which view does it read, how many rows, and do the totals match staging?
- If nobody reached Part 4, open the BigQuery query history on your screen and read one Looker Studio query aloud: `SELECT ... FROM MegaCube GROUP BY`, a few KB processed
- Link back to this morning: a report is only as good as the warehouse under it. Which of the faults found in testing would show up in these charts? (Float totals: no, rounded away. Duplicate order US-2014-150119: yes, Furniture 2014 is 281.37 too high. Product ID with two names: not at category level)
- Ask: "What would you do the same way in Tableau at work?" - connect to a summary view, not the raw tables
