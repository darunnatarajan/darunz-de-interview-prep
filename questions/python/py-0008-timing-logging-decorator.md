---
id: py-0008
title: Write a timing and logging decorator for pipeline functions
topic: python/decorators
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, etl-bi-developer, dataops-engineer]
rounds: [coding, screening]
platforms: [python]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Write a timing and logging decorator for pipeline functions

## Question

What is a decorator in Python? Write one that you can put on any pipeline step (`extract`, `transform`, `load`) to log when it starts, how long it took, and any error it raised, without changing the step's code.

## 30-second answer

A decorator is a function that takes a function and returns a new function that wraps it. The wrapper accepts `*args, **kwargs`, does something before and after calling the original, and returns its result. For timing I record `time.perf_counter()` before and after, log the duration, and on an exception I log it and re-raise so the pipeline still fails. I use `functools.wraps` so the wrapped function keeps its own name and docstring, which matters for logs and debugging.

## Full answer

`@log_step` above a function is just short for `extract = log_step(extract)`. Functions are objects in Python, so they can be passed in and returned like any value.

```python
import functools
import logging
import time

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(name)s: %(message)s")
log = logging.getLogger("pipeline")


def log_step(func):
    """Log start, end, duration and failures of a pipeline step."""
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        log.info("start %s", func.__name__)
        start = time.perf_counter()
        try:
            result = func(*args, **kwargs)
        except Exception:
            log.exception("failed %s after %.3f s", func.__name__, time.perf_counter() - start)
            raise
        log.info("done  %s in %.3f s", func.__name__, time.perf_counter() - start)
        return result
    return wrapper


@log_step
def extract(n):
    time.sleep(0.2)                       # pretend to read from a source
    return [{"order_id": i, "amount": 100 * i} for i in range(1, n + 1)]


@log_step
def transform(rows):
    return [r for r in rows if r["amount"] >= 300]


@log_step
def load(rows):
    if not rows:
        raise ValueError("nothing to load")
    return len(rows)


loaded = load(transform(extract(5)))
print("rows loaded:", loaded)
print("name kept by wraps:", extract.__name__, "|", extract.__wrapped__.__name__)

try:
    load([])
except ValueError:
    print("load failed, error re-raised to the caller")
```

Output, with the code saved as `/tmp/pipeline.py` (timings will vary a little):

```text
INFO pipeline: start extract
INFO pipeline: done  extract in 0.200 s
INFO pipeline: start transform
INFO pipeline: done  transform in 0.000 s
INFO pipeline: start load
INFO pipeline: done  load in 0.000 s
rows loaded: 3
name kept by wraps: extract | extract
INFO pipeline: start load
ERROR pipeline: failed load after 0.000 s
Traceback (most recent call last):
  File "/tmp/pipeline.py", line 16, in wrapper
    result = func(*args, **kwargs)
  File "/tmp/pipeline.py", line 39, in load
    raise ValueError("nothing to load")
ValueError: nothing to load
load failed, error re-raised to the caller
```

`log.exception` logs at ERROR level and adds the full traceback, which is what you want in pipeline logs. The bare `raise` sends the same error on to the caller, so the scheduler still sees the task fail.

Why `time.perf_counter()` and not `time.time()`: `perf_counter` is meant for measuring durations. `time.time()` is wall-clock time and can jump if the system clock is adjusted.

**A decorator with arguments.** To write `@timed(warn_after=0.1)`, you need one more level: a function that takes the arguments and returns the actual decorator.

```python
def timed(warn_after=None):
    """Decorator factory: @timed(warn_after=0.1) warns when a step is slow."""
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            start = time.perf_counter()
            result = func(*args, **kwargs)
            took = time.perf_counter() - start
            if warn_after is not None and took > warn_after:
                log.warning("%s took %.2f s (limit %.2f s)", func.__name__, took, warn_after)
            else:
                log.info("%s took %.2f s", func.__name__, took)
            return result
        return wrapper
    return decorator


@timed(warn_after=0.1)
def load_to_warehouse():
    time.sleep(0.25)


@timed()
def quick_check():
    pass


load_to_warehouse()
quick_check()
```

Output (with the log format set to `"%(levelname)s %(message)s"`):

```text
WARNING load_to_warehouse took 0.25 s (limit 0.10 s)
INFO quick_check took 0.00 s
```

**What happens without `functools.wraps`:**

```python
def no_wraps(func):
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)
    return wrapper


@no_wraps
def dedupe_orders():
    """Remove duplicate orders."""


print(dedupe_orders.__name__, dedupe_orders.__doc__)
```

Output:

```text
wrapper None
```

Every decorated step would log as `wrapper`, and tools that read the name or docstring would see the wrong one.

## Follow-ups they ask

- **Can you stack decorators? In what order do they run?** Yes. `@a` above `@b` means `a(b(func))`. `b` wraps first, and at call time `a`'s wrapper runs first, on the outside.
- **Where have you seen decorators in data tools?** Airflow's TaskFlow API uses `@task` and `@dag`, pytest uses `@pytest.fixture`, and `functools.lru_cache` caches results. They are all the same pattern.
- **How would you add retries with a decorator?** Make a decorator factory like `@retry(max_attempts=3)` whose wrapper runs the call in a loop with backoff. The rules are the same as in the retry question.
- **Would you `print` or `log` in a decorator?** Log. Logging has levels, timestamps and handlers, and goes to the orchestrator's task logs. `print` does not.
- **How would you also log the row count?** Check the result in the wrapper, for example `len(result)` if it is a list or DataFrame, and add it to the log line. Keep it safe for results that have no length.

## Common mistakes

- Forgetting `return result`, so every decorated function returns `None`.
- Catching the exception to log it and not re-raising, so failures look like success.
- Leaving out `functools.wraps`.
- Writing the wrapper with fixed parameters instead of `*args, **kwargs`, so it breaks on other functions.
- Mixing up `@timed` and `@timed()` for a decorator factory. The factory must be called.

## Related questions

- [Handle API errors with retries and exponential backoff](py-0006-retry-with-exponential-backoff.md)
- [Shallow copy vs deep copy, and the mutable default argument trap](py-0005-shallow-vs-deep-copy-mutable-default.md)

---

**Darunz** · Darun N · Chennai
