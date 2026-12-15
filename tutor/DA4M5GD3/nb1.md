## Notebook 1 - Colab and the staging table

- Paste the learner page `day3/notebooks.md` (or the NB1 Colab link) in the chat. Everyone: File -> Save a copy in Drive first, and sign in with the Google account that has the project roles
- Parts 1-3 only: Colab, load the staging table, explore it. Learners run the cells; each pandas check is paired with Tuesday's SQL (`SELECT COUNT(*)`, `SELECT TOP 10 *`)
- The load matches Tuesday's `BULK INSERT`: same column names (`Order_Date`, `Sub_Category`), dates read as day/month/year, Postal Code kept as text
- Each Colab session is a fresh machine: after a disconnect, Runtime -> Run before
- Checkpoint at 10 min: "type your staging row count in the chat" (9,994). Anyone silent is stuck in sign-in or the load
- Stop everyone at the Part 4 heading
