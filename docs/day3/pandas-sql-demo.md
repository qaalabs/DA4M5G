# SQL to pandas in six moves (trainer)

**Notebook:** Notebook 1, Part 4 "SQL to pandas in Six Moves" (`nb1_learner.ipynb`)

Learners have just finished Parts 1-3 (load and first look). Many don't know Python, and some don't know SQL well. This demo gives them just enough pandas for Task 1 at 10:20, and nothing more.

Share your screen in your own copy of Notebook 1, with Parts 1-3 already run.

## How to run it

For each move:

1. **Say the SQL out loud first** - it's the comment on the first line of the example cell
2. **Type the pandas live** rather than just running the cell, so they see it built up
3. **Run it** and point at the output
4. **Learners do the "Your turn" cell** - replace the `___`, run it, then type the answer in the chat. About 3 minutes a move in all; wait for most of the chat before moving on

Start with the three pieces of Python at the top of Part 4: `name = value`, text in quotes, `print(...)` (and that the last line of a cell is shown anyway).

## The six moves

| Move | SQL | pandas | Example output | Your turn | Answer |
|---|---|---|---|---|---|
| 1 | `SELECT Segment` | `staging['Segment']` | the column, 9,994 rows | `staging['Ship_Mode']` | the column |
| 2 | `SELECT DISTINCT Segment` | `staging['Segment'].unique()` | Consumer, Corporate, Home Office | `staging['Category'].unique()` | Furniture, Office Supplies, Technology |
| 2 | `SELECT DISTINCT Segment, Ship_Mode` | `staging[['Segment', 'Ship_Mode']].drop_duplicates()` | 12 rows | | |
| 3 | `COUNT(DISTINCT Segment)` | `staging['Segment'].nunique()` | 3 | `staging['State'].nunique()` | 49 |
| 4 | `SUM(Profit)`, `MAX(Quantity)` | `.sum()`, `.max()` | 286,397.02 and 14 | `Discount` `.min()`, `Quantity` `.sum()` | 0.0 and 37,873 |
| 5 | `WHERE Segment = 'Consumer'` | `consumer = staging[staging['Segment'] == 'Consumer']` | the first 5 Consumer rows | `west = staging[staging['Region'] == 'West']` | the first 5 West rows |
| 6 | `COUNT(*) ... WHERE` | `len(consumer)` | 5,191 | `len(west)` | 3,203 |

## What to point out

- **Move 1:** square brackets **and** quotes round the column name. Column names are Tuesday's: `Ship_Mode`, not `Ship Mode`
- **Move 2:** `.unique()` needs the brackets after it. For DISTINCT on several columns: **double** square brackets (a list of columns), then `.drop_duplicates()`. They need this in Part 5 and Notebook 2
- **Move 3:** `nunique` = **n**umber of **unique** values
- **Move 4:** the same pattern as Move 2 - column, dot, function, brackets
- **Move 5:** `==` not `=` (SQL uses one, Python two). The condition goes **inside** `staging[ ]`, so `staging` appears twice. Storing the result as `consumer` is like a temporary table
- **Move 6:** `len()` goes round the outside, not on the end - the one move that breaks the pattern

## Common errors in the "Your turn" cells

| Error | Cause |
|---|---|
| `KeyError: 'Ship Mode'` | wrong column name (space, wrong case) - check `staging.info()` |
| `NameError: name 'staging' is not defined` | Colab disconnected - Runtime -> Run before |
| `NameError: name 'west' is not defined` | Move 6 run before Move 5 |
| `SyntaxError` on Move 5 | `=` instead of `==` |
| output like `<bound method ...>` | brackets missing after `.unique` / `.nunique` |

## Finish

End on the summary table "The six moves" at the bottom of Part 4: it is the cheat sheet for Task 1. Part 5 (the Product ID trap) opens the next block, NB1-TASK.
