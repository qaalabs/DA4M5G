# Monday recap (trainer)

| Question | Answer |
|---|---|
| What's the build order? | file -> staging -> dims -> fact |
| How many rows must the fact table have? | The same as staging |
| Surrogate key or business key: which do we trust? | Surrogate - business keys come from a system we don't control |
| What made Monday's schema a snowflake? | Region hangs off Country, not the fact: a dim that doesn't touch the fact |

## Today

Per the Step 1 file: the same process again, "taken to a new level" - every dim gets a surrogate key, a star schema, denormalising, a date dimension, and a join with a trap in it. It's harder, but should feel easier because it's the second time.
