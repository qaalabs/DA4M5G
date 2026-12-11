## 2.2 - Step 1: Load the staging table

**File: Day 2 - Building Superstore DW manually/Step 1 - Create database and load dataset.txt**

- Learners run Step 1
- Check: 9,994 rows
- Common problems: "Cannot bulk load... file does not exist" - the CSV isn't at `C:\Superstore.csv`; date conversion errors - `SET DATEFORMAT dmy` wasn't run first (it must be in the same session)
