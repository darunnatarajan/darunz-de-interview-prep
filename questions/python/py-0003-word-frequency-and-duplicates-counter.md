---
id: py-0003
title: Count word frequency and find duplicates with dict and Counter
topic: python/collections
level: [fresher, 1-3y]
difficulty: easy
roles: [data-engineer, analytics-engineer, etl-bi-developer]
rounds: [coding, online-assessment, screening]
platforms: [python]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Count word frequency and find duplicates with dict and Counter

## Question

Given some text, count how often each word appears and print the top 3. Then, given a list of order ids, find which ids are duplicated and how many times. Do it once with a plain dict and once with `collections.Counter`.

## 30-second answer

I lowercase and split the text, then count with a dict using `freq[word] = freq.get(word, 0) + 1`. `Counter` does the same in one line, and `most_common(3)` gives the top 3. For duplicates, I count the ids with `Counter` and keep the ones whose count is more than 1. Both are a single pass, so O(n) time.

## Full answer

```python
from collections import Counter, defaultdict

text = """UPI payment failed in Chennai
UPI payment success in Pune
payment failed again in Chennai"""

# 1) Plain dict
freq = {}
for word in text.lower().split():
    freq[word] = freq.get(word, 0) + 1
print("dict   :", freq)

# 2) Counter
counts = Counter(text.lower().split())
print("top 3  :", counts.most_common(3))
print("missing:", counts["delhi"])          # no KeyError, just 0

# Duplicates in a list of order ids
order_ids = [101, 102, 103, 102, 104, 101, 101]
dupes = {oid: n for oid, n in Counter(order_ids).items() if n > 1}
print("dupes  :", dupes)

# Duplicates in the order they first repeat, with a set
seen, repeated = set(), []
for oid in order_ids:
    if oid in seen and oid not in repeated:
        repeated.append(oid)
    seen.add(oid)
print("order  :", repeated)

# Group rows by a key with defaultdict(list)
rows = [("Chennai", 101), ("Pune", 102), ("Chennai", 103)]
by_city = defaultdict(list)
for city, oid in rows:
    by_city[city].append(oid)
print("grouped:", dict(by_city))

# Counters can be added, which helps when merging counts from chunks
part1 = Counter({"Chennai": 3, "Pune": 1})
part2 = Counter({"Chennai": 2, "Delhi": 4})
print("merged :", part1 + part2)
```

Output:

```text
dict   : {'upi': 2, 'payment': 3, 'failed': 2, 'in': 3, 'chennai': 2, 'success': 1, 'pune': 1, 'again': 1}
top 3  : [('payment', 3), ('in', 3), ('upi', 2)]
missing: 0
dupes  : {101: 3, 102: 2}
order  : [102, 101]
grouped: {'Chennai': [101, 103], 'Pune': [102]}
merged : Counter({'Chennai': 5, 'Delhi': 4, 'Pune': 1})
```

Points worth saying in the interview:

- `Counter` is a dict subclass, so everything you know about dicts still works.
- When counts tie, `most_common` keeps the order in which the items were first seen. Here `payment` and `in` both have 3, and `payment` came first.
- The merge with `+` is the same idea used when you count over chunks of a big file and combine the results at the end.
- In real text you would also strip punctuation, for example with `re.findall(r"[a-z]+", text.lower())`.

## Follow-ups they ask

- **What is the time complexity?** O(n) to count. `most_common(k)` uses a heap, so about O(n log k). Sorting all counts is O(m log m) for m unique words.
- **The file is too big for memory. How do you count?** Read it line by line with a generator and update one `Counter`. Memory grows with the number of unique words, not with the file size.
- **How do you find duplicate rows in pandas?** `df[df.duplicated(subset=["order_id"], keep=False)]` returns every copy. `df["order_id"].value_counts()` gives the counts.
- **And in SQL?** `SELECT order_id, COUNT(*) FROM orders GROUP BY order_id HAVING COUNT(*) > 1`.
- **`dict.get` vs `defaultdict` vs `Counter`?** `get` works on any dict. `defaultdict` creates a default value on first access, good for grouping. `Counter` is built for counting and adds `most_common` and arithmetic.

## Common mistakes

- Writing `freq[word] += 1` on a plain dict without a default and getting a `KeyError`.
- Using `order_ids.count(x)` inside a loop, which makes it O(n squared).
- Forgetting to lowercase, so `UPI` and `upi` are counted as different words.
- Converting to a set to "find duplicates". A set removes duplicates; it does not tell you which ones they were.

## Related questions

- [List vs tuple vs set vs dict, and when to use each](py-0001-list-tuple-set-dict.md)
- [Read a huge file line by line with generators and yield](py-0002-generators-read-huge-file.md)
- [Read a large CSV in chunks with pandas, and when to move to PySpark](py-0007-pandas-chunked-csv-and-when-to-use-pyspark.md)

---

**Darunz** · Darun N · Chennai
