## Lab 3 - A reporting layer on your warehouse

- Back to **their own** warehouse, `yourname_dw`, from Wednesday. Check everyone has the seven tables before they start - anyone missing them re-runs Notebook 3
- Draw the architecture: staging -> warehouse (dims + fact) -> reporting layer (cubes) -> reporting tool. "Why build a warehouse at all? For reporting."
- A cube is a GROUP BY view along several dimensions. The reporting tool reads cubes, not the fact table
- Demo Part 1 (DateSales, Cube0) on your screen, including SELECT A vs SELECT B. Be honest: on 9,994 rows there is no visible speed difference - the point is what happens at scale (Lab 1's bytes)
- Every query needs `yourname_dw` replaced with their own dataset name - the most common error today
