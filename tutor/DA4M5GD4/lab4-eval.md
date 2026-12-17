## BigQuery ML - Part B: accuracy, precision or recall?

- Ask: "If 81% of lines don't lose money, what accuracy would always guessing 'no loss' get?"
- Run `ML.EVALUATE` on your screen, then collect recall from the chat
- Expect about: accuracy 0.93, recall over 0.90, precision 0.75, ROC AUC 0.98
- Ask: "Would you use it?" (Yes - it finds more than 9 in 10 losses, in a year it had never seen)
