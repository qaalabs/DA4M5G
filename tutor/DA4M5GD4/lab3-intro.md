## Lab 3 - A reporting layer on your warehouse

- Back to **their own** warehouse, `yourname_dw`, from Wednesday. Anyone missing the seven tables re-runs Notebook 3
- Draw the architecture: staging -> warehouse (dims + fact) -> reporting layer (cubes) -> reporting tool. "Why build a warehouse at all? For reporting."
- A cube is a GROUP BY view along several dimensions. The reporting tool reads cubes, not the fact table
- Every query needs `yourname_dw` replaced with their own dataset name - the most common error today
