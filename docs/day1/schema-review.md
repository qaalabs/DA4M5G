# Schema review: reading the snowflake (trainer)

Ask a learner to share their screen with their database diagram, or share `ERD.png` from the Day 1 folder yourself.

| Question | Answer |
|---|---|
| Which table is the fact? | `FACTSale` |
| Which are the dims? | SalesChannel, Customer, Product, Country, Region |
| Which dim doesn't touch the fact? | Region - Country links to it, not the fact. That makes this a **snowflake**. Tomorrow is a **star**: every dim links straight to the fact |
| Are the keys consistent? | No. SalesChannel, Region and Country have surrogate keys; Customer and Product kept business keys. Tomorrow every dim gets an SK |
| Units sold by channel and region per month? | Yes |
| Revenue? | Only by multiplying by `stdPrice`, which isn't stored in the fact |

## Spare time

Day 1 runs light. Learners sketch the ERD from memory in draw.io, then compare it with the diagram. One or two share their screen.
