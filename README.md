<img src="./banner.png" alt="Christian Nkimbeng, Data Architect and Senior Data Engineer in Philadelphia" width="100%" />

I build data pipelines for teams that need to explain where a number came from. At Emeka, I worked on QuickBooks ingestion and ledger reconciliation across multiple company files. Two accounts could share a name and still belong to different books. That experience changed how I design joins, check totals, and recover from failed loads.

**Philadelphia, PA** · MS in Data Science, Rowan University · [Connect on LinkedIn](https://www.linkedin.com/in/nkimbengchristian)

## Selected engineering projects

### [Logistics Wrapped](https://github.com/Nkimbengchris/logistics_wrapped)

**What happens if a shipment arrives twice?** I built a Python pipeline that checks a new DuckDB snapshot before the API serves it. In a synthetic run, 133 of 500 orders qualified as deliveries. The replay test injects a second shipment and verifies that the previous report stays unchanged.

[Replay test](https://github.com/Nkimbengchris/logistics_wrapped/blob/master/tests/test_snapshot.py) · [dbt reconciliation](https://github.com/Nkimbengchris/logistics_wrapped/blob/master/logistics_dbt/tests/reconcile_deliveries.sql) · [FastAPI service](https://github.com/Nkimbengchris/logistics_wrapped/blob/master/api/main.py)

### [Campaign performance on Snowflake](https://github.com/Nkimbengchris/performance-marketing-lakehouse-snowflake)

**Can a duplicate ad leave cost per conversion looking right?** Yes, if spend and conversions both double. I check individual ad records before rolling up 3,150 synthetic rows from five buying platforms into 630 campaign summaries.

[Quality checks](https://github.com/Nkimbengchris/performance-marketing-lakehouse-snowflake/blob/master/sql/05_quality_checks.sql) · [Publication SQL](https://github.com/Nkimbengchris/performance-marketing-lakehouse-snowflake/blob/master/sql/04_gold.sql) · [Failure tests](https://github.com/Nkimbengchris/performance-marketing-lakehouse-snowflake/blob/master/tests/test_reconciliation.py)

### [Sales reconciliation in SQL Server](https://github.com/Nkimbengchris/sql-server-data-warehouse)

**Why does the monthly report come up 1,200 short?** One order has an invalid date. I kept the sale in the warehouse, reported the undated amount separately and added checks that reconcile both totals after the CRM and ERP joins.

[Source records](https://github.com/Nkimbengchris/sql-server-data-warehouse/blob/master/Datasets/source_crm/sales_details.csv) · [Star schema](https://github.com/Nkimbengchris/sql-server-data-warehouse/blob/master/Scripts/gold/ddl_gold.sql) · [Expected totals](https://github.com/Nkimbengchris/sql-server-data-warehouse/blob/master/Tests/sample_totals.sql)

### [E-commerce catalog analysis on Databricks](https://github.com/Nkimbengchris/databricks-ecommerce-lakehouse)

**Is the model worth deploying?** On 20,401 held-out observations, linear regression improved stock prediction error by just 0.006 units over the training mean. I’d keep the baseline and collect dated inventory movements before building a demand forecast.

[PySpark evaluation](https://github.com/Nkimbengchris/databricks-ecommerce-lakehouse/blob/master/catalog.py) · [Databricks notebook](https://github.com/Nkimbengchris/databricks-ecommerce-lakehouse/blob/master/Ecomm_big_data.ipynb)

## [Data Plumbing](https://github.com/Nkimbengchris/Nkimbengchris/tree/main/blog)

I write about the engineering decisions behind my projects. Start with [the $6 ad that hid a double count](https://github.com/Nkimbengchris/Nkimbengchris/tree/main/blog/ad-budget), [the package that went backwards](https://github.com/Nkimbengchris/Nkimbengchris/tree/main/blog/hoodie-tracking) or [the 1,200 missing from my monthly report](https://github.com/Nkimbengchris/Nkimbengchris/tree/main/blog/missing-month).

## Beyond the warehouse

[SafeGuard](https://github.com/Nkimbengchris/safeguard) is a Chrome extension prototype for on-device image classification. Its [queue tests](https://github.com/Nkimbengchris/safeguard/blob/main/safeguard-extension/tests/queue.test.js) cover overlapping requests, failed image loads and recovery.
