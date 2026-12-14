## 1.11 - Query your warehouse

**Learner page: docs/day1/query-your-dw.md**

- Open with one learner sharing their database diagram (or share `ERD.png`)
- The point: the warehouse is built for SELECT - now use it
- Every query starts `FROM FACTSale` and joins the dims it needs
- Q2 needs two joins (country -> region): the snowflake in action
- Q3: "Unknown" tops the list - a third of units have no location. Park it for Friday
- Q5 is a first test: fact total must match staging (80,684)
- Answers in the chat as they go; share the model SQL at the end
- Detail and answers: `docs/day1/query-your-dw-answers.md`
