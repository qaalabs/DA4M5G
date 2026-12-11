## Monday recap - staging, dims, fact

Quick questions to the room, cold-call gently:
- What's the build order? (file -> staging -> dims -> fact)
- How many rows must the fact table have? (the same as staging)
- Surrogate key or business key: which do we trust, and why?
- What made Monday's schema a snowflake? (Country -> Region: a dim that doesn't touch the fact)

Today, per the Step 1 file: the same process again, "taken to a new level" - every dim gets a surrogate key, a star schema, denormalising, a date dimension, and a join with a trap in it. It's harder, but should feel easier because it's the second time.
