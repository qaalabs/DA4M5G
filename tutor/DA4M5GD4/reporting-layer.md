## A reporting layer - cubes on your warehouse

- Slides: why build a warehouse; staging -> warehouse -> cubes -> tool; four words; the cube picture; SELECT A vs B; every cube gets checked; today's cubes
- Open with "what is the warehouse for?" in the chat before the reveal
- At "Four words", share the cube page: the region and year table
- At the cube picture, ask "which blocks add up to sales for 2017?" - the bottom layer, 12 blocks
- If asked about `GROUP BY CUBE(...)`: SQL has a `CUBE` keyword that adds all the subtotals for you. We leave those out because the reporting tool does its own totals
- Don't give away the Cube1 trap (4,904 vs 4,983) - the 12:00 report-back uses it
- Last slide: learners post their own dataset name in the chat, not "yes". Anyone missing the seven tables re-runs Notebook 3 during the Cube0 demo

### Text for the WebEx chat
```text
## What Is a Cube?
https://qaalabs.github.io/DA4M5G/day4/what-is-a-cube/

Cube:|https://qaalabs.github.io/DA4M5G/day4/what-is-a-cube/
```
