# Notebooks

For IAM, here's what you need to do tonight in the GCP console:

**1. Create the project**

Go to https://console.cloud.google.com, create a new project called `ingwane-da4-608`. Make sure it is NOT under your ingwane.org organisation - select "No organisation" when creating it.

**2. Enable the BigQuery API**

In the project, go to APIs & Services → Enable APIs → search for BigQuery API → Enable it.

**3. Create the dataset**

Go to BigQuery → your project → Create Dataset → call it `superstore_dw`, leave everything else as default.

**4. Add learners**

Go to IAM & Admin → IAM → Grant Access. For each Gmail address you need to add two roles:

- **BigQuery Data Editor** - lets them create and write tables in the dataset
- **BigQuery Job User** - lets them actually run queries and jobs

Without both roles it won't work. Data Editor alone is not enough - they need Job User to execute anything.

**5. Tomorrow morning**

Ask learners to drop their Gmail in the chat, add them live during the Notebook 1 session. Takes about 2 minutes per person once you're in the IAM screen.
