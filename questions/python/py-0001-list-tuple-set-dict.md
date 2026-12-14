---
id: py-0001
title: List vs tuple vs set vs dict, and when to use each
topic: python/data-structures
level: [fresher, 1-3y]
difficulty: easy
roles: [data-engineer, analytics-engineer, etl-bi-developer]
rounds: [screening, coding, online-assessment]
platforms: [python]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# List vs tuple vs set vs dict, and when to use each

## Question

What is the difference between a list, a tuple, a set and a dict in Python? Give a data engineering example of when you would pick each one.

## 30-second answer

A list is an ordered, changeable sequence that allows duplicates. A tuple is ordered too, but it cannot be changed, so it can be a dict key or a set item. A set holds unique items with no order and checks membership very fast. A dict maps keys to values with fast lookup by key, and it keeps insertion order since Python 3.7. In a pipeline I use a list for rows in order, a tuple for a fixed record or a composite key, a set for dedupe and "have I seen this id" checks, and a dict for lookups and configs.

## Full answer

| | list | tuple | set | dict |
|---|---|---|---|---|
| Syntax | `[1, 2]` | `(1, 2)` | `{1, 2}` | `{"a": 1}` |
| Ordered | Yes | Yes | No | Yes (insertion order, 3.7+) |
| Mutable | Yes | No | Yes | Yes |
| Duplicates | Allowed | Allowed | Not allowed | Keys unique |
| Hashable (can be a key) | No | Yes, if its items are hashable | No (`frozenset` is) | No |
| `x in ...` cost | O(n), scans | O(n), scans | O(1) average | O(1) average on keys |

```python
# list: ordered, mutable, allows duplicates
cities = ["Chennai", "Bengaluru", "Chennai", "Pune"]
cities.append("Hyderabad")
print("list :", cities)

# tuple: ordered, immutable, hashable if its items are hashable
location = ("Chennai", 13.08, 80.27)
try:
    location[0] = "Madurai"
except TypeError as e:
    print("tuple:", e)

# set: unordered, unique items, fast membership
unique_cities = set(cities)
print("set  :", sorted(unique_cities))
print("'Pune' in set:", "Pune" in unique_cities)

# dict: key -> value, fast lookup by key
state_of = {"Chennai": "Tamil Nadu", "Bengaluru": "Karnataka", "Pune": "Maharashtra"}
print("dict :", state_of.get("Chennai"), "|", state_of.get("Delhi", "unknown"))

# tuple as a dict key (a list cannot be one)
daily_sales = {("Chennai", "2026-12-01"): 45000, ("Pune", "2026-12-01"): 32000}
print("tuple key:", daily_sales[("Chennai", "2026-12-01")])
try:
    bad = {["Chennai", "2026-12-01"]: 45000}
except TypeError as e:
    print("list key:", e)
```

Output:

```text
list : ['Chennai', 'Bengaluru', 'Chennai', 'Pune', 'Hyderabad']
tuple: 'tuple' object does not support item assignment
set  : ['Bengaluru', 'Chennai', 'Hyderabad', 'Pune']
'Pune' in set: True
dict : Tamil Nadu | unknown
tuple key: 45000
list key: unhashable type: 'list'
```

Why membership speed matters in a pipeline. Checking whether an id is in a list scans the list. A set or dict uses a hash table, so the check takes about the same time however big it gets.

```python
import timeit
ids_list = list(range(1_000_000))
ids_set = set(ids_list)
t_list = timeit.timeit(lambda: 999_999 in ids_list, number=100)
t_set = timeit.timeit(lambda: 999_999 in ids_set, number=100)
print(f"list lookup x100: {t_list:.4f} s")
print(f"set  lookup x100: {t_set:.6f} s")
```

Output on one run (your numbers will differ, the gap will not):

```text
list lookup x100: 0.4013 s
set  lookup x100: 0.000006 s
```

Where each one fits in data work:

- **list**: rows read from an API page, column names in a fixed order, a batch of records to insert.
- **tuple**: one fixed record like `(order_id, city, amount)`, a composite key like `(city, date)`, values returned from a function.
- **set**: ids already loaded (to skip duplicates), comparing two column lists with `-`, `&` and `|`.
- **dict**: a lookup table such as state code to state name, a JSON record, pipeline config, counting with keys.

## Follow-ups they ask

- **Is a tuple fully immutable?** The tuple itself is, but if it holds a list, that list can still change. Such a tuple is also not hashable, so it cannot be a dict key.
- **Why can a list not be a dict key?** Dict keys must be hashable. A list can change, so its hash would change and the dict could not find it again.
- **How do you find columns missing from a new file?** Use sets: `set(expected_cols) - set(df_cols)` gives the missing ones.
- **How do you remove duplicates but keep order?** `list(dict.fromkeys(items))`. A plain `set` loses the order.
- **When would you use a `namedtuple` or `dataclass`?** When a record has named fields and you want `row.city` instead of `row[1]`. A frozen dataclass is also hashable.

## Common mistakes

- Saying dicts are unordered. That was true before Python 3.7.
- Using `x in big_list` inside a loop, which makes the loop O(n squared). Convert to a set first.
- Writing `{}` to make an empty set. That is an empty dict. Use `set()`.
- Expecting a set to print in insertion order.

## Related questions

- [Count word frequency and find duplicates with dict and Counter](py-0003-word-frequency-and-duplicates-counter.md)
- [Shallow copy vs deep copy, and the mutable default argument trap](py-0005-shallow-vs-deep-copy-mutable-default.md)

---

**Darunz** · Darun N · Chennai
