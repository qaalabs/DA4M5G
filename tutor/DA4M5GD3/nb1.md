## Notebook 1 - Colab and the staging table

- Parts 1-3: learners run the cells. Each pandas check is paired with the SQL they ran on Tuesday (`SELECT COUNT(*)`, `SELECT TOP 10 *`)
- The load matches Tuesday's `BULK INSERT`: same column names (`Order_Date`, `Sub_Category`), dates read as day/month/year, Postal Code kept as text
- Part 4 shows Tuesday's trap again in pandas: 1,862 Product IDs but 1,894 (ID, name) pairs - 32 IDs have two names
- Before Task 1 ask: "Looking at these columns, which are dimensions and which are facts?" Facts: Sales, Quantity, Discount, Profit
- Task 1 (5 questions) - learners work alone, circulate and check screens. Question 5 sets up dimGeog: 631 postal codes, 632 (postal code, city) pairs
- Paste the solutions from `solutions/nb1.txt` under the "✅ TASK 1 SOLUTION" heading and explain each line, do not just run it
- Before the break: check everyone's Google account has the project roles (see `notebooks/README.md`). Notebook 3 needs them
