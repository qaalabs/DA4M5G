## The week: one warehouse, built, moved, tested, reported

- Draw the week as the pipeline on screen and have learners fill in each day:
  - Monday: the idea - a small warehouse by hand in SQL Server
  - Tuesday: Superstore by hand - dims, dimDate, the fact table, the 10,372-row trap
  - Wednesday: the same warehouse in Colab and pandas, loaded to BigQuery
  - Thursday: BigQuery at scale - cost, partitioning, the reporting layer (cubes), BigQuery ML
  - Friday: testing it, then using it in Google Sheets and Data Studio
- Questions for everyone:
  - What stayed the same across SQL Server, pandas and BigQuery? (The design: star schema, surrogate keys, the business-key trap. The tools changed, the design didn't)
  - Tuesday's and Wednesday's warehouses have the same counts, but 46 customers got different surrogate keys (pandas sorts case-sensitively). Does that matter? When would it?
  - Where does your organisation's data sit on this pipeline today? Which step is missing or done by hand?
- Ask each learner for one thing from this week they could use as evidence for their portfolio
