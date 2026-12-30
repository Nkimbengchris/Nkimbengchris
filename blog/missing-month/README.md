# The 1,200 I couldn’t put on a calendar

**Christian Nkimbeng** · Metric definitions · [SQL Server data warehouse](https://github.com/Nkimbengchris/sql-server-data-warehouse)

My warehouse has 11 sales lines. Add them up and I get **16,601**. Add up the sales I can place on a monthly chart and I get **15,401**.

If you sent me both numbers in a group chat, my first question would be “Which one did we put in the deck?”

My second would be “Can you show me the exact order that explains the gap?”

## Follow the order

It’s [SO43702 in the sample export](https://github.com/Nkimbengchris/sql-server-data-warehouse/blob/master/Datasets/source_crm/sales_details.csv). The sale is worth 1,200. The order date is written as zero. The shipment has a perfectly usable date, January 11, 2011.

So why didn’t I just use January 11? Think about a pair of sneakers you buy on December 29 that ships in January. Which month gets credit for the sale? If I quietly switch dates, I’ve made that decision for everyone who reads the chart.

![The 16,601 total separates into 15,401 assigned to months and 1,200 without an order date. Together they reconcile.](./sales.svg)

This is where a **semantic layer** starts to make sense to me. It gives teams a shared definition for a metric, including which rows count and which date goes on the chart. Otherwise every dashboard author has to answer that December question again.

## The definition I’d put next to the chart

| Name | What I’d count | Sample result |
|---|---|---:|
| Recorded sales | Every sales line, even if the order date is missing | 16,601 |
| Sales by order month | Lines with a valid order date, grouped by that month | 15,401 across all months |
| Unassigned sales | Lines with no usable order date | 1,200 |

I’d keep the unassigned amount visible beside the chart. If it grows, someone can investigate while the source is still fresh.

## Run the check

Here’s a small DuckDB version with the amounts from the [warehouse tests](https://github.com/Nkimbengchris/sql-server-data-warehouse/blob/master/Tests/sample_totals.sql). I’ve collapsed the dated lines into one subtotal to isolate the rule.

```sql
WITH groups_of_sales(has_order_date, amount) AS (
  VALUES (true, 15401), (false, 1200)
)
SELECT sum(amount) AS recorded,
       sum(amount) FILTER (WHERE has_order_date) AS dated,
       sum(amount) FILTER (WHERE NOT has_order_date) AS unassigned
FROM groups_of_sales;
```

That proves the arithmetic. To find the source of the gap, run this against [the actual SQL Server view](https://github.com/Nkimbengchris/sql-server-data-warehouse/blob/master/Scripts/gold/ddl_gold.sql) after loading the sample data.

```sql
SELECT order_number, sales_amount
FROM gold.fact_sales
WHERE order_date IS NULL;
```

The row you’re looking for is `SO43702 | 1200`. Now there’s a specific record to send back for correction.

<details>
<summary>Tomorrow the order date gets fixed. What should move?</summary>

The correct month gains 1,200. Unassigned sales fall by 1,200. Recorded sales stay at 16,601. If the overall total grows, I’d check whether the fix inserted a second sale instead of updating the first one.

</details>

## What got me thinking

I read Vu Trinh’s [breakdown of Airbnb’s semantic layer](https://vutr.substack.com/p/how-did-airbnb-build-their-semantic) alongside [Airbnb’s own account of metric consistency](https://medium.com/airbnb-engineering/how-airbnb-achieved-metric-consistency-at-scale-f23cc53dea70). The part I’d borrow for a small warehouse is simple. Give the metric a name precise enough that the next person knows where to put that 1,200.

[All posts](../README.md)
