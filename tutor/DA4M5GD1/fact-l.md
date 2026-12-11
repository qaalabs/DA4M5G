## 1.10 - Step 3: Build FACTSale

**File: Day 1 - Building simple DW/Step 3 - Create and populate FACTs table.txt**

- Learners run Step 3 to the end: create `Sale`, insert, count 744, rename the tables to `dim*` and `FACTSale`, add the foreign keys
- Then the diagram: Database Diagrams -> New Database Diagram. If SSMS complains about ownership, run the `ALTER AUTHORIZATION ... TO SA` line and try again
- Common problems: a dim table with duplicate rows (an INSERT run twice) makes the fact table bigger than 744 - check every dim count first; foreign keys fail if the tables weren't renamed first
