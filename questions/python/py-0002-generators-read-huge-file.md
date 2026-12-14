---
id: py-0002
title: Read a huge file line by line with generators and yield
topic: python/generators
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, big-data-engineer, etl-bi-developer]
rounds: [coding, screening, scenario]
platforms: [python]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Read a huge file line by line with generators and yield

## Question

You have a 20 GB log file on a machine with 4 GB of RAM. Write Python that reads it, keeps only the `ERROR` lines, and totals the `amount` field, without loading the file into memory. Explain how generators and `yield` help.

## 30-second answer

A file object in Python is already an iterator, so `for line in f` reads one line at a time. I wrap the reading, filtering and parsing in generator functions that use `yield`. A generator produces one value, pauses, and resumes when the next value is asked for, so only the current line is in memory. I chain the generators into a lazy pipeline and do the total in one loop at the end. Memory stays flat whatever the file size.

## Full answer

`readlines()` or `f.read()` builds the whole file in memory. A generator does not. When a function contains `yield`, calling it returns a generator object and runs nothing yet. Each time the loop asks for the next item, the function runs until the next `yield`, hands back that value, and pauses with its local state kept.

Sample line in `app.log` (500,000 lines, about 33 MB, made with a script):

```text
2026-12-01T10:00:00 INFO order_id=100000 city=Chennai amount=1335
```

```python
import tracemalloc

def read_lines(path):
    """Yield one line at a time. Only the current line is in memory."""
    with open(path, encoding="utf-8") as f:
        for line in f:
            yield line.rstrip("\n")

def only_errors(lines):
    for line in lines:
        if " ERROR " in line:
            yield line

def parse(lines):
    for line in lines:
        parts = dict(p.split("=") for p in line.split()[2:])
        yield {"order_id": int(parts["order_id"]), "amount": int(parts["amount"])}

# Lazy pipeline: nothing is read until we loop
tracemalloc.start()
records = parse(only_errors(read_lines("app.log")))
print(type(records))
count = 0
total = 0
for r in records:
    count += 1
    total += r["amount"]
_, peak = tracemalloc.get_traced_memory()
tracemalloc.stop()
print(f"generator: {count} error rows, total amount {total}, peak memory {peak / 1024:.0f} KB")

# Eager version: loads the whole file into a list
tracemalloc.start()
with open("app.log", encoding="utf-8") as f:
    all_lines = f.readlines()
errors = [l for l in all_lines if " ERROR " in l]
_, peak = tracemalloc.get_traced_memory()
tracemalloc.stop()
print(f"readlines: {len(errors)} error rows, peak memory {peak / 1024 / 1024:.1f} MB")
```

Output:

```text
<class 'generator'>
generator: 24816 error rows, total amount 63040661, peak memory 28 KB
readlines: 24816 error rows, peak memory 55.1 MB
```

Same answer, but the generator version peaks at about 28 KB while `readlines()` peaks at 55 MB for a 33 MB file. For a 20 GB file the eager version would crash; the generator version would still use a few KB.

Loading to a database or API usually works better in batches than row by row. A generator can group lines into batches too:

```python
def batches(lines, size):
    batch = []
    for line in lines:
        batch.append(line)
        if len(batch) == size:
            yield batch
            batch = []
    if batch:
        yield batch          # do not forget the last partial batch

sizes = [len(b) for b in batches(read_lines("app.log"), 200_000)]
print(sizes)
```

Output:

```text
[200000, 200000, 100000]
```

A generator can be used only once:

```python
gen = (x * x for x in range(3))   # generator expression
print(list(gen))
print(list(gen))
```

Output:

```text
[0, 1, 4]
[]
```

## Follow-ups they ask

- **What is the difference between `return` and `yield`?** `return` ends the function and sends back one value. `yield` sends back a value and pauses, so the function can produce many values over time.
- **List comprehension vs generator expression?** `[x for x in rows]` builds the full list now. `(x for x in rows)` builds nothing until you loop. Use the second when you only loop once.
- **What if the file has no newlines, like one huge JSON line?** Line iteration does not help. Read fixed-size blocks with `f.read(1024 * 1024)` in a loop, or use a streaming parser such as `ijson`.
- **What is `yield from`?** It hands over to another iterable, so `yield from read_lines(p)` yields each of its lines. Useful to read many files as one stream.
- **What does `itertools.islice` do here?** It takes the first N items from a generator without reading the rest, handy for a quick sample of a large file.

## Common mistakes

- Calling `f.readlines()` or `list(generator)` and losing the memory benefit.
- Looping over the same generator twice and getting nothing the second time.
- Opening the file outside the generator and closing it before the loop runs.
- Forgetting the last partial batch when batching.

## Related questions

- [Read a large CSV in chunks with pandas, and when to move to PySpark](py-0007-pandas-chunked-csv-and-when-to-use-pyspark.md)
- [Count word frequency and find duplicates with dict and Counter](py-0003-word-frequency-and-duplicates-counter.md)

---

**Darunz** · Darun N · Chennai
