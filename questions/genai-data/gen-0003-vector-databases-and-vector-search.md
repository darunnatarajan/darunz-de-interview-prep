---
id: gen-0003
title: Vector databases and vector search for RAG
topic: genai-data/vector-search
level: [3-5y, 5-8y]
difficulty: medium
roles: [genai-data-engineer, data-engineer]
rounds: [screening, system-design]
platforms: [python, postgres]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Vector databases and vector search for RAG

## Question

What is an embedding, and how does a vector database find similar chunks? Explain similarity measures, approximate nearest neighbour indexes, metadata filters and hybrid search. How would you choose a vector store for a RAG project?

## 30-second answer

An embedding is a list of numbers that a model produces for a piece of text, placed so that texts with similar meaning end up close together. A vector database stores these vectors with their text and metadata and answers "give me the k closest vectors to this query vector", usually by cosine similarity or dot product. Comparing against every vector is exact but slow at scale, so stores build approximate nearest neighbour indexes such as HNSW graphs or IVF clusters, trading a little recall for big speed gains. Metadata filters restrict results by things like document type or access group. Hybrid search combines vector results with keyword search such as BM25, which helps with exact terms like policy numbers, product codes or GST rates.

## Full answer

### Embeddings

An embedding model turns text into a fixed-length vector, for example 768 or 1,024 numbers. The query and the chunks must use the same model and version, or their vectors live in different spaces and the distances mean nothing.

### Similarity measures

| Measure | What it compares | Note |
|---|---|---|
| Cosine similarity | The angle between vectors | Ignores length. The most common choice for text |
| Dot product | Angle and length together | Equal to cosine when vectors are normalised to length 1 |
| Euclidean (L2) distance | Straight-line distance | Smaller is closer. Ranks the same as cosine for normalised vectors |

Use the measure the embedding model was trained for. Its documentation usually says.

A tiny example in plain Python:

```python
import math

def cosine(a, b):
    dot = sum(x * y for x, y in zip(a, b))
    na = math.sqrt(sum(x * x for x in a))
    nb = math.sqrt(sum(y * y for y in b))
    return dot / (na * nb)

query = [0.9, 0.1, 0.3]
chunks = {
    "refund-policy": [0.8, 0.2, 0.4],
    "upi-limits":    [0.1, 0.9, 0.2],
    "cancel-order":  [0.7, 0.0, 0.6],
}
for name, vec in sorted(chunks.items(), key=lambda kv: -cosine(query, kv[1])):
    print(f"{name:14} {cosine(query, vec):.3f}")
```

Output:

```text
refund-policy  0.984
cancel-order   0.921
upi-limits     0.271
```

### Exact vs approximate search

Exact (brute force) search compares the query with every vector. That is fine for tens of thousands of chunks, and some teams stay there. At millions of chunks with many queries per second, stores use approximate nearest neighbour (ANN) indexes:

- **HNSW (graph based).** Each vector links to its near neighbours in a layered graph. A search hops through the graph towards the query. Fast and accurate, but the graph lives mostly in memory and takes time to build.
- **IVF (cluster based).** Vectors are grouped into clusters around centroids. A query checks only the nearest few clusters. Cheaper on memory; recall depends on how many clusters you probe.
- **Quantisation (for example product quantisation or int8).** Stores compressed vectors to save memory, with some loss of precision. Often combined with IVF or HNSW.

Each index has knobs that trade recall for speed (how many neighbours or clusters to explore). Tune them against exact search on a sample: run both, and measure what share of the true top 10 the ANN search returns.

### Rough memory math

Raw float32 vectors take `chunks x dimensions x 4 bytes`:

| Chunks | Dimensions | Raw vector size |
|---|---|---|
| 1 million | 768 | 1,000,000 x 768 x 4 = 3.07 GB |
| 1 million | 1,024 | 1,000,000 x 1,024 x 4 = 4.10 GB |
| 1 million | 1,536 | 1,000,000 x 1,536 x 4 = 6.14 GB |

Index structures, text and metadata add more on top. Storing vectors as int8 cuts the raw size by four (1 million x 1,024 dims = 1.02 GB). This is why dimension count and chunk count are cost decisions.

### Metadata filters

Each chunk carries fields like `doc_type`, `language`, `effective_date`, `branch_region` and `allowed_groups`. A query can say "only HR policies, only English, only chunks this user may see".

- **Pre-filtering** applies the filter during the search, so you get k results that all pass the filter.
- **Post-filtering** searches first and filters afterwards. If the filter is strict, you may end up with only 1 or 2 of your 10 results.

Ask how your store handles filters, especially for access control, where a missed filter is a data leak.

### Hybrid search

Vectors are good at meaning ("money back" matches "refund"). Keyword search such as BM25 is good at exact tokens: "Section 80C", "SKU-44721", "18% GST". Hybrid search runs both and merges the lists. A common merge is reciprocal rank fusion (RRF), which adds `1 / (k + rank)` from each list, with k often set to 60:

```python
def rrf(rankings, k=60):
    scores = {}
    for ranking in rankings:
        for rank, doc in enumerate(ranking, start=1):
            scores[doc] = scores.get(doc, 0.0) + 1.0 / (k + rank)
    return sorted(scores.items(), key=lambda kv: -kv[1])

keyword = ["doc-GST-18", "doc-refund", "doc-invoice"]
vector  = ["doc-refund", "doc-return-window", "doc-GST-18"]
for doc, score in rrf([keyword, vector]):
    print(f"{doc:18} {score:.5f}")
```

Output:

```text
doc-refund         0.03252
doc-GST-18         0.03227
doc-return-window  0.01613
doc-invoice        0.01587
```

Documents found by both methods rise to the top. A reranker can then reorder the merged list.

### Choosing a store

| Option | Examples | When it fits |
|---|---|---|
| Vector extension in a database you already run | pgvector on PostgreSQL | Small to medium corpus, you want SQL joins, one less system |
| Search engine with vector support | OpenSearch, Elasticsearch, Azure AI Search | You need strong keyword search and hybrid out of the box |
| Dedicated vector database | Milvus, Qdrant, Weaviate, Pinecone | Large corpus, high query rate, many index options |
| Lakehouse or platform native | Databricks Vector Search and similar services | Source data is already in the lakehouse and you want managed sync from tables |

Questions to ask: corpus size and growth, queries per second, latency target, filter needs, hybrid search, how updates and deletes work, managed or self-hosted, cost, and where the data is allowed to live.

## Follow-ups they ask

- **Can you mix vectors from two embedding models in one index?** No. Rebuild the whole index with the new model, ideally as a new index version that you switch to after testing.
- **Why might ANN search miss the best chunk?** It is approximate. The search explores only part of the graph or a few clusters. Raise the search breadth setting, or check recall against exact search on a sample.
- **When is a plain database with a vector column enough?** When the corpus is in the low millions or below, queries per second are modest, and the team already runs that database well.
- **How do deletes work in an HNSW index?** Many implementations mark vectors as deleted first and clean them up later in a rebuild or compaction, so check that deleted chunks are filtered out of results right away.
- **Is a higher dimension always better?** No. Larger vectors cost more memory and compute. Some models can produce shorter vectors with little quality loss. Measure on your evaluation set.

## Common mistakes

- Using a different embedding model, or a different model version, for queries than for chunks.
- Using cosine on one side and dot product on the other without normalising vectors.
- Relying on post-filtering for access control and leaking or losing results.
- Skipping keyword search, so exact codes and numbers are not found.
- Picking a dedicated vector database for 20,000 chunks when the existing database would do.

## Related questions

- [What is a RAG pipeline, and what does a data engineer own in it?](gen-0001-rag-pipeline-and-data-engineer-role.md)
- [Chunking strategies for RAG and their trade-offs](gen-0002-chunking-strategies-and-trade-offs.md)
- [Keep a RAG index fresh, and handle PII before embedding](gen-0004-keep-rag-index-fresh-and-handle-pii.md)
- [How do you evaluate a RAG system?](gen-0005-evaluate-a-rag-system.md)

---

**Darunz** · Darun N · Chennai
