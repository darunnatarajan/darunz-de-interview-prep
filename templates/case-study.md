# Case study: design a ... pipeline

**Level:** 5-8y · **Rounds:** system-design · **Platforms:** ...

## The prompt

What the interviewer asks.

## 1. Clarify requirements

Functional needs, data volume, latency, freshness SLA, consumers, budget.

## 2. Estimate scale

Events per day, size per day, peak rate, retention.

## 3. High-level architecture

```mermaid
flowchart LR
    S[Sources] --> I[Ingestion] --> B[Bronze] --> SV[Silver] --> G[Gold] --> C[Consumers]
```

## 4. Deep dive

Pick the hardest part: late data, deduplication, CDC, backfills, schema changes.

## 5. Cost, quality and observability

How it is monitored, tested and kept within budget.

## 6. Trade-offs and follow-ups

What you chose, what you gave up, and what the interviewer usually asks next.

---

**Darunz** · Darun N · Chennai
