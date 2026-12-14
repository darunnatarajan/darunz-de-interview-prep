---
id: py-0006
title: Handle API errors with retries and exponential backoff
topic: python/error-handling
level: [3-5y, 5-8y]
difficulty: hard
roles: [data-engineer, etl-bi-developer, dataops-engineer, genai-data-engineer]
rounds: [coding, scenario]
platforms: [python]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Handle API errors with retries and exponential backoff

## Question

Your pipeline pulls daily settlement data from a payments API. Sometimes the API times out or returns 503 or 429. Write a Python function that retries the call with exponential backoff, and explain which errors you retry and which you do not.

## 30-second answer

I split errors into two groups. Temporary ones, such as timeouts, connection resets, 429 and 5xx, are retried. Permanent ones, such as 400, 401, 403 and 404, fail at once, because retrying will not fix them. Between retries I wait `base * 2 ** (attempt - 1)` seconds, capped at a maximum, with random jitter so many workers do not retry at the same moment. After the last attempt I re-raise the error so the orchestrator marks the task failed. I log every attempt, and I make sure the call is safe to repeat.

## Full answer

Why each part matters:

- **Retry only temporary errors.** A wrong token (401) will be wrong on every try. Retrying it wastes time and can lock the account.
- **Exponential backoff.** Waits of 0.5, 1, 2, 4 seconds give a struggling server room to recover. Fixed short waits keep hammering it.
- **Cap the wait.** Without `max_delay`, attempt 10 would wait over 4 minutes.
- **Jitter.** If 50 tasks fail together and all wait exactly 2 seconds, they all hit the API together again. A random wait spreads them out.
- **Limit the attempts and re-raise.** The pipeline must fail loudly in the end, not hang or swallow the error.

```python
import logging
import random
import time

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s")
log = logging.getLogger("pipeline")


class RetryableError(Exception):
    """Timeouts, connection resets, HTTP 429 and 5xx."""


class FatalError(Exception):
    """HTTP 400, 401, 403, 404: retrying will not help."""


def call_with_retry(func, *args, max_attempts=5, base_delay=0.5, max_delay=30.0, **kwargs):
    for attempt in range(1, max_attempts + 1):
        try:
            return func(*args, **kwargs)
        except FatalError:
            log.error("fatal error, not retrying")
            raise
        except RetryableError as exc:
            if attempt == max_attempts:
                log.error("attempt %d failed: %s. giving up", attempt, exc)
                raise
            # exponential backoff: 0.5, 1, 2, 4 ... capped, with full jitter
            backoff = min(max_delay, base_delay * 2 ** (attempt - 1))
            sleep_for = random.uniform(0, backoff)
            log.warning("attempt %d failed: %s. sleeping %.2f s (cap %.1f s)",
                        attempt, exc, sleep_for, backoff)
            time.sleep(sleep_for)


# A fake payments API that fails a few times before it works
class FakeApi:
    def __init__(self, fail_times, error=RetryableError("HTTP 503")):
        self.fail_times = fail_times
        self.error = error
        self.calls = 0

    def get_settlements(self, date):
        self.calls += 1
        if self.calls <= self.fail_times:
            raise self.error
        return {"date": date, "rows": 1250}


random.seed(42)

api = FakeApi(fail_times=3)
print("result:", call_with_retry(api.get_settlements, "2026-12-01"), "calls:", api.calls)

api = FakeApi(fail_times=10)
try:
    call_with_retry(api.get_settlements, "2026-12-01", max_attempts=3)
except RetryableError as exc:
    print("pipeline marks task failed:", exc, "calls:", api.calls)

api = FakeApi(fail_times=1, error=FatalError("HTTP 401 Unauthorized"))
try:
    call_with_retry(api.get_settlements, "2026-12-01")
except FatalError as exc:
    print("pipeline marks task failed:", exc, "calls:", api.calls)
```

Output (the seed makes the jitter repeatable):

```text
WARNING attempt 1 failed: HTTP 503. sleeping 0.32 s (cap 0.5 s)
WARNING attempt 2 failed: HTTP 503. sleeping 0.03 s (cap 1.0 s)
WARNING attempt 3 failed: HTTP 503. sleeping 0.55 s (cap 2.0 s)
result: {'date': '2026-12-01', 'rows': 1250} calls: 4
WARNING attempt 1 failed: HTTP 503. sleeping 0.11 s (cap 0.5 s)
WARNING attempt 2 failed: HTTP 503. sleeping 0.74 s (cap 1.0 s)
ERROR attempt 3 failed: HTTP 503. giving up
pipeline marks task failed: HTTP 503 calls: 3
ERROR fatal error, not retrying
pipeline marks task failed: HTTP 401 Unauthorized calls: 1
```

This uses "full jitter": the wait is a random value between 0 and the capped backoff. That is why the third wait (0.55 s) is shorter than its cap (2.0 s).

In the real client, map the HTTP status to the right error class:

```python
RETRYABLE_STATUS = {408, 429, 500, 502, 503, 504}

def classify(status):
    if 200 <= status < 300:
        return "ok"
    if status in RETRYABLE_STATUS:
        return "retry"
    return "fail"

for s in [200, 400, 401, 404, 408, 429, 500, 503]:
    print(s, classify(s))
```

Output:

```text
200 ok
400 fail
401 fail
404 fail
408 retry
429 retry
500 retry
503 retry
```

Network timeouts and connection errors from your HTTP library (for example `requests.exceptions.Timeout` and `ConnectionError`) also go in the retry group. Always set a timeout on the request itself, or a hung connection never raises anything to retry.

## Follow-ups they ask

- **The API sends a `Retry-After` header with 429. What do you do?** Respect it. Wait at least that long instead of your own backoff, because the server is telling you its limit.
- **Is it safe to retry a POST that creates a payment?** Only if the call is idempotent. Send an idempotency key so the server ignores a duplicate, or check whether the first call went through before retrying.
- **Would you write this yourself in production?** For a real project I would use a tested library such as `tenacity`, or the retry settings built into the HTTP client, and keep the same rules. Writing it by hand in the interview shows you understand them.
- **Where else does retry live in a pipeline?** The orchestrator retries a whole task (for example `retries` and `retry_delay` in Airflow). Code-level retries handle short blips; task-level retries handle longer outages. Keep both small, or the attempts multiply.
- **What is a circuit breaker?** After many failures in a row, stop calling the API for a while and fail fast, instead of every task waiting through its own retries.

## Common mistakes

- `except Exception: retry`, which also retries bugs like `KeyError` and bad credentials.
- Swallowing the error after the last attempt, so the job shows green with no data.
- No jitter, so parallel workers retry in lockstep.
- No cap and no attempt limit, so a job sleeps for hours.
- No request timeout, so the call hangs and never fails.

## Related questions

- [Write a timing and logging decorator for pipeline functions](py-0008-timing-logging-decorator.md)
- [Flatten a nested JSON into flat columns](py-0004-flatten-nested-json.md)
- [ETL vs ELT and when to choose each](../etl-elt-pipelines/etl-0001-etl-vs-elt.md)

---

**Darunz** · Darun N · Chennai
