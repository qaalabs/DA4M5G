## Test your warehouse and reporting views

- Visit each breakout room in the first 10 minutes to check they have started on their focus area
- What each area should find (full detail in `docs/day5/testing-model-solution.md`):
    - A: 32 Product IDs with two names; postal code 92024 covers Encinitas and San Diego
    - B: Sales totals differ in the late decimals only; Cube3 matches staging
    - C: 1,871 negative-profit rows (valid - discounts); 24 "Same Day" orders not shipped that day; 48 ship dates after dimDate ends
    - D: 8 order/product pairs repeated; only US-2014-150119 is a true duplicate
    - E: 3 Customer IDs break the pattern; postal codes missing their leading zero in 6 New England states; Aaron Bergman has two IDs
- Nudge, don't tell: "have you looked at the rows themselves?"
