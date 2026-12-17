# Trainer Notes

## Day 1 ~ Data Warehouse Theory

### Session 1

- `09:30` **Slides**: 🌅 Welcome to Day 1 DA4 Module 5G (10 mins)
- `10:00` Module overview - one warehouse, three platforms (10 mins)
- `10:10` **Discussion**: Learner introductions - the data platforms you use at work (30 mins)

### Session 2

- `11:00` **Slides**: OLTP vs OLAP (20 mins)
- `11:20` **Discussion**: Your systems: OLTP or OLAP? (10 mins)
- `11:30` **Demo**: [1.1.1 - Step 1: Create database and load Sales.txt](day1/step1-load-demo.md) (20 mins)
- `11:50` **Activity**: [1.1.2 - Step 1: Load the staging table](day1/step1-load-staging.md) (20 mins)

### Session 3

- `13:20` **Slides**: Dimension and fact tables (10 mins)
- `13:30` **Slides**: [1.2.1 - Step 2: Create and populate dim tables](day1/step2-dim-demo.md) (10 mins)
- `13:40` **Activity**: [1.2.2 - Step 2: Learners repeat the demo](day1/step2-saleschannel.md) (10 mins)
- `13:50` **Practice**: [1.2.3 - Step 2: Region and Customer](day1/step2-region-customer.md) (10 mins)
- `14:00` **Demo**: [1.2.4 - Step 2 solution: Region and Customer](day1/step2-region-customer-solution.md) (10 mins)
- `14:10` **Practice**: [1.2.5 - Step 2: Product and Country](day1/step2-product-country.md) (10 mins)
- `14:20` **Demo**: [1.2.6 - Step 2 solution: Product and Country](day1/step2-product-country-solution.md) (10 mins)

### Session 4

- `14:50` **Demo**: [1.3.1 - Step 3: Create and populate the fact table](day1/step3-fact-demo.md) (20 mins)
- `15:10` **Activity**: [1.3.2 - Step 3: Build FACTSale](day1/step3-build-factsale.md) (10 mins)
- `15:20` **Activity**: [Query your warehouse](day1/query-your-dw.md) (30 mins)

---

## Day 2 ~ Building a Data Warehouse

### Session 1

- `09:30` **Slides**: 🌅 Welcome to Day 2 DA4 Module 5G (10 mins)
- `09:50` **Slides**: [Monday recap - staging, dims, fact](day2/monday-recap.md) (10 mins)
- `10:00` **Demo**: [2.1.1 - Step 1: Load Superstore.csv (BULK INSERT)](day2/step1-bulk-insert-demo.md) (10 mins)
- `10:10` **Activity**: [2.1.2 - Step 1: Load the staging table](day2/step1-load-staging.md) (10 mins)
- `10:20` **Practice**: [2.2.1 - Step 2: Create the dim tables](day2/step2-create-dims.md) (20 mins)

### Session 2

- `11:00` **Demo**: [2.2.2 - Step 2 solution: when the business key isn't unique](day2/step2-solution.md) (20 mins)
- `11:20` **Practice**: [2.3.1 - Step 3: Populate the dim tables](day2/step3-populate-dims.md) (10 mins)
- `11:30` **Demo**: [2.3.2 - Step 3 solution: why 632 and 1,894?](day2/step3-solution.md) (20 mins)
- `11:50` **Demo**: [2.4.1 - Step 4: dimDate](day2/step4-dimdate-demo.md) (20 mins)

### Session 3

- `13:20` **Demo**: [2.5.1 - Step 5: Create FACTOrderItem](day2/step5-fact-demo.md) (20 mins)
- `13:40` **Practice**: [2.5.2 - Step 5: Populate the fact table](day2/step5-populate-fact.md) (20 mins)
- `14:00` **Demo**: [2.5.3 - Step 5 solution: 9,994 or 10,372?](day2/step5-solution.md) (10 mins)
- `14:10` **Activity**: [Query your star](day2/query-your-star.md) (20 mins)

### Session 4

- `14:50` Design a Data Warehouse - brief (10 mins)
- `15:00` **Breakout**: [👥 Design a Data Warehouse](day2/design-a-dw.md) (30 mins)
- `15:30` **Report-Back**: [Design a Data Warehouse - share](day2/design-answers.md) (20 mins)

---

## Day 3 ~ Build DW with Colab and BQ

### Session 1

- `09:30` **Slides**: 🌅 Welcome to Day 3 DA4 Module 5G (10 mins)
- `09:40` **Slides**: Tuesday's warehouse - the counts to match today (10 mins)
- `09:50` **Practice**: [Notebook 1 - Colab and the staging table](day3/notebooks.md) (10 mins)
- `10:00` **Demo**: [SQL to pandas in six moves](day3/pandas-sql-demo.md) (20 mins)
- `10:20` **Activity**: Notebook 1 - Task 1: explore the staging data (10 mins)
- `10:30` **Report-Back**: Task 1 answers - staging in SQL Server vs pandas (10 mins)

### Session 2

- `11:00` **Demo**: Notebook 2 - SQL to pandas: dimShipMode and dimProduct (20 mins)
- `11:20` **Practice**: Notebook 2 - Task 1: dimCustomer and dimGeog (20 mins)
- `11:40` **Demo**: Notebook 2 - Check your counts, then dimDate (10 mins)
- `11:50` **Practice**: Notebook 2 - Task 2: the fact table (20 mins)
- `12:10` **Report-Back**: Tuesday's final check - every table ticked? (10 mins)

### Session 3

- `13:20` **Activity**: Notebook 2 - Task 3: check the measures (10 mins)
- `13:30` **Consolidation**: Same warehouse? Compare with Tuesday's counts (10 mins)
- `13:40` **Demo**: Notebook 3 - Sign in and create your own dataset (10 mins)
- `13:50` **Practice**: Notebook 3 - Load and query your warehouse in BigQuery (20 mins)
- `14:10` **Report-Back**: Task 1 answers - your warehouse in the BigQuery console (10 mins)
- `14:20` **Consolidation**: One warehouse, three tools - what an ETL tool does (10 mins)

### Session 4

- `14:50` **Slides**: What BigQuery is and how it charges (10 mins)
- `15:00` **Practice**: [BigQuery console - explore and run your first queries](day3/lab1-console-and-cost.md) (20 mins)
- `15:20` **Report-Back**: Bytes scanned: what did SELECT * cost? (10 mins)
- `15:30` **Practice**: BigQuery console - estimate cost before you run (20 mins)

---

## Day 4 - BigQuery

### Session 1

- `09:30` **Slides**: [🌅 Welcome to Day 4 DA4 Module 5G](day4/trainer-delivery-approach.md) (10 mins)
- `09:40` **Slides**: Partitioning and clustering - skipping rows (10 mins)
- `09:50` **Practice**: [Partitioning - setup, baseline vs partitioned](day4/21-partitioning.md) (20 mins)
- `10:10` **Report-Back**: Partitioning - Query A vs Query B: what did partitioning save? (10 mins)
- `10:20` **Practice**: [Pruning and clustering](day4/22-clustering.md) (20 mins)

### Session 2

- `11:00` **Discussion**: Partitioning - Debrief: what would you partition at work? (10 mins)
- `11:10` **Slides**: [What is a cube? A reporting layer on your warehouse](day4/what-is-a-cube.md) (10 mins)
- `11:20` **Demo**: [Cube0 - DateSales, Cube0, SELECT A vs SELECT B](day4/31-cube0.md) (20 mins)
- `11:40` **Practice**: [Cube1 - Part A: write the query](day4/32-cube1.md) (20 mins)
- `12:00` **Report-Back**: Cube1 - 4,904 or 4,983? (10 mins)
- `12:10` **Activity**: [Cube1 - Part B: save it and use it](day4/32a-use-cube1.md) (10 mins)

### Session 3

- `13:20` **Practice**: [Cube2](day4/33-cube2.md) (20 mins)
- `13:40` **Report-Back**: Cube2 - Same count, same weeks? (10 mins)
- `13:50` **Practice**: [Cube3 - built from Cube2](day4/34-cube3.md) (20 mins)
- `14:10` **Demo**: [Materialized views](day4/35-materialized-views.md) (10 mins)
- `14:20` **Discussion**: Cubes - Debrief: why cubes? (10 mins)

### Session 4

- `14:50` **Slides**: BigQuery ML - predicting with SQL (10 mins)
- `15:00` **Practice**: [BigQuery ML - Part A: prepare the data and train the model](day4/41-training.md) (20 mins)
- `15:20` **Report-Back**: [BigQuery ML - Part B: accuracy, precision or recall?](day4/42-evaluate.md) (10 mins)
- `15:30` **Practice**: [BigQuery ML - Part C: weights and predictions](day4/43-predictions.md) (10 mins)
- `15:40` **Discussion**: BigQuery ML - Debrief: who would use the risk tiers? (10 mins)

---

## Day 5 ~ Testing and Reporting

### Session 1

- `09:30` **Slides**: 🌅 Welcome to Day 5 DA4 Module 5G (10 mins)
- `09:40` **Demo**: From counts to tests (10 mins)
- `09:50` **Practice**: [Test your warehouse in a notebook](day5/lab5-testing.md) (20 mins)
- `10:10` **Report-Back**: [What failed, and who would you tell?](day5/testing-model-solution.md) (10 mins)
- `10:20` **Practice**: [MegaCube: one view for five questions](day5/megacube.md) (20 mins)

### Session 2

- `11:00` **Demo**: BigQuery to Google Sheets (10 mins)
- `11:10` **Practice**: [MegaCube in Google Sheets](day5/sheets-from-bigquery.md) (20 mins)
- `11:30` **Demo**: Google Sheets to BigQuery (10 mins)
- `11:40` **Practice**: [Did each region hit its target?](day5/sheets-to-bigquery.md) (20 mins)
- `12:00` **Report-Back**: Where would you use this at work? (10 mins)

### Session 3

- `13:10` **Demo**: Connect Data Studio to MegaCube (10 mins)
- `13:20` **Practice**: [Data Studio on your reporting layer](day5/lab5-looker-studio.md) (20 mins)
- `13:40` **Report-Back**: Checkpoint: is everyone connected? (10 mins)
- `13:50` **Practice**: Finish your report (20 mins)
- `14:10` **Report-Back**: Show your report (20 mins)

### Session 4

- `14:50` **Discussion**: The week: one warehouse, built, moved, tested, reported (20 mins)

---
