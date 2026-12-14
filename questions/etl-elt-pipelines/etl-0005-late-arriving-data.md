---
id: etl-0005
title: Late-arriving data and how to handle it
topic: etl-elt-pipelines/late-arriving-data
level: [3-5y, 5-8y]
difficulty: hard
roles: [data-engineer, streaming-engineer, analytics-engineer, lakehouse-platform-engineer]
rounds: [scenario, data-modeling]
platforms: [generic-sql, spark, delta-lake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Late-arriving data and how to handle it

## Question

Some events reach your pipeline days after they happened, for example from mobile apps that were offline. How do you make sure your daily reports stay correct? And what do you do when a fact arrives before its dimension row?

## 30-second answer

I separate event time, when it happened, from ingestion time, when it reached us. Raw data is stored by ingestion time, and reports are built by event time. Each run finds which event dates were touched by newly ingested rows and rebuilds only those dates, idempotently. I also agree a cut-off with the business, say seven days, after which late rows go to a correction process. For a fact whose dimension has not arrived yet, I do not drop it: I insert a placeholder "inferred" dimension row and fill in its attributes when the real row comes.

## Full answer

There are two different problems.

**1. Late facts.** A ride happens on 11 December, but the phone was offline and the event arrives on 14 December. If the daily job only processes "yesterday's events", this ride is never counted.

Ways to handle it:

- **Rebuild affected dates.** Each run looks at rows ingested since the last run, collects their distinct event dates, and recomputes those dates only. This is exact and cheap.
- **Fixed lookback.** Each run recomputes the last N days by event date. Simple, but costs more and still misses anything older than N.
- **Streaming watermark.** In Spark Structured Streaming, `withWatermark("event_ts", "2 hours")` tells the engine how late data may be. The watermark trails the latest event time seen by two hours. Rows newer than the watermark are still added to their window; rows older than it may be dropped, and state for windows behind it is cleared.
- **Cut-off policy.** Beyond an agreed age, late rows go to an adjustments table or the next period. Finance teams often need closed months to stay closed.

Rebuild affected dates, tested with Python's built-in `sqlite3`:

```sql
CREATE TABLE rides (ride_id TEXT PRIMARY KEY, event_date TEXT, fare_inr INTEGER, ingested_at TEXT);
CREATE TABLE daily_fares (event_date TEXT PRIMARY KEY, rides INTEGER, fare_inr INTEGER);

-- already loaded by earlier runs
INSERT INTO rides VALUES
 ('R1', '2026-12-11', 180, '2026-12-11 23:00:00'),
 ('R2', '2026-12-12', 220, '2026-12-12 22:00:00'),
 ('R3', '2026-12-13', 150, '2026-12-13 21:00:00');
INSERT INTO daily_fares VALUES ('2026-12-11', 1, 180), ('2026-12-12', 1, 220), ('2026-12-13', 1, 150);

-- arrived since the last run, which finished at 2026-12-13 23:30
INSERT INTO rides VALUES
 ('R4', '2026-12-14', 300, '2026-12-14 20:00:00'),
 ('R5', '2026-12-11', 120, '2026-12-14 20:05:00');   -- offline for three days

-- run both statements in one transaction
DELETE FROM daily_fares
WHERE event_date IN (SELECT event_date FROM rides WHERE ingested_at > '2026-12-13 23:30:00');

INSERT INTO daily_fares (event_date, rides, fare_inr)
SELECT event_date, COUNT(*), SUM(fare_inr)
FROM rides
WHERE event_date IN (SELECT event_date FROM rides WHERE ingested_at > '2026-12-13 23:30:00')
GROUP BY event_date;
```

The affected dates are `2026-12-11` and `2026-12-14`. Output of `SELECT * FROM daily_fares ORDER BY event_date`:

| event_date | rides | fare_inr |
|---|---|---|
| 2026-12-11 | 2 | 300 |
| 2026-12-12 | 1 | 220 |
| 2026-12-13 | 1 | 150 |
| 2026-12-14 | 1 | 300 |

Only 11 December and 14 December were rebuilt; 12 and 13 December were not touched. In a real job the `'2026-12-13 23:30:00'` value comes from a control table, like a watermark.

**2. Late dimensions (early facts).** An order arrives for `customer_id` 9001, but the customer row has not been loaded yet. Options:

- **Inferred member.** Insert a dimension row for 9001 with a new surrogate key, attributes set to "Unknown" and a flag `is_inferred = true`. The fact gets a real key. When the customer row arrives, update that same row in place and clear the flag. This keeps facts joined to the right key.
- **Unknown member.** Point the fact at a fixed key such as `-1` and re-key it later. Simpler, but you must remember to fix the facts.
- **Hold the fact** in a pending table and retry the lookup on later runs. Fine when small delays are acceptable.

Never let an inner join quietly drop facts that have no matching dimension.

## Follow-ups they ask

- **How do you choose the lookback or cut-off?** Measure it. Look at the gap between event time and ingestion time over a few weeks, and pick a value that covers almost all rows, such as the 99.9th percentile, then agree it with the business.
- **What does a late row do to an SCD Type 2 dimension?** It can belong between two existing versions. You then need to split a version, which is why sequence-aware tools such as AUTO CDC on Databricks are useful.
- **How do downstream users know numbers changed?** Publish that the last N days are provisional, and keep a table of which dates were rebuilt in each run.
- **Should raw data be partitioned by event date or ingestion date?** Raw by ingestion date, so each run reads only new data. Curated tables by event date, so reports and rebuilds are cheap.

## Common mistakes

- Processing only `event_date = yesterday` from raw data, so late rows are never picked up.
- Dropping facts with no dimension match through an inner join.
- Recomputing affected dates by appending, which double counts the rows that were already there.

## Related questions

- [Full load vs incremental load, and the watermark approach](etl-0002-full-vs-incremental-load-watermark.md)
- [Idempotent pipelines and safe reruns](etl-0004-idempotent-pipelines-safe-reruns.md)
- [Explain SCD Type 1, 2 and 3, and load a Type 2 dimension with MERGE](../data-modeling/dm-0001-scd-types-and-scd2-merge.md)

---

**Darunz** · Darun N · Chennai
