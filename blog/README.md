# Data Plumbing

**Christian Nkimbeng** · Philadelphia · [GitHub profile](https://github.com/Nkimbengchris)

I write about data engineering through everyday puzzles. Start with a concert ticket, a sneaker drop or a suspicious ad bill and follow the numbers with me.

## Articles

### [How did two coffees earn me three stamps, then just one?](./coffee-stamps/README.md)

Two cafés hand me receipt 42. I replay one purchase in SQLite to see how a loyalty app can tell a retry from a second latte.

**Idempotency** · 1 Jan 2027 · 3 min read

### [How did he know my coat was missing without searching the racks?](./coat-check/README.md)

Ticket 7 is missing. I put twelve coats in order, then changed the rack size to see what a Parquet reader could skip.

**Parquet row group pruning** · 31 Dec 2026 · 3 min read

### [The scanner got faster. Why is the line still growing?](./concert-line/README.md)

Six minutes until you’re inside, fifteen until the line clears. Which number belongs on a Kafka dashboard?

**Consumer lag** · 30 Dec 2026 · 3 min read

### [We sold three pairs of sneakers. Inventory went up by nine.](./sneaker-drop/README.md)

Three files, two snapshots and one very optimistic inventory report. Here’s how Iceberg decides which files count.

**Iceberg snapshots** · 30 Dec 2026 · 3 min read

### [My ad budget doubled. The dashboard still said $6.](./ad-budget/README.md)

A duplicated ad makes the spend look awful and the cost per signup look perfectly fine. I put my Snowflake quality check to the test.

**Data quality** · Campaign performance · DuckDB SQL

### [My hoodie arrived. Why is it back on the truck?](./hoodie-tracking/README.md)

Two updates arrive out of order. I try a change feed for Logistics Wrapped and show which message should win.

**Change data capture** · Logistics Wrapped · DuckDB SQL

### [The 1,200 I couldn’t put on a calendar](./missing-month/README.md)

One sale has a shipping date and no usable order date. I follow it from the source file to a disagreement between two reports.

**Metric definitions** · Sales warehouse · SQL Server and DuckDB
