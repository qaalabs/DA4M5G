## Module overview - one warehouse, three platforms

- The week in one line: build the same data warehouse three ways, then test it and report on it
  - Monday: the ideas, on a small warehouse built by hand in SQL Server (Sales.txt)
  - Tuesday: the Superstore warehouse by hand in SQL Server - the one we keep all week
  - Wednesday: the same warehouse rebuilt in Google Colab with pandas, loaded into BigQuery
  - Thursday: BigQuery - cost, partitioning, a reporting layer on your warehouse, BigQuery ML
  - Friday: test the warehouse against the source, then report on it in Looker Studio
- Why start in SQL Server when this is the Google module: the design is the same on every platform. Learn it where every step is visible, then move it
- The theory (lakes vs warehouses, Inmon/Kimball, star/snowflake, keys, testing types) is in the Discover stage. We use it here rather than re-teach it
