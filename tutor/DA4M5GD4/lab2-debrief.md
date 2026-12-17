## Partitioning - Debrief: what would you partition at work?

- Collect a few comparison-table numbers: baseline vs partitioned vs clustered
- Did Query D prune? Who guessed right before the break?
- "When would you NOT partition?" - small tables, or tables always read in full
- Name someone: "If you were designing a table at your employer, what would you partition on and why?"
- Flag `require_partition_filter` - used in production to stop accidental full-table scans
