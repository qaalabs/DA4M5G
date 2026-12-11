## 0.1 - OLTP vs OLAP

- A data warehouse is just a database, built differently. Every database is designed as either OLTP or OLAP
  - **OLTP** (online transaction processing): the day-to-day database - online shop, bank. Optimised for writes (INSERT/UPDATE/DELETE), in 3NF, no redundant data, only the indexes it needs
  - **OLAP** (online analytical processing): the reporting database. Optimised for reads (SELECT), may be below 3NF, stores redundant data and summaries, as many indexes as useful
- Why not one database for both? Indexes:
  - Indexes make reads fast (no full table scan on WHERE / ORDER BY)
  - Every write has to update every index, so more indexes make writes slower
  - So: one OLTP database for the business, one OLAP database (the warehouse) for reporting. Records move across once they stop changing (for example once an order is complete and the return period has passed)
- Read/write ratio: OLTP perhaps 100-10,000 reads per write; a warehouse billions to one, some are read-only
- The one-line summary: we build a warehouse to make SELECT fast on large data
