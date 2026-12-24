---
id: gen-0004
title: Keep a RAG index fresh, and handle PII before embedding
topic: genai-data/index-freshness
level: [3-5y, 5-8y]
difficulty: hard
roles: [genai-data-engineer, data-engineer]
rounds: [system-design, scenario]
platforms: [python, delta-lake]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Keep a RAG index fresh, and handle PII before embedding

## Question

Your RAG chatbot answers from 50,000 support articles and resolved tickets. Articles are edited every day, some are deleted, and tickets contain customer phone numbers, emails, PAN and Aadhaar numbers. How do you keep the vector index up to date without re-embedding everything, how do you version it, and how do you deal with personal data?

## 30-second answer

I keep a manifest of every document with its id, version and content hash, and every chunk with a stable id and its own hash. Each run compares the source with the manifest: new or changed chunks are re-embedded and upserted, chunks that no longer exist are deleted, unchanged ones are skipped. Deletes in the source must become deletes in the index. For bigger changes, like a new embedding model or new chunking, I build a new index version next to the old one, test it on the evaluation set, then switch an alias. For personal data, I detect and mask or drop it before chunking and embedding, because once it is inside a vector and the prompt logs, it is hard to remove. I also store access groups on every chunk and filter by them at query time.

## Full answer

### Why freshness is a data engineering problem

A RAG system that answers from last month's refund policy is worse than no chatbot, because users trust it. Freshness means three things: changed content gets re-indexed, deleted content disappears, and you can say how old the index is.

### Incremental updates

1. **Detect changes at the source.** Use what the source gives you: a modified timestamp, a change feed, CDC from the ticket database, or webhook events from the wiki. If there is nothing, compare content hashes of every document on each run.
2. **Keep a manifest.** One row per document (id, version, hash, last indexed time, status) and one row per chunk (chunk id, document id, chunk hash, embedding model). A Delta or other table format works well for this, because you can `MERGE` into it and look at earlier versions.
3. **Use stable chunk ids.** Build them from the document id plus something stable, like the section path or a hash of the chunk text, rather than a global running number. Then an edit in section 3 does not change the ids of sections 4 to 10.
4. **Diff and apply.** Re-embed only chunks whose hash changed, upsert them, and delete chunks that disappeared.

```python
import hashlib


def h(text):
    return hashlib.sha256(text.encode("utf-8")).hexdigest()


def plan_sync(indexed, current):
    """indexed and current map chunk_id -> content hash. Return what to upsert and delete."""
    upserts = sorted(cid for cid, ch in current.items() if indexed.get(cid) != ch)
    deletes = sorted(cid for cid in indexed if cid not in current)
    return upserts, deletes


indexed = {
    "FAQ-12:0001": h("Refunds reach your UPI account in 3 to 5 working days."),
    "FAQ-12:0002": h("Call support at the number on the app."),
    "FAQ-12:0003": h("Old festive offer terms."),
}
current = {
    "FAQ-12:0001": h("Refunds reach your UPI account in 3 to 5 working days."),
    "FAQ-12:0002": h("Chat with support in the app, 9 AM to 9 PM."),
    "FAQ-12:0004": h("Cancellation is free within 5 minutes of placing the order."),
}
upserts, deletes = plan_sync(indexed, current)
print("upsert:", upserts)
print("delete:", deletes)
```

Output:

```text
upsert: ['FAQ-12:0002', 'FAQ-12:0004']
delete: ['FAQ-12:0003']
```

Only one changed chunk and one new chunk are embedded. The unchanged chunk costs nothing.

### Deletes

- A deleted or unpublished document in the source must delete all its chunks in the index. With a full scan this falls out of the diff. With a change feed, make sure delete events are captured, because many incremental loads only see inserts and updates.
- Some stores apply deletes lazily. Test that a deleted chunk stops appearing in results right away.
- Remember the copies: caches of answers, conversation logs and evaluation sets can also hold the deleted text.

### Versioning the index

Small daily edits go into the live index. Large changes get a new index:

| Change | Approach |
|---|---|
| Article edited | Incremental upsert into the live index |
| New embedding model | Build a full new index, because old and new vectors cannot be compared |
| New chunking rules | Build a new index |
| Parser fix for tables | Re-process affected documents, or build a new index if many are affected |

For a new index, build `support_kb_v4` next to `support_kb_v3`, run the evaluation set against both, then point the application's alias to v4. Keep v3 for a few days so you can switch back. Record the index version in every answer log so you can trace which index produced an answer.

### Freshness SLA and monitoring

- Measure lag: time from a document change in the source to the chunk being searchable. Set a target, for example under one hour for articles.
- Alert on failed runs, sudden drops in document count (a broken connector often looks like "everything was deleted"), and rising parse or embedding errors.
- Add a guard: if a run wants to delete more than, say, 10 percent of the index, stop and ask a human.

### Personal data before embedding

Support tickets are full of PII. Once text is embedded and indexed, it can be retrieved and shown to the wrong person, and it also ends up in prompts and logs.

1. **Decide what the bot needs.** A support bot needs the problem and the resolution, not the customer's phone number. Often the best fix is to drop fields at extraction time.
2. **Detect and mask in Silver, before chunking.** Use pattern rules for structured identifiers and a named entity recognition tool (open-source options such as Microsoft Presidio, or a cloud PII detection service) for names and addresses.
3. **Keep access control metadata.** Tickets from the enterprise desk may be visible only to some agents. Store `allowed_groups` on every chunk and filter in the retrieval query.
4. **Support erasure.** Privacy laws such as India's Digital Personal Data Protection Act, 2023 and the GDPR in Europe expect you to remove a person's data when it is no longer needed or when they ask, within the law's rules. Keep a link from customer id to the chunk ids that came from their tickets, so you can find and delete them.

A simple masking step for Indian identifiers:

```python
import re

PATTERNS = [
    ("EMAIL", re.compile(r"\b[\w.+-]+@[\w-]+\.[\w.]+\b")),
    ("PAN", re.compile(r"\b[A-Z]{5}[0-9]{4}[A-Z]\b")),
    ("AADHAAR", re.compile(r"\b[2-9][0-9]{3}\s?[0-9]{4}\s?[0-9]{4}\b")),
    ("PHONE", re.compile(r"(?<!\d)(?:\+91[\s-]?)?[6-9][0-9]{9}(?!\d)")),
]


def mask(text):
    for label, pattern in PATTERNS:
        text = pattern.sub(f"[{label}]", text)
    return text


ticket = ("Customer Priya (priya.k@example.com, +91 9876543210) says PAN ABCDE1234F "
          "and Aadhaar 2345 6789 0123 were rejected during KYC.")
print(mask(ticket))
```

Output:

```text
Customer Priya ([EMAIL], [PHONE]) says PAN [PAN] and Aadhaar [AADHAAR] were rejected during KYC.
```

Notice the name "Priya" is still there. Regex rules catch structured numbers, not names. That is why you pair them with an entity recognition tool, and why sampling and manually checking masked output is part of the job.

## Follow-ups they ask

- **The source system has no change tracking. What do you do?** Do a full scan, but compare hashes so that only changed chunks are embedded. Scanning is cheap compared with embedding.
- **How do you handle a document that is edited ten times in an hour?** Debounce: process the latest version on each run instead of every event, since only the final state matters for the index.
- **How do you prove a deleted policy can no longer be retrieved?** Keep a test that searches for a unique phrase from the deleted document after each sync and fails if it is found.
- **Should you mask PII or tokenise it?** Mask when the bot never needs the value. Use reversible tokenisation only when a downstream step truly needs the original and is allowed to see it, and keep the token vault separate with tight access.
- **What about PII in user questions?** The same rules apply to prompts and logs. Mask before logging, set a retention period, and keep logs out of the index unless they are reviewed.

## Common mistakes

- Re-embedding the full corpus every night because there is no manifest or hash.
- Capturing inserts and updates but not deletes, so withdrawn offers keep showing up in answers.
- Mixing vectors from two embedding models in one index during a model upgrade.
- Masking PII after embedding, or only in the UI, when it is already in the index and the prompt logs.
- Trusting regex alone for PII and never checking a sample of the output.

## Related questions

- [What is a RAG pipeline, and what does a data engineer own in it?](gen-0001-rag-pipeline-and-data-engineer-role.md)
- [Vector databases and vector search for RAG](gen-0003-vector-databases-and-vector-search.md)
- [How do you evaluate a RAG system?](gen-0005-evaluate-a-rag-system.md)
- [Change data capture: log-based vs query-based vs triggers](../etl-elt-pipelines/etl-0003-change-data-capture-methods.md)
- [Idempotent pipelines and safe reruns](../etl-elt-pipelines/etl-0004-idempotent-pipelines-safe-reruns.md)

---

**Darunz** · Darun N · Chennai
