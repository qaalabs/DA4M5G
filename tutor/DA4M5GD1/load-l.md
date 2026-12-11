## 1.2 - Step 1: Load the staging table

**File: Day 1 - Building simple DW/Step 1 - Create database and load dataset.txt**

- Learners repeat Step 1 on their VM
- Check: `SELECT COUNT(*) FROM StagingSales` returns 744
- Common problems: the wizard can't find the file (it isn't where the learner saved it); table imported as `Sales_1` because an earlier attempt left `Sales` behind - drop it and import again
- Early finishers: look at the columns. Which ones describe a customer? A product? The sale itself?
