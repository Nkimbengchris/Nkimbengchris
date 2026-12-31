# How did he know my coat was missing without searching the racks?

**Christian Nkimbeng** · Published December 31, 2026 · 3 min read

Picture a New Year’s Eve party in Philly. It’s freezing outside. I hand over ticket **7** and the guy at coat check glances at four little signs.

“Yours isn’t here.”

He hasn’t even turned around. I’m still holding my hand out for the jacket.

![An empty hanger between two winter coats, with a coral claim ticket numbered 7 dangling from it.](./cover.svg)

## What could those signs possibly say?

There are twelve coats left, three per rack. Each coat has a unique numbered tag. Whenever the staff move a coat, they update the sign on each affected rack with the lowest and highest tag numbers still there.

Suppose the first sign says **1 to 9**. Would you check that rack?

I would. And I’d find 1, 5 and 9. The sign told me 7 was possible. That’s all.

The other three signs say 2 to 10, 3 to 11 and 4 to 13. I’m going to be here a while.

## Same coats, different signs

Now let’s rewind. Before I get to the counter, someone puts the same twelve coats in numerical order, still three per rack.

![Before sorting, all four ranges cross 7. After sorting, the racks span 1 to 3, 4 to 6, 8 to 10 and 11 to 13. None can contain 7.](./diagram.svg)

Each blue line runs from the lowest tag to the highest on one rack. Look where the dotted line lands on the right. The second rack stops at 6. The third starts at 8. **The gap between two signs gives him a definite answer.** Of course, I’m trusting the signs. If someone moved my coat and forgot to update them, we’re checking every rack.

The part I wanted to try in code was whether I could make the gap disappear again *without moving a single coat out of order*.

## Try it with a Parquet file

Parquet divides rows into groups. For an integer column like my tag number, a writer can store the minimum and maximum for each group in the file’s metadata. A reader can use those bounds to skip groups that couldn’t possibly match a filter. That’s **row group pruning**.

I wrote a tiny file with PyArrow and asked two questions. How many groups survive that first check? How many rows actually match?

Run this with Python and `python -m pip install pyarrow`. I tested it with PyArrow 25.0.1. Each pair below is `(candidate groups, matching rows)`.

```python
from tempfile import TemporaryDirectory
from pathlib import Path

import pyarrow as pa
import pyarrow.dataset as ds
import pyarrow.parquet as pq

tickets = [1, 5, 9, 2, 6, 10, 3, 8, 11, 4, 12, 13]

def check(tags, size, wanted=7):
    with TemporaryDirectory() as folder:
        path = Path(folder) / "coats.parquet"
        pq.write_table(pa.table({"tag": tags}), path,
                       row_group_size=size, write_statistics=True)
        data = ds.dataset(str(path), format="parquet")
        file = next(data.get_fragments())
        rule = ds.field("tag") == wanted
        candidates = file.split_by_row_group(filter=rule)
        matches = data.to_table(filter=rule).num_rows
        return len(candidates), matches

ordered = sorted(tickets)
assert check(tickets, 3) == (4, 0)
assert check(ordered, 3) == (0, 0)
assert check(ordered, 4) == (1, 0)
assert check(tickets, 3, wanted=8) == (4, 1)
assert check(ordered, 3, wanted=8) == (1, 1)
```

## The fourth hanger changes the answer

The first two tests went from four candidates to zero. Then I kept the tags sorted and put **four coats on each rack**. The middle rack now holds **5, 6, 8, 9**. Its sign reads 5 to 9. I have to check it again.

Ticket 8 is my sanity check. With three coats per rack, sorting cuts the candidates from four to one. Both layouts find exactly one coat.

These counts measure groups. I didn’t time the reads. Even with zero candidates, the reader still needs the signs. Smaller groups mean more metadata to read, and keeping rows sorted costs work when writing the file.

If someone showed me a slow query that returned zero rows, I’d ask to see the ranges for the column they filtered on. If every range overlaps the value they want, I’d try sorting a copy by that column and compare the same queries, including the ones that filter on something else.

That’s why I’d keep both tickets in the test. **Ticket 7 tells me how cheaply I can say no. Ticket 8 tells me whether I can still hand you the right coat.**

## Further reading

The public preview of Vu Trinh’s [Partitioning and Clustering](https://vutr.substack.com/p/partitioning-and-clustering), published July 1, 2025, got me curious about how much a reader can skip inside one file. I used Apache Arrow’s documentation on [Parquet column statistics](https://arrow.apache.org/docs/python/generated/pyarrow.parquet.Statistics.html) and [filtering row groups](https://arrow.apache.org/docs/python/generated/pyarrow.dataset.ParquetFileFragment.html) for the experiment.

[All posts](../README.md)
