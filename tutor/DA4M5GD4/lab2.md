## Partitioning - setup, baseline vs partitioned

- Learners create `yourname_bq`, then `order_items_baseline` and `order_items_partitioned`
- `order_items_baseline` is used again for materialized views - make sure everyone creates it
- Query B again with the `WHERE` commented out: the saving goes, back to about 7MB
- Checkpoint: bytes scanned for Query A and Query B in the chat

### Text for the WebEx chat
```text
## Lab: Baseline vs Partitioning
https://qaalabs.github.io/DA4M5G/day4/21-partitioning/

Baseline:|https://qaalabs.github.io/DA4M5G/day4/21-partitioning/
```
