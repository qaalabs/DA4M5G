## Staging to dims to fact - reading the snowflake

- Put a learner's database diagram on screen (or `ERD.png` from the Day 1 folder) and read it together: which table is the fact? Which are dims? Which dim doesn't touch the fact table?
- Snowflake: Country links to Region, not to the fact. Tomorrow is a **star**: every dim links straight to the fact
- Inconsistent keys: SalesChannel, Region and Country have surrogate keys; Customer and Product kept business keys. Tomorrow every dim gets an SK
- Which questions can this warehouse answer? Units sold by channel and region per month - yes. Revenue? Only by multiplying by `stdPrice` - not stored in the fact
- Day 1 runs light. If there's time, learners sketch the ERD from memory on paper or in draw.io, then compare with the diagram
