---
id: gen-0001
title: What is a RAG pipeline, and what does a data engineer own in it?
topic: genai-data/rag-pipelines
level: [1-3y, 3-5y]
difficulty: medium
roles: [genai-data-engineer, data-engineer]
rounds: [screening, system-design]
platforms: [python]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# What is a RAG pipeline, and what does a data engineer own in it?

## Question

Our team is building a chatbot that answers questions from our internal documents. Explain what a RAG pipeline is, walk me through its stages, and tell me which parts a data engineer is responsible for.

## 30-second answer

RAG means retrieval-augmented generation. Instead of hoping the language model remembers our documents, we find the most relevant pieces of our own content at question time and give them to the model as context, so it answers from them and can cite them. It has two halves. The offline half is a data pipeline: ingest documents, parse them to clean text, split them into chunks, attach metadata, create embeddings and load them into a search index, then keep that index fresh. The online half embeds the user's question, retrieves the top chunks, and sends them with the question to the model. The data engineer mostly owns the offline half, plus the metadata, freshness, access control and monitoring that make retrieval trustworthy.

## Full answer

### Why RAG exists

A language model only knows what it saw in training. It does not know your company's leave policy, last week's product change, or a customer's policy wording. Fine-tuning is slow and does not give citations. RAG keeps the knowledge in a search index you control, so you can update it daily, filter it by who is asking, and show where each answer came from.

### The two halves

```mermaid
flowchart LR
    subgraph Offline["Offline: indexing pipeline (data engineer)"]
        SRC[(Sources<br/>PDFs, wiki, tickets,<br/>database rows)]
        ING[Ingest<br/>connectors, change detection]
        PAR[Parse and clean<br/>text, tables, OCR]
        CHK[Chunk<br/>plus metadata]
        EMB[Embed<br/>batch calls, retries]
        IDX[(Vector or hybrid<br/>search index)]
        SRC --> ING --> PAR --> CHK --> EMB --> IDX
    end

    subgraph Online["Online: query path"]
        Q[User question]
        QE[Embed question]
        RET[Retrieve top k<br/>with metadata filters]
        RR[Optional rerank]
        LLM[LLM answers<br/>with citations]
        Q --> QE --> RET --> RR --> LLM
    end

    IDX --> RET
```

### Each offline stage and what can go wrong

1. **Ingest.** Pull documents from SharePoint, Confluence, Google Drive, S3 or ADLS folders, ticket systems or database tables. Keep a manifest of every document with its id, source path, last modified time and a content hash, so the next run only picks up what changed. Land the raw files in a Bronze area, the same way you would for any other data, so you can reprocess later.
2. **Parse and clean.** Turn PDFs, Word files and HTML into text. This is where most quality problems start. Scanned PDFs need OCR. Tables need to stay as tables (for example as Markdown rows), or the numbers lose their headers. Remove repeated headers, footers and page numbers. Keep the heading structure, because chunking uses it.
3. **Chunk.** Split each document into pieces small enough to retrieve precisely but big enough to make sense alone, often a few hundred tokens with some overlap or split by section. Each chunk gets metadata.
4. **Embed.** Call an embedding model in batches. Handle rate limits with retries and backoff, record which model and version made each vector, and track cost.
5. **Index.** Upsert vectors, text and metadata into a vector store or a search engine that supports vectors, such as pgvector on PostgreSQL, OpenSearch or Elasticsearch, Milvus, Qdrant, Weaviate, Pinecone, Azure AI Search or Databricks Vector Search.
6. **Refresh.** Re-run on a schedule or on change events. Changed documents are re-chunked and re-embedded, deleted ones are removed from the index.

### A chunk record

Every chunk should carry enough metadata to filter, cite, refresh and debug:

| Field | Example | Why it is there |
|---|---|---|
| chunk_id | POL-HEALTH-001:v3:0007 | Stable key for upserts and deletes |
| doc_id, doc_version | POL-HEALTH-001, 3 | Find all chunks of a document when it changes |
| section | 4.2 Claim process | Better citations and context |
| text | Claims must be filed within 30 days of discharge. | What the model reads |
| content_hash | bcb315a929e8 | Skip re-embedding unchanged chunks |
| allowed_groups | support-agents | Filter at query time so people only see what they may see |
| language | en | Filter or route Tamil and Hindi content |
| source_uri | sharepoint/policies/health-001.pdf | Citation link |
| embedding_model | embed-model-v2 | Know which vectors to rebuild when the model changes |

### What the data engineer owns

- Connectors, incremental loads and the document manifest.
- Parsing quality, including tables and scanned files.
- The chunking and metadata design, together with the GenAI or ML engineer.
- Embedding jobs: batching, retries, cost and model versioning.
- Index loads, deletes and freshness SLAs.
- Access control metadata, and removing or masking personal data before it is embedded.
- Monitoring: documents processed, parse failures, chunks per document, index lag, and the evaluation set that tells you whether retrieval got better or worse.

The prompt, the model choice and the chat UI usually belong to the application or ML side. In smaller teams one person does both, so it helps to know the whole flow.

## Follow-ups they ask

- **Why not just fine-tune the model on our documents?** Fine-tuning teaches style and patterns well but is a poor way to store changing facts. It is slower to update, gives no citations and cannot filter by user. Many teams use RAG for knowledge and fine-tuning, if at all, for format or tone.
- **Why not paste all the documents into the prompt?** Even with long context windows, it costs more per question, is slower, and answers often get worse when the right paragraph is buried among thousands of others. Retrieval keeps the context small and relevant.
- **Where does a reranker fit?** After retrieval. You fetch, say, the top 50 chunks cheaply, then a cross-encoder reranker scores each against the question and you keep the top 5. It improves precision at the cost of some latency.
- **How do you handle a document the user is not allowed to see?** Store the allowed groups on every chunk and apply them as a filter inside the retrieval query, not after the model has answered.
- **What do you monitor in production?** Index freshness (time from document change to searchable), parse and embed failure counts, empty retrieval rate, user feedback, and scores on a fixed evaluation set after every pipeline change.

## Common mistakes

- Treating RAG as only a prompt problem and ignoring parsing, which is where many wrong answers come from.
- Storing chunks without document ids and versions, so updates and deletes become impossible.
- Re-embedding everything on every run instead of only changed content.
- Applying access control only in the UI, so restricted text can still reach the model.
- Shipping without an evaluation set, so nobody can tell whether a change helped.

## Related questions

- [Chunking strategies for RAG and their trade-offs](gen-0002-chunking-strategies-and-trade-offs.md)
- [Vector databases and vector search for RAG](gen-0003-vector-databases-and-vector-search.md)
- [Keep a RAG index fresh, and handle PII before embedding](gen-0004-keep-rag-index-fresh-and-handle-pii.md)
- [How do you evaluate a RAG system?](gen-0005-evaluate-a-rag-system.md)
- [Medallion architecture: what goes in Bronze, Silver and Gold?](../warehousing-lakehouse/wl-0002-medallion-architecture-bronze-silver-gold.md)

---

**Darunz** · Darun N · Chennai
