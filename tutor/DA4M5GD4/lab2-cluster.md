## Pruning and clustering

- Everyone must run Query C and Query D and see the difference - the most important idea in the lab
- Same count, different bytes: "once the date is text, BigQuery can't tell which partitions to read"
- Then the clustered table and Queries E and F. Fill in the comparison table
- E and F scan about the same: each day's partition is a few KB, so there are no blocks to skip. Ask "why no saving?" before they open the answer - clustering needs about 64 MB or more
- "Partition or Cluster", the inventory table and the stretch tasks are for fast finishers

### Text for the WebEx chat
```text
## Lab: Pruning and Clustering
https://qaalabs.github.io/DA4M5G/day4/22-clustering/

Pruning:|https://qaalabs.github.io/DA4M5G/day4/22-clustering/
```
