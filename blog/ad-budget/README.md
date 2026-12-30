# My ad budget doubled. The dashboard still said $6.

**Christian Nkimbeng** · Data quality · [Campaign performance on Snowflake](https://github.com/Nkimbengchris/performance-marketing-lakehouse-snowflake)

Say I’m promoting a pop-up in Philly. I put $60 behind one ad and get ten signups. The next morning, the dashboard tells me I spent $6 per signup.

Cool. I open the spend tab. **$120.**

Now I have two questions. Did the platform actually charge me twice? Or did my pipeline read the same ad twice? Those calls go to very different people.

## The number I’d usually check first is the one that fooled me

I made a tiny copy of the problem in SQL. I took a day with one ad and loaded the same row twice. Here’s what the dashboard saw.

![One delivery gives $60 and 10 signups. Repeating it gives $120 and 20 signups. Both ratios are $6.](./replay.svg)

When the same multiplier hits both sides of a fraction, it cancels out. My cost per signup could stay perfectly flat all week while the spend I’m reporting gets further from the invoice.

That’s why I like to ask one question before adding a quality check. **What could go wrong and still leave this number looking right?**

## Give the row an identity

In [my Snowflake project](https://github.com/Nkimbengchris/performance-marketing-lakehouse-snowflake/blob/master/sql/05_quality_checks.sql), I expect one record per platform, day, campaign and ad. Together those four fields form the key. Seeing the same ad tomorrow is fine. Seeing it twice in the same campaign on the same platform today needs a closer look.

Try this in DuckDB. I kept the delivery number outside the key on purpose.

```sql
WITH ads(platform, day_key, campaign, ad, batch, spend, signups) AS (
  VALUES
    ('social', '2026-12-01', 'pop-up', 'A', 1, 60, 10),
    ('social', '2026-12-01', 'pop-up', 'A', 2, 60, 10)
)
SELECT platform, day_key, campaign, ad,
       count(*) AS copies,
       sum(spend) AS reported_spend,
       sum(signups) AS reported_signups,
       sum(spend) / nullif(sum(signups), 0) AS cost_per_signup
FROM ads
GROUP BY platform, day_key, campaign, ad
HAVING count(*) > 1;
```

The result is one suspicious key, two copies, $120, 20 signups and a very convincing $6. Change the second date to December 2 and run it again. The check now returns zero rows. Include `batch` in the grouping and even the original duplicate slips through.

## What I’d do before touching the data

I’d hold the new report and compare both deliveries with the platform export. Two identical deliveries might be a retry. A second file showing $63 might be a correction. Keeping whichever row arrived first would quietly throw away the extra $3.

There’s also a limit to my rule. If the platform starts sending one row per device, mobile and desktop can both be legitimate. I’d confirm that change with the source and revise the key before releasing the report.

That’s the part I care about. A failed check tells me where to look. It doesn’t tell me whose money moved.

<details>
<summary>Would the $6 always survive a duplicate?</summary>

No. Add another ad that spent $40 for two signups. The original campaign costs $100 / 12, about $8.33 per signup. Repeat only the first ad and it becomes $160 / 22, about $7.27. Now the campaign looks more efficient without a single new customer.

</details>

## What got me thinking

Vu Trinh’s [Data Pipeline 101 on data quality checks](https://vutr.substack.com/p/data-pipeline-101-data-quality-checks) got me thinking about where an expectation comes from. I went back to my own ad-level rule and built the pop-up example to see what a ratio could hide.

[Snowflake’s multi-column duplicate check](https://docs.snowflake.com/en/sql-reference/functions/dmf_duplicate_count) · [My reconciliation tests](https://github.com/Nkimbengchris/performance-marketing-lakehouse-snowflake/blob/master/tests/test_reconciliation.py) · [All posts](../README.md)
