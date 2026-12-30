# My hoodie arrived. Why is it back on the truck?

**Christian Nkimbeng** · Change data capture · [Logistics Wrapped](https://github.com/Nkimbengchris/logistics_wrapped)

I’m standing in my apartment wearing the hoodie. My phone buzzes. “Your order is out for delivery.”

I’d laugh at the notification. If I were running dispatch, I’d want to know whether someone was about to send a driver back to my building.

That little gap between when something happened and when my system heard about it is where this experiment starts.

## Two clocks, one package

**Change data capture**, or CDC, gives a downstream system a feed of changes to source records. Suppose a carrier publishes a full status after each change and assigns each package update an increasing version number.

At 2:05 my app gets version 42, delivered. At 2:08 a delayed message finally brings version 41, out for delivery. Both messages are real. The second one is old news.

![Version 42 arrives before version 41. Sorting by arrival shows the hoodie in transit. Sorting by source version keeps it delivered.](./updates.svg)

I want both updates in my history. I want exactly one on the tracking screen. Those are different jobs.

## Make the two clocks disagree

Paste this into DuckDB. Each line is a complete update to the same package. I’ve put the newer source version first on purpose.

```sql
WITH updates(parcel, version, received_at, status) AS (
  VALUES
    ('PHL-7', 42, TIME '14:05:00', 'delivered'),
    ('PHL-7', 41, TIME '14:08:00', 'out for delivery')
)
SELECT parcel,
       arg_max(status, received_at) AS last_message,
       arg_max(status, version) AS latest_state
FROM updates
GROUP BY parcel;
```

| Parcel | Last message | Latest state |
|---|---|---|
| PHL-7 | out for delivery | delivered |

Here’s the catch. A version only helps if the source guarantees what it means. I wouldn’t sort on a random event ID or assume a timestamp from a driver’s phone is reliable. If two messages carry the same version and different statuses, I’d flag the conflict and ask the carrier for the authoritative record.

## How I’d extend my logistics project

[My current replay test](https://github.com/Nkimbengchris/logistics_wrapped/blob/master/tests/test_snapshot.py) checks a snapshot. It introduces an extra shipment for an order, expects the publish step to fail and verifies the previously published database is intact. That works for a feed where I expect one shipment per order.

A history of status updates changes the rules. Multiple records for a package are the whole point. I’d keep the raw updates, check each package and version for conflicting values, then update the tracking table only if the incoming version is higher than the stored one. That final comparison has to happen in the write itself so two workers can’t race.

I’d keep the snapshot test and add a second one. Deliver 42, then 41, then 42 again. The screen should say delivered after every step.

<details>
<summary>What if version 43 says the driver marked it delivered by mistake?</summary>

Show the correction. Freezing every delivered package forever would hide legitimate reversals. The rule follows the source version, even when a correction moves a package back onto the truck.

</details>

## What got me thinking

I started with Vu Trinh’s [article on change data capture](https://vutr.substack.com/p/free-change-data-capture-cdc-for). The hoodie example is my way of testing what would break if I moved Logistics Wrapped from periodic snapshots to a change feed.

[Databricks on sequencing changes](https://docs.databricks.com/gcp/en/data-engineering/what-is-cdc) · [The existing delivery checks](https://github.com/Nkimbengchris/logistics_wrapped/blob/master/logistics_dbt/tests/reconcile_deliveries.sql) · [All posts](../README.md)
