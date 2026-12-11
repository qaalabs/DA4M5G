## Staging in SQL Server vs pandas

- Whole-class: what was the same as Tuesday, and what was different?
- Same: the data, the staging table, the row count, the non-unique business keys
- Different: no CREATE TABLE first (pandas works out the types), file read from a URL, nothing stored yet - the DataFrame disappears when the session ends
