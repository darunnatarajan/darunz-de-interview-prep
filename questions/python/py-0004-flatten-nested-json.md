---
id: py-0004
title: Flatten a nested JSON into flat columns
topic: python/json
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, analytics-engineer, etl-bi-developer, genai-data-engineer]
rounds: [coding, scenario, online-assessment]
platforms: [python]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Flatten a nested JSON into flat columns

## Question

An orders API returns JSON with nested objects and arrays, like `customer.address.city` and a list of `items`. Write a Python function that flattens one record into a single-level dict with keys like `customer_address_city`, so it can be loaded into a table. How do you handle the lists?

## 30-second answer

I write a recursive function. If the value is a dict, I walk its keys and join the parent key and child key with `_`. If it is a list, I either add the index to the key or, better for analytics, explode it into one row per item. Anything else is a leaf, so I store it under the built-up key. In pandas, `json_normalize` does the same, and its `record_path` and `meta` options explode a list while carrying the parent fields.

## Full answer

```python
import json

order = {
    "order_id": "ORD-1001",
    "customer": {"name": "Kavya", "address": {"city": "Chennai", "pin": "600097"}},
    "payment": {"mode": "UPI", "amount": 1499.0},
    "tags": ["festive", "prime"],
    "items": [
        {"sku": "BK-01", "qty": 2},
        {"sku": "PN-07", "qty": 1},
    ],
}

def flatten(obj, parent_key="", sep="_"):
    """Flatten nested dicts and lists into one level.
    Dict keys are joined with sep. List items get their index in the key."""
    flat = {}
    if isinstance(obj, dict):
        for key, value in obj.items():
            new_key = f"{parent_key}{sep}{key}" if parent_key else str(key)
            flat.update(flatten(value, new_key, sep))
    elif isinstance(obj, list):
        if not obj:
            flat[parent_key] = None
        for i, value in enumerate(obj):
            flat.update(flatten(value, f"{parent_key}{sep}{i}", sep))
    else:
        flat[parent_key] = obj
    return flat

print(json.dumps(flatten(order), indent=2))
```

Output:

```text
{
  "order_id": "ORD-1001",
  "customer_name": "Kavya",
  "customer_address_city": "Chennai",
  "customer_address_pin": "600097",
  "payment_mode": "UPI",
  "payment_amount": 1499.0,
  "tags_0": "festive",
  "tags_1": "prime",
  "items_0_sku": "BK-01",
  "items_0_qty": 2,
  "items_1_sku": "PN-07",
  "items_1_qty": 1
}
```

This works, but indexed columns like `items_0_sku` are a problem for a table. One order has 2 items, the next has 20, and the schema keeps changing. For lists of objects, the usual answer is to **explode**: one row per item, with the order fields repeated. Short lists of plain values, like `tags`, can stay as indexed columns, or be joined into one string or kept as an array column.

With pandas (tested on pandas 3.0.5):

```python
import pandas as pd

order = {k: v for k, v in order.items() if k != "tags"}   # same record, tags left out to keep it short

# One row per order: nested dicts become columns, the list stays as it is
print(pd.json_normalize(order, sep="_").drop(columns="items").to_string(index=False))
print()

# One row per item: explode the list and carry parent fields along
items = pd.json_normalize(
    order,
    record_path="items",
    meta=["order_id", ["customer", "name"], ["customer", "address", "city"]],
    sep="_",
)
print(items.to_string(index=False))
```

Output:

```text
order_id customer_name customer_address_city customer_address_pin payment_mode  payment_amount
ORD-1001         Kavya               Chennai               600097          UPI          1499.0

  sku  qty order_id customer_name customer_address_city
BK-01    2 ORD-1001         Kavya               Chennai
PN-07    1 ORD-1001         Kavya               Chennai
```

In a real pipeline I would model this as two tables: `orders` (one row per order, nested dicts flattened) and `order_items` (one row per item, with `order_id` as the link). That avoids repeating customer data on every item row in storage.

## Follow-ups they ask

- **How would you do this in PySpark?** Select nested fields with dot notation, like `col("customer.address.city").alias("customer_address_city")`, and use `explode("items")` (or `explode_outer` to keep orders with no items) for arrays.
- **What about very deep JSON and recursion limits?** Python's default recursion limit is about 1000 levels. Real API data is rarely that deep, but you can rewrite the function with an explicit stack if needed.
- **What happens to an empty dict?** In this function it adds no column at all. If the column must always exist, add a branch that sets it to `None`, or apply a fixed target schema after flattening.
- **What if a key already contains the separator?** Keys like `customer_name` and `customer.name` could clash. Pick a separator that does not appear in keys, such as `__` or `.`, or check for duplicates.
- **Different records have different keys. What then?** Collect the union of keys, or better, flatten into a fixed expected schema and send unknown fields to a side column or a quarantine table.

## Common mistakes

- Treating a string as a list. A string is iterable, so a careless check like "has `__iter__`" splits it into characters. Check `isinstance(obj, list)`.
- Turning arrays of objects into `items_0_`, `items_1_` columns for a table, which gives an unstable schema.
- Using `explode` and forgetting that records with an empty list disappear.
- Losing the parent key (`order_id`) when exploding, so the child rows cannot be joined back.

## Related questions

- [List vs tuple vs set vs dict, and when to use each](py-0001-list-tuple-set-dict.md)
- [Handle API errors with retries and exponential backoff](py-0006-retry-with-exponential-backoff.md)
- [Auto Loader vs COPY INTO on Databricks](../databricks/db-0001-auto-loader-vs-copy-into.md)

---

**Darunz** · Darun N · Chennai
