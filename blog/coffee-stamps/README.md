# How did two coffees earn me three stamps, then just one?

**Christian Nkimbeng** · Published January 1, 2027 · 3 min read

Say I’m two stamps away from a free coffee. I buy a latte in West Philly, then another across town at a second branch of the same café.

The app says I’ve earned my free drink **and** a head start on the next one. I refresh. Now I’m one stamp short.

Luckily, I’ve had enough caffeine to investigate.

![Two takeaway cups from West and East sit beside two receipts, both numbered 42, and a loyalty card.](./cover.svg)

## I’d start with the paper receipts

Both say **42**.

Each shop numbers its own sales. Both counters can ring up sale 42. For now, assume each shop keeps counting across days and never reuses a number.

The café gives one stamp per paid receipt. Where did the third stamp come from?

The West register sent my purchase. The rewards service saved it, but the confirmation got lost. From the register’s side, that looks exactly like a request that never arrived. So it tried again.

That gives me three messages for two coffees. To recreate the refresh, I tried the first fix that came to mind. Count each receipt number once.

![West 42 arrives twice and East 42 arrives once. Counting messages gives three, counting distinct numbers gives one, and counting shop and number together gives two.](./diagram.svg)

I’d just erased my afternoon coffee.

## What stays the same when the register tries again?

The pair **(shop, receipt)** stays the same on a retry and changes on a new purchase. That’s the key I want.

In this example, I’m counting only the stamps earned today. I made each row in a SQLite table worth one stamp. The database enforces a single row per pair. That way I don’t have to remember to update a separate balance after recording the receipt.

There’s one detail I nearly skipped. What if West 42 comes back with somebody else’s loyalty card? If I put the card in the key, both people get credit. If I silently ignore the second request, nobody hears about the mix-up. I want that case to fail loudly.

## Replay the whole afternoon

This runs in Python 3 with the built-in SQLite module and SQLite 3.24 or newer. I simulated a lost confirmation by sending the first purchase twice.

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("""
    CREATE TABLE stamps (
        shop TEXT NOT NULL,
        receipt TEXT NOT NULL,
        card TEXT NOT NULL,
        PRIMARY KEY (shop, receipt)
    )
""")

def stamp(shop, receipt, card):
    with db:
        db.execute("""
            INSERT INTO stamps VALUES (?, ?, ?)
            ON CONFLICT(shop, receipt) DO NOTHING
        """, (shop, receipt, card))
        owner = db.execute("""
            SELECT card FROM stamps
            WHERE shop = ? AND receipt = ?
        """, (shop, receipt)).fetchone()[0]
        if owner != card:
            raise ValueError("Same receipt, different card")

def total():
    return db.execute(
        "SELECT count(*) FROM stamps WHERE card = ?", ("C9",)
    ).fetchone()[0]

morning = ("West", "42", "C9")
afternoon = ("East", "42", "C9")
events = [morning, morning, afternoon]

assert len(events) == 3
assert len({e[1] for e in events}) == 1

for event in events:
    stamp(*event)
    print(total())

assert total() == 2
for event in reversed(events):
    stamp(*event)
assert total() == 2

try:
    stamp("West", "42", "C8")
except ValueError:
    pass
else:
    raise AssertionError("Missed a conflicting card")
assert db.execute("SELECT count(*) FROM stamps").fetchone()[0] == 2
db.close()
```

The running count prints **1, 1, 2**. Sending the entire list again in reverse still leaves two stamps. Switching the card on West 42 raises the error.

That’s **idempotency** in this example. The register can ask for the same stamp repeatedly and the customer’s balance stays put. The rewards service should confirm success only after the database commits. If it also sends a “free coffee” text, that’s a separate action. My table alone can’t stop two texts.

## One question for the cashier

Before using this rule in a real café, I’d ask, “Does that number on the receipt reset every morning?”

If it does, tomorrow’s 42 could quietly lose a stamp. I’d ask for a stable sale ID from the register. Adding the day my pipeline *received* the message would be risky. A retry just after midnight would look like a brand-new coffee.

And I’d keep the receipt keys even after I redeem the free drink, at least until old purchases can no longer be replayed. Delete the evidence too early and a replay can earn me an extra stamp.

## Further reading

The public preview of Vu Trinh’s [At Most Once, At Least Once, and Exactly Once](https://vutr.substack.com/p/at-most-once-at-least-once-and-exactly), published December 8, 2026, got me thinking about what a missing confirmation actually tells the sender.

I checked the design against [AWS on safe retries and request IDs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/), [SQLite’s UPSERT rules](https://www.sqlite.org/lang_upsert.html) and [Python’s transaction handling](https://docs.python.org/3/library/sqlite3.html).

[All posts](../README.md)
