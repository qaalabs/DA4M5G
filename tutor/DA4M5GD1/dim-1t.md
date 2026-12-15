## 1.2.1 - Step 2: Create and populate dim tables

**Slides: slides/dim-1t.md**

**File: Day 1 - Building simple DW/Step 2 - Create and populate dim tables.txt** (from the top to TASK 1)

- Short deck first: the activity and the four moves, then share SSMS for the demo
- Build order: ask why the fact table can't come first (it needs the dimension keys)
- Ask for a guess at the number of channels before running `SELECT DISTINCT`
- Stress `SELECT DISTINCT`: the fundamental statement for dim tables
- `MAX(LEN(...))`: size the column to what it needs, not what the wizard guessed
- Check: 3 rows
- Detail: `docs/day1/step2-dim-demo.md`
