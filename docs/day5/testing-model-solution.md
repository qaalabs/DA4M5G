# Testing - Model Solution (trainer)

Based on DA4M5 Activity 5 Step 3, rewritten for BigQuery and for the warehouse built on Wednesday. Every expected result below was checked against the same build of `Superstore.csv`.

Reference only: Notebook 4 covers four of these checks. Use the rest to answer questions, or for learners who finish early.

The message for the whole walkthrough: **raise it, don't fix it.**

---

## Record level

### Row counts

```sql
SELECT COUNT(*) FROM `yourname_dw.FACTOrderItem`;      -- 9,994
SELECT COUNT(*) FROM `yourname_dw.SuperstoreStaging`;  -- 9,994
```

### Dimension counts vs staging

```sql
SELECT COUNT(*) FROM `yourname_dw.dimProduct`;                                                    -- 1,894
SELECT COUNT(*) FROM (SELECT DISTINCT Product_ID, Product_Name, Category, Sub_Category
                      FROM `yourname_dw.SuperstoreStaging`);                                      -- 1,894
SELECT COUNT(*) FROM `yourname_dw.dimGeog`;                                                       -- 632
SELECT COUNT(*) FROM (SELECT DISTINCT Country, Region, State, City, Postal_Code
                      FROM `yourname_dw.SuperstoreStaging`);                                      -- 632
```

### Uniqueness of keys

```sql
-- dimCustomer is fine: 794 rows, 794 surrogate keys, 794 business keys
SELECT COUNT(*), COUNT(DISTINCT Customer_SK), COUNT(DISTINCT CustomerId) FROM `yourname_dw.dimCustomer`;

-- dimProduct is not: 1,894 rows, 1,894 surrogate keys, 1,862 business keys
SELECT COUNT(*), COUNT(DISTINCT Product_SK), COUNT(DISTINCT ProductId) FROM `yourname_dw.dimProduct`;

-- the 32 Product IDs with more than one name
SELECT ProductId, COUNT(*) AS no_of_records
FROM `yourname_dw.dimProduct`
GROUP BY ProductId
HAVING COUNT(*) > 1;

-- dimGeog: 632 rows, 631 postal codes. One postal code, two cities: 92024 = Encinitas and San Diego
SELECT PostalCode, COUNT(*) AS no_of_records, STRING_AGG(City, ', ') AS cities
FROM `yourname_dw.dimGeog`
GROUP BY PostalCode
HAVING COUNT(*) > 1;
```

The surrogate key is why the warehouse copes: we never relied on the business key being unique. This is Tuesday's trap seen from the testing side.

### Duplicates

```sql
-- Order lines with the same order and product: 8 pairs
SELECT Order_ID, Product_Name, COUNT(*) AS counts
FROM `yourname_dw.SuperstoreStaging`
GROUP BY Order_ID, Product_Name
HAVING COUNT(*) > 1;

-- Look at all 16 rows
SELECT Row_ID, Order_ID, Product_Name, Sales, Quantity, Discount, Profit
FROM `yourname_dw.SuperstoreStaging`
WHERE STRUCT(Order_ID, Product_Name) IN (
        SELECT AS STRUCT Order_ID, Product_Name
        FROM `yourname_dw.SuperstoreStaging`
        GROUP BY Order_ID, Product_Name
        HAVING COUNT(*) > 1)
ORDER BY Order_ID, Row_ID;
```

Only **US-2014-150119** (rows 3406 and 3407) is identical in every value. The other 7 have different quantities and sales - for example CA-2016-137043 has 6 lamps for $572.76 and 3 for $286.38. They could be genuine separate lines.

```sql
-- Were they loaded? Of course they were.
SELECT * FROM `yourname_dw.FACTOrderItem` WHERE Row_Id IN (3406, 3407);
```

**What to do:** nothing in the warehouse. Raise US-2014-150119 with the data owner; note the other 7 as "possible duplicates, probably genuine".

---

## Value level

### Totals (floating point)

```sql
SELECT 'Staging' AS source, SUM(Quantity) AS total_qty, SUM(Sales) AS total_sales FROM `yourname_dw.SuperstoreStaging`
UNION ALL SELECT 'Fact',  SUM(Qty),       SUM(Sales)       FROM `yourname_dw.FACTOrderItem`
UNION ALL SELECT 'Cube1', SUM(Total_Qty), SUM(Total_Sales) FROM `yourname_dw.Cube1`
UNION ALL SELECT 'Cube2', SUM(Total_Qty), SUM(Total_Sales) FROM `yourname_dw.Cube2`;
```

Quantity is 37,873 everywhere. Sales is 2,297,200.86 everywhere **when rounded to 2 places**, but the unrounded values differ in about the 9th decimal place (the exact digits vary between runs and engines). `SELECT 0.1 + 0.2` shows why. Fix for real systems: store money as `NUMERIC`.

### Ranges

```sql
SELECT MIN(Sales), MAX(Sales), MIN(Qty), MAX(Qty), MIN(Discount), MAX(Discount), MIN(Profit), MAX(Profit)
FROM `yourname_dw.FACTOrderItem`;
```

| | Min | Max |
|---|---|---|
| Sales | 0.444 | 22,638.48 |
| Qty | 1 | 14 |
| Discount | 0 | 0.8 |
| Profit | -6,599.978 | 8,399.976 |

Same in staging. **1,871 rows have negative profit** - is that wrong? No: discounted items sold at a loss. A range check needs a business answer, not just SQL.

### Distinct counts and frequencies

```sql
SELECT COUNT(DISTINCT Order_Date)   FROM `yourname_dw.SuperstoreStaging`;  -- 1,237
SELECT COUNT(DISTINCT OrderDate_SK) FROM `yourname_dw.FACTOrderItem`;      -- 1,237

-- Frequencies: same in staging and the warehouse
SELECT Ship_Mode, COUNT(*) AS no_of_records FROM `yourname_dw.SuperstoreStaging` GROUP BY Ship_Mode ORDER BY no_of_records DESC;
SELECT s.ShipMode, COUNT(*) AS no_of_records
FROM `yourname_dw.FACTOrderItem` f JOIN `yourname_dw.dimShipMode` s ON f.ShipMode_SK = s.ShipMode_SK
GROUP BY s.ShipMode ORDER BY no_of_records DESC;
```

### Business rules

```sql
-- Shipped before ordered: none
SELECT COUNT(*) FROM `yourname_dw.SuperstoreStaging` WHERE Ship_Date < Order_Date;   -- 0

-- "Same Day" orders not shipped on the order date: 24
SELECT Order_ID, Order_Date, Ship_Date
FROM `yourname_dw.SuperstoreStaging`
WHERE Ship_Mode = 'Same Day' AND Ship_Date <> Order_Date;
```

24 rows of "Same Day" shipping that weren't. Raise it: either the ship mode or the date is wrong.

### dimDate coverage (entity level, really)

```sql
SELECT MIN(DateValue), MAX(DateValue) FROM `yourname_dw.dimDate`;     -- 2014-01-03 to 2017-12-30
SELECT MIN(ShipDate),  MAX(ShipDate)  FROM `yourname_dw.FACTOrderItem`; -- 2014-01-07 to 2018-01-05
SELECT COUNT(*) FROM `yourname_dw.FACTOrderItem` WHERE ShipDate > '2017-12-30';  -- 48
```

`dimDate` was built from order dates, so 48 ship dates fall outside it. That is fine today (the fact table stores `ShipDate` as a date, not a key), but a requirement to report by ship week or ship quarter could not be met. Good example of the entity level: does the design support the requirements?

### Formats and consistency

```sql
-- Customer IDs that break the pattern: 3 (Co-12640, Dl-13600, Dp-13240)
SELECT CustomerId, CustomerName
FROM `yourname_dw.dimCustomer`
WHERE NOT REGEXP_CONTAINS(CustomerId, r'^[A-Z]{2}-[0-9]{5}$');
```

Two of them also have badly cased names (`Dorris liebe`, `Dean percer`). The three IDs are also why 46 Customer_SK values differ between Tuesday's SQL Server warehouse and Wednesday's (SQL Server sorts ignoring case, pandas doesn't).

```sql
-- Postal codes: 51 dimGeog rows (438 staging rows) have 4 digits
SELECT State, LENGTH(PostalCode) AS digits, COUNT(*) AS locations
FROM `yourname_dw.dimGeog`
GROUP BY State, digits
HAVING digits <> 5
ORDER BY State;
```

All in Connecticut, Maine, Massachusetts, New Hampshire, New Jersey and Rhode Island: US postal codes there start with 0, and the leading zero has been lost somewhere upstream (a spreadsheet treating them as numbers). Yet Vermont's `05408` kept its zero - so the source is inconsistent. Raise it; don't pad them in the warehouse without agreement.

```sql
-- One customer name, two IDs: Aaron Bergman (AB-10015 and AB-90015)
SELECT CustomerName, STRING_AGG(CustomerId, ', ') AS ids
FROM `yourname_dw.dimCustomer`
GROUP BY CustomerName
HAVING COUNT(*) > 1;

-- 16 product names that have more than one Product ID
SELECT ProductName, COUNT(DISTINCT ProductId) AS ids
FROM `yourname_dw.dimProduct`
GROUP BY ProductName
HAVING COUNT(DISTINCT ProductId) > 1;
```

Two Aaron Bergmans could be two people - or one customer entered twice. Only the data owner can say.

```sql
-- Hidden characters: 47 product names (225 staging rows) contain a non-breaking space instead of a normal space
SELECT ProductId, ProductName
FROM `yourname_dw.dimProduct`
WHERE REGEXP_CONTAINS(ProductName, '\u00a0');
```

They look identical on screen. A report filtering on `ProductName = 'Imation Secure+ ...'` typed with normal spaces finds nothing. Unlikely to be found by learners - a good one to show.

---

## Findings summary

| Finding | Level | Count | Action |
|---|---|---|---|
| Fact rows = staging rows | Record | 9,994 | Pass |
| Product IDs with more than one name | Record | 32 | Raise; warehouse copes via surrogate key |
| Postal code covering two cities (92024) | Record | 1 | Raise; warehouse copes via surrogate key |
| True duplicate order line (US-2014-150119) | Record | 1 pair | Raise |
| Possible duplicates with different values | Record | 7 pairs | Note; probably genuine |
| Sales totals differ in late decimals | Value | - | Round in tests; `NUMERIC` for money |
| Negative profit | Value | 1,871 rows | Valid - discounts |
| "Same Day" not shipped same day | Value | 24 rows | Raise |
| Ship dates outside dimDate | Entity | 48 rows | Design decision: extend dimDate if ship-date reporting is needed |
| Customer IDs not matching the pattern | Value | 3 | Raise |
| Postal codes missing the leading zero | Value | 51 locations / 438 rows | Raise |
| One name, two Customer IDs (Aaron Bergman) | Value | 1 | Raise |
| Product names with more than one Product ID | Value | 16 | Raise |
| Product names containing non-breaking spaces | Value | 47 products / 225 rows | Raise |
