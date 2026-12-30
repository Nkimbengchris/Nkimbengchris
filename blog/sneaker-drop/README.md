# We sold three pairs of sneakers. Inventory went up by nine.

**Christian Nkimbeng** · Published December 30, 2026 · 3 min read

Imagine a sneaker shop drops 20 pairs at noon. Three people check out. I refresh my inventory report and see **29 pairs left**.

For about five seconds, I’d love to own this business.

![A red sneaker, stacked shoeboxes and photographs of the same stock at different moments](./cover.webp)

Then I’d ask whoever built the report to show me exactly what it read.

## Can you spot the extra nine?

At noon the shop has eight blue pairs and twelve red ones. I keep the counts in two Parquet files, one per color. All three customers buy red.

For this example, the inventory job writes a replacement file for red and leaves the old one in storage. Blue hasn’t changed. Here’s everything in the folder at 12:05.

```text
blue.parquet       8
red-v1.parquet    12
red-v2.parquet     9
```

Read every file in that folder and the math works perfectly. Eight plus twelve plus nine is 29.

Here’s the part I’d miss if I went looking for nine duplicate orders. The report went up by nine, but **it’s wrong by twelve**. We have 17 pairs. The twelve came from the old red count, which was true five minutes ago.

## Who gets to decide which files count?

Think of taking two photos of the stockroom. You can keep both photos. You probably wouldn’t count every shoe in both pictures to decide what’s on the shelf right now.

An Apache Iceberg table keeps track of versions called **snapshots**. Each snapshot leads a reader to the files that belong to one version of the table. In this example, both snapshots point to the very same blue file.

![Snapshot 101 uses blue 8 and red 12 for 20 pairs. Snapshot 102 reuses blue 8 and replaces red 12 with red 9 for 17.](./diagram.svg)

Under the hood, a snapshot references a manifest list. That list points to manifests, which record file entries. The writer prepares the new files and metadata, then commits by atomically switching the table’s metadata pointer. A reader that already picked the noon snapshot can finish reading it while the next reader sees the sale.

That’s why I wouldn’t fix the report by deleting the old red file. Someone might still need it to reproduce the noon report. I’d fix the reader that went straight to the folder.

## Ask the same question twice

With Spark configured for Iceberg, I can ask for both counts in one query. I’m using 101 and 102 as example snapshot IDs. For a real table, look them up in `shop.prod.inventory.snapshots` first.

```sql
SELECT 'noon' AS version, SUM(pairs) AS remaining
FROM shop.prod.inventory VERSION AS OF 101
UNION ALL
SELECT 'after sale', SUM(pairs)
FROM shop.prod.inventory VERSION AS OF 102;
```

I’d expect 20 and 17. That comparison works as long as both snapshots are retained and their files are available. If finance needs to reproduce a report months later, I’d check the retention policy before promising that.

One last wrinkle. Would I let you buy the last red pair based on that 17? No. Another shopper could have checked out since the last update. I’d use the table to explain what inventory looked like at 12:05 and let the checkout system reserve your size.

## Further reading

Vu Trinh’s [The Data Lake, Warehouse and Lakehouse](https://vutr.substack.com/p/the-data-lake-warehouse-and-lakehouse), published December 14, 2024, inspired this example. The Iceberg docs explain [how commits work](https://iceberg.apache.org/docs/latest/reliability/) and [how to query older snapshots in Spark](https://iceberg.apache.org/docs/latest/spark-queries/).
