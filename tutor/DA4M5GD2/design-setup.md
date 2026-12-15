## Design a Data Warehouse - brief

**File: DA4M5-Design-Data-Warehouse.pdf** (pages 1-2 only)

- So far they've built someone else's design - now they design one
- Share pages 1-2 of the PDF on your screen. Page 3 is the possible answers - ask learners to design first, then compare
- WebEx breakout sessions of 3-4, one ERD per group, in any tool they can screen-share (draw.io, PowerPoint)
- Read the requirements aloud and stress the two exclusions - both break the Superstore habit:
  - No customer table: the lowest level is city, so location is just dimGeography
  - No weeks (or times): dimDate is day, month, quarter, year
- The point: design from what the business reports on, not from the source system or the last warehouse
- The tip in the PDF: 4 to 6 tables
