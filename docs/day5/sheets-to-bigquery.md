# Google Sheets to BigQuery

## Learning Objectives

By the end of this page you will be able to:

- Make a BigQuery table that reads from a Google Sheet
- Join data from a Sheet to your warehouse
- Change the Sheet and see the change in BigQuery

---

Some data never reaches a warehouse. Targets, budgets and lists of codes often live in a Sheet that someone looks after by hand. BigQuery can read that Sheet directly.

---

## 1. Make a Sheet of Targets

Open a new Sheet (https://sheets.new), call it `Region Targets` and type this in, starting in cell A1:

| Region | Target |
|---|---|
| West | 240000 |
| East | 225000 |
| Central | 150000 |
| South | 120000 |

These are sales targets for 2017. Type plain numbers, with no commas or currency signs. Then copy the Sheet's link from the address bar.

---

## 2. Make It a BigQuery Table

1. In the BigQuery console, find your dataset `yourname_dw`. Click the three dots next to it, then **Create table**
2. **Create table from:** `Drive`
3. **Drive URI:** paste the link to your Sheet
4. **File format:** `Google Sheet`
5. **Table:** `RegionTargets`
6. **Schema:** tick **Auto detect**
7. Click **Create table**

??? question "Rather use SQL?"
    This makes the same table. Paste in the link to your own Sheet:

    ```sql
    CREATE OR REPLACE EXTERNAL TABLE `yourname_dw.RegionTargets` (
      Region STRING,
      Target FLOAT64
    )
    OPTIONS (
      format = 'GOOGLE_SHEETS',
      uris = ['paste-your-sheet-link-here'],
      skip_leading_rows = 1
    );
    ```

Check it worked:

```sql
SELECT * FROM `yourname_dw.RegionTargets`;
```

You should see your four rows. The data is still in the Sheet. BigQuery reads it each time you run a query, which is why it is called an **external table**.

---

## 3. Did Each Region Hit Its Target?

Join your Sheet to `MegaCube`. Replace each `___`:

```sql
SELECT t.Region,
       t.Target,
       ROUND(SUM(m.Total_Sales), 0) AS Actual,
       IF(SUM(m.Total_Sales) >= t.Target, 'Hit', 'Missed') AS Result
FROM `yourname_dw.RegionTargets` t
JOIN `yourname_dw.MegaCube` m ON t.___ = m.___
WHERE m.Year = 2017
GROUP BY t.Region, t.Target
ORDER BY Actual DESC;
```

??? success "Solution"
    ```sql
    SELECT t.Region,
           t.Target,
           ROUND(SUM(m.Total_Sales), 0) AS Actual,
           IF(SUM(m.Total_Sales) >= t.Target, 'Hit', 'Missed') AS Result
    FROM `yourname_dw.RegionTargets` t
    JOIN `yourname_dw.MegaCube` m ON t.Region = m.Region
    WHERE m.Year = 2017
    GROUP BY t.Region, t.Target
    ORDER BY Actual DESC;
    ```

    | Region | Target | Actual | Result |
    |---|---|---|---|
    | West | 240,000 | 250,128 | Hit |
    | East | 225,000 | 213,083 | Missed |
    | Central | 150,000 | 147,098 | Missed |
    | South | 120,000 | 122,906 | Hit |

---

## 4. Change the Sheet

Central's manager has agreed a lower target. In your **Sheet**, change Central from 150000 to **145000**.

Now run the same query again in BigQuery. You didn't load anything, but the answer has changed: Central has hit its target.

??? question "So why not keep everything in Sheets?"
    Anyone who can edit the Sheet can change your report, and a word typed into the Target column can break the query. A Sheet is fine for a small list that one person looks after. Orders and sales belong in the warehouse.

---

## Finished Early?

- Add a `Manager` column to a **new** Sheet of regions, make a second table from it and join it in too
- Spell a region wrong in the Sheet and run the query again. What happens to that row, and which test would catch it?

---

## Stop Here

Post in the chat: **which Sheet at work would you connect to a warehouse?**

After lunch: **Data Studio**.
