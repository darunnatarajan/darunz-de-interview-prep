---
id: py-0005
title: Shallow copy vs deep copy, and the mutable default argument trap
topic: python/objects-and-references
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, big-data-engineer, etl-bi-developer]
rounds: [screening, coding]
platforms: [python]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Shallow copy vs deep copy, and the mutable default argument trap

## Question

What is the difference between assignment, a shallow copy and a deep copy in Python? And what is wrong with `def add_error(msg, errors=[])`?

## 30-second answer

Assignment does not copy anything; both names point to the same object. A shallow copy makes a new outer object but shares the inner objects, so changing a nested list still changes the original. A deep copy copies everything recursively, so the two are fully independent. The `errors=[]` default is created once, when the function is defined, so every call that uses the default shares and grows the same list. The fix is to default to `None` and create a new list inside the function.

## Full answer

Python names are labels on objects. `b = a` puts a second label on the same object. Whether a change "leaks" depends on whether you change the shared object itself or point a name at a new one.

Example: a pipeline config that one job copies and changes for its own run.

```python
import copy

config = {"source": "s3://raw/orders", "columns": ["order_id", "amount"], "options": {"header": True}}

alias = config                 # same object, no copy
shallow = copy.copy(config)    # new outer dict, inner objects shared
deep = copy.deepcopy(config)   # new objects all the way down

shallow["source"] = "s3://raw/returns"   # top-level change: safe
shallow["columns"].append("city")        # inner change: leaks!
deep["options"]["header"] = False        # deep copy: isolated

print("alias is config      :", alias is config)
print("config['source']     :", config["source"])
print("config['columns']    :", config["columns"])
print("config['options']    :", config["options"])
print("shared inner list    :", shallow["columns"] is config["columns"])
print("deep inner list      :", deep["columns"] is config["columns"])
```

Output:

```text
alias is config      : True
config['source']     : s3://raw/orders
config['columns']    : ['order_id', 'amount', 'city']
config['options']    : {'header': True}
shared inner list    : True
deep inner list      : False
```

The shared config picked up `city` even though only the shallow copy was changed. That is the kind of bug that makes one job quietly change another job's columns.

Ways to make a shallow copy: `copy.copy(x)`, `x.copy()`, `list(x)`, `dict(x)`, `x[:]`, `{**x}`. All of them copy one level only.

**The mutable default argument trap.** Default values are evaluated once, when the `def` line runs, and stored on the function. A mutable default is shared by every call.

```python
def add_error(msg, errors=[]):
    errors.append(msg)
    return errors

print(add_error("null order_id"))
print(add_error("bad date"))          # surprise: the first error is still there
print(add_error.__defaults__)

# The fix: use None and create a new list inside the call
def add_error_safe(msg, errors=None):
    if errors is None:
        errors = []
    errors.append(msg)
    return errors

print(add_error_safe("null order_id"))
print(add_error_safe("bad date"))
```

Output:

```text
['null order_id']
['null order_id', 'bad date']
(['null order_id', 'bad date'],)
['null order_id']
['bad date']
```

In a long-running process, such as a streaming consumer or a web service, this bug means errors from one batch show up in the next one and the list keeps growing.

A close cousin is list multiplication with a nested list:

```python
grid = [[0] * 3] * 2          # two references to the same inner list
grid[0][0] = 9
print(grid)
grid = [[0] * 3 for _ in range(2)]   # two separate lists
grid[0][0] = 9
print(grid)
```

Output:

```text
[[9, 0, 0], [9, 0, 0]]
[[9, 0, 0], [0, 0, 0]]
```

## Follow-ups they ask

- **`is` vs `==`?** `==` compares values. `is` checks whether two names point to the same object. Use `is` for `None`.
- **Is deep copy always the safe choice?** It is safe but can be slow and memory heavy for big structures, and some objects (open files, connections, locks) cannot be deep copied. Copy only what you plan to change.
- **Does a pandas `df.copy()` deep copy?** `df.copy()` (default `deep=True`) copies the data, but Python objects inside object columns, like lists, are not copied recursively. From pandas 3.0, copy on write is always on, so changing a column or slice you took from a DataFrame no longer changes the original.
- **Are tuples affected?** A tuple cannot change, but a list inside a tuple can, and a shallow copy of a tuple shares that list.
- **Does the same trap apply to dataclasses?** Yes, which is why `field(default_factory=list)` exists, and a plain `= []` default on a dataclass field raises an error.

## Common mistakes

- Thinking `b = a` makes a copy.
- Using `.copy()` on a nested config and assuming the nested parts are safe.
- Using `[]` or `{}` as a default argument.
- Writing `if not errors:` instead of `if errors is None:`. If the caller passes in an empty list on purpose, the function swaps it for a new one and the caller never sees the appended item.

## Related questions

- [List vs tuple vs set vs dict, and when to use each](py-0001-list-tuple-set-dict.md)
- [Write a timing and logging decorator for pipeline functions](py-0008-timing-logging-decorator.md)

---

**Darunz** · Darun N · Chennai
