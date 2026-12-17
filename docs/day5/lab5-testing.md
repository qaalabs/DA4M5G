# Test Your Warehouse

## Learning Objectives

By the end of this session you will be able to:

- Turn a check you do by eye into a test that passes or fails
- Compare your warehouse with the source data
- Decide what to do about a data problem - and when **not** to fix it

---

## From Counts to Tests

All week you have checked row counts: 9,994 in staging, 9,994 in the fact table. That is testing. But you had to run the query, read the number and remember what it should be.

Today you write those checks down in a notebook with Python's `assert`. Each one passes or fails on its own, so you can run them again every time new data is loaded.

It also gives you an answer when someone says *"your number doesn't match mine"*.

### Four levels of testing

| Level | Question | How |
|---|---|---|
| **Entity** (table) | Can this design answer the business questions? | Review the ERD |
| **Column** | Has every column made it into the warehouse? | Compare the table structures |
| **Record** | Are there the right number of rows? Any duplicates? | SQL |
| **Value** | Are the totals the same as the source? Do the values make sense? | SQL |

The first two are done by reading and discussing. The last two can be written as tests.

---

## Open the Notebook

1. Open [Notebook 4 - Testing your warehouse](https://colab.research.google.com/github/QAADA4/M5G/blob/main/nb4_learner.ipynb)
2. Click **File -> Save a copy in Drive** and work in the copy
3. In Step 1, change `YOUR_NAME` to the name you used on Wednesday
4. Work down to **Stop Here**

Some tests will fail. That is the point: your code is right, and it has found something in the data.

---

## Raise It, Don't Fix It

When a test finds a problem in the data, **don't quietly fix it in the warehouse**:

- The next load brings the problem back
- Nobody who looks after the source finds out about it
- You might be wrong: two lines that look the same may be two genuine items

Instead, **raise it** with whoever owns the data. Tell them what you found, how many rows, and what you need them to decide.

---

## Stop Here

Post in the chat: **which order is the real duplicate, and who would you tell?**

Next: **MegaCube**. Keep the notebook open, because you come back to it for one last test.
