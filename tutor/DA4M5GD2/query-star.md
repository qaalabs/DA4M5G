## Query your star

**Learner page: docs/day2/query-your-star.md**

- The payoff: Monday's questions again, on a real star
- Every query starts `FROM FACTOrderItem` and joins the dims it needs
- Q2-Q3: no `YEAR()` - dimDate already holds year and month. That's what it's for
- Q5: one join for segment - the denormalising decision from the Step 2 solution
- Totals too high? Their fact table has 10,372 rows - back to the Step 5 solution
- Answers in the chat as they go; share the model SQL at the end
- Don't compare fact totals with staging - that's Friday's first test
- Detail and answers: `docs/day2/query-your-star-answers.md`
