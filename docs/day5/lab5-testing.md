# Lab 5: Test Your Warehouse

## Learning Objectives

By the end of this lab you will be able to:

- Describe the four levels of data warehouse testing
- Cross-check a warehouse and its cubes against the staging table with SQL
- Find duplicates, non-unique keys and out-of-range values
- Decide what to do about a data problem - and when **not** to fix it

---

## Background

All week you have checked row counts: 9,994 in staging, 9,994 in the fact table. Matching counts are a good start, but a warehouse can have the right number of rows and still give wrong answers.

Testing a warehouse is mostly **cross-checking**: asking the same question of the warehouse and of the source, and comparing the answers. A little obsessiveness helps.

### The four levels of testing

| Level | Question | How it is usually done |
|---|---|---|
| **Entity** (table) | Does the design meet the reporting requirements? Are these the right dimension tables? | Review: requirements vs the ERD |
| **Column** | Has every data item made it into the warehouse? Has anything been lost on the way? | Review: source columns vs table structures |
| **Record** | Does each table have the right number of records? Are there duplicates? | SQL: `COUNT(*)`, `COUNT(DISTINCT ...)`, `GROUP BY ... HAVING` |
| **Value** | Are ranges, frequencies, distinct counts and totals the same as the source? | SQL: `MIN`, `MAX`, `SUM`, `GROUP BY` |

Entity and column level are mostly paperwork. Record and value level can be written as SQL - which means they can be re-run every time the warehouse is loaded.

---

## Setup

You will test **your own** warehouse in `yourname_dw`: the seven tables from Wednesday and the cubes from Thursday's Lab 3.

1. Open the BigQuery console: https://console.cloud.google.com/bigquery
2. Check `yourname_dw` contains the seven tables and the views `Cube1`, `Cube2` and `Cube3`

In every query, replace `yourname_dw` with your own dataset name.

!!! warning "Missing cubes?"
    If `Cube1`, `Cube2` or `Cube3` is missing, open Lab 3 and run its solutions for Parts 2-4.

---

## Part 1: Your First Tests (with the trainer)

### Record level: row counts

```sql
SELECT 'FACTOrderItem' AS source, COUNT(*) AS records FROM `yourname_dw.FACTOrderItem`
UNION ALL
SELECT 'SuperstoreStaging', COUNT(*) FROM `yourname_dw.SuperstoreStaging`;
```

Same count: **pass**.

### Value level: totals

The total quantity and sales should be the same whether you ask staging, the fact table or a cube:

```sql
SELECT 'Staging' AS source, SUM(Quantity) AS total_qty, SUM(Sales) AS total_sales FROM `yourname_dw.SuperstoreStaging`
UNION ALL
SELECT 'Fact',  SUM(Qty),       SUM(Sales)       FROM `yourname_dw.FACTOrderItem`
UNION ALL
SELECT 'Cube1', SUM(Total_Qty), SUM(Total_Sales) FROM `yourname_dw.Cube1`
UNION ALL
SELECT 'Cube2', SUM(Total_Qty), SUM(Total_Sales) FROM `yourname_dw.Cube2`;
```

Look closely at `total_sales`. Are the four numbers **exactly** the same?

??? question "Why not?"
    `Sales` is a `FLOAT64` - a floating-point number. Floating-point numbers can't store most decimals exactly. Try it:

    ```sql
    SELECT 0.1 + 0.2 AS looks_simple;
    ```

    Adding thousands of values in a different order - row by row, or day by day through a cube - gives a slightly different total in the last few decimal places.

    So a good test compares **rounded** totals:

    ```sql
    SELECT ROUND(SUM(Sales), 2) FROM `yourname_dw.FACTOrderItem`;
    ```

    Money is usually stored as `NUMERIC` (an exact decimal type) for exactly this reason.

### Value level: distinct counts

The fact table stores dates as keys, staging stores real dates - but the number of **distinct** order dates must be the same:

```sql
SELECT COUNT(DISTINCT Order_Date)   AS staging_dates FROM `yourname_dw.SuperstoreStaging`;
SELECT COUNT(DISTINCT OrderDate_SK) AS fact_dates    FROM `yourname_dw.FACTOrderItem`;
```

---

## Part 2: Test Your Warehouse (in pairs)

!!! tip "TASK"
    With your partner, write SQL tests that cross-check your warehouse and cubes against `SuperstoreStaging`.

    Your trainer will give your pair a **focus area** (A-E below). Start with your focus area, then try the others if you have time.

    Keep a **findings log** as you go: for each test, write down what you checked, the query, the result, and whether it passed. Be ready to share your two or three most interesting findings with the class.

| Test | Level | Query (short) | Result | Pass / Fail / Question |
|---|---|---|---|---|
| Fact rows = staging rows | Record | `COUNT(*)` on both | 9,994 / 9,994 | Pass |
| | | | | |

### Focus area A: Dimensions vs staging

- Does each dimension have the same number of rows as `SELECT DISTINCT` of its columns in staging?
- Is the **surrogate key** unique in every dimension? Is the **business key** (`ProductId`, `CustomerId`, `PostalCode`) unique?
- If a business key is not unique, which values are repeated - and what is different between the repeated rows?

### Focus area B: Totals and cubes

- Do the totals of `Qty` and `Sales` match between staging, the fact table, `Cube1`, `Cube2` and `Cube3`? (Round them.)
- Pick one region, or one product category, or one year. Does each cube give the same total as staging for it?
- Does `Cube3` give the same 12 numbers as the same report written against staging?

### Focus area C: Ranges and business rules

- What are the minimum and maximum `Sales`, `Qty`, `Discount` and `Profit` in the fact table and in staging? Do they match? Do any of them look wrong?
- Is any order shipped **before** it was ordered?
- What does "Same Day" shipping mean? Does the data agree?
- `dimDate` covers the dates you need for **order** dates. Does it cover every **ship** date?

### Focus area D: Duplicates

- Are there any order lines that appear more than once? (An order with the same product listed twice?)
- If you find some, look at them in full. Are they **real** duplicates, or could they be genuine separate lines?
- Were they loaded into `FACTOrderItem`?

### Focus area E: Formats and consistency

- Do all Customer IDs follow the same pattern (two capital letters, a dash, five digits)?
- Are customer names written consistently?
- Do all postal codes have the same number of characters? If not, where are the odd ones?
- Can the same customer name have two Customer IDs? Can the same product name have two Product IDs?

### SQL patterns you will need

| To check... | Use |
|---|---|
| How many different values | `COUNT(DISTINCT column)` |
| Which values appear more than once | `GROUP BY column HAVING COUNT(*) > 1` |
| Smallest and largest | `MIN(column)`, `MAX(column)` |
| How often each value appears | `GROUP BY column` with `COUNT(*)` |
| Days between two dates | `DATE_DIFF(later_date, earlier_date, DAY)` |
| Length of a text value | `LENGTH(column)` |
| Whether text matches a pattern | `REGEXP_CONTAINS(column, r'^[A-Z]{2}-[0-9]{5}$')` |
| Compare upper and lower case | `column = UPPER(column)`, `INITCAP(column)` |

??? example "Example: finding repeated business keys"
    ```sql
    SELECT ProductId, COUNT(*) AS rows_in_dim
    FROM `yourname_dw.dimProduct`
    GROUP BY ProductId
    HAVING COUNT(*) > 1
    ORDER BY rows_in_dim DESC;
    ```

    Then look at one of them:

    ```sql
    SELECT *
    FROM `yourname_dw.dimProduct`
    WHERE ProductId = 'paste-one-here';
    ```

---

## Part 3: Raise It, Don't Fix It

You will have found problems. What should you do about them?

For most data problems the answer is: **don't quietly fix them in the warehouse**. The warehouse should be a faithful copy of the source. If you change the data:

- The warehouse no longer agrees with the source system - and the next load brings the problem back
- Nobody else learns the source has a problem
- You might be wrong: two lines that look like duplicates may be two genuine items

Instead, **raise** each one with whoever owns the data, with the evidence: the test, the query, and the records. Fix it in the source, or agree a rule (and document it) for how the warehouse should handle it.

For each problem in your findings log, add a column: **what would you raise, and with whom?**

---

## Summary

| Concept | Key point |
|---|---|
| Four levels | Entity and column: review the design. Record and value: test with SQL |
| Cross-checking | Ask the warehouse and the source the same question - the answers must match |
| Floating point | Totals of `FLOAT64` columns differ in the last decimals - compare rounded values, store money as `NUMERIC` |
| Matching counts aren't enough | Duplicates, non-unique keys and inconsistent formats all hide behind a correct row count |
| Raise, don't fix | Report data problems to the data owner with evidence; don't silently change the warehouse |

---

## Stretch Tasks

1. **Automated tests:** BigQuery's `ASSERT` statement stops with an error if a test fails:

    ```sql
    ASSERT (SELECT COUNT(*) FROM `yourname_dw.FACTOrderItem`) =
           (SELECT COUNT(*) FROM `yourname_dw.SuperstoreStaging`)
    AS 'Fact table and staging have different row counts';
    ```

    Turn three of your tests into `ASSERT` statements and run them together. In a real pipeline these would run after every load.

2. **A test results view:** create a view `vw_test_results` that returns one row per test - `test_name`, `expected`, `actual`, `passed` - using `UNION ALL`. Anyone could then check the warehouse with one query.

3. **Column level:** list every column in staging and find where it ended up in the warehouse (`INFORMATION_SCHEMA.COLUMNS` lists the columns of every table in your dataset). Has anything been lost?

---

*After lunch: the model solution, then reporting on your cubes.*
