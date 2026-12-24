---
id: gen-0002
title: Chunking strategies for RAG and their trade-offs
topic: genai-data/chunking
level: [1-3y, 3-5y]
difficulty: medium
roles: [genai-data-engineer, data-engineer]
rounds: [screening, coding, system-design]
platforms: [python]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Chunking strategies for RAG and their trade-offs

## Question

Before embedding documents for a RAG system you have to split them into chunks. What chunking strategies do you know, what are the trade-offs, and how would you pick a chunk size? Write a simple chunker with overlap.

## 30-second answer

The main options are fixed-size chunks, fixed-size with overlap, structure-based chunks that follow headings, pages or table boundaries, and semantic chunks that split where the meaning changes. Small chunks give precise matches but can lose context. Large chunks keep context but dilute the embedding and waste prompt space. Overlap stops a sentence from being cut in half at a boundary, at the cost of more vectors. My default is to split by document structure first, then cap each section at a few hundred tokens with a small overlap, keep the heading path as metadata, and then tune size on an evaluation set instead of guessing.

## Full answer

### Why chunking matters

Retrieval works on chunks, not documents. One embedding has to represent the whole chunk. If a chunk covers five topics, its vector is a blur of all five and matches none of them well. If a chunk is one line with no context, it may match the words but not carry enough meaning to answer the question.

### The strategies

| Strategy | How it works | Good for | Weak spot |
|---|---|---|---|
| Fixed size | Cut every N tokens | Fast, simple, predictable cost | Cuts sentences and tables in the middle |
| Fixed size with overlap | Windows of N tokens that share M tokens with the next window | Plain prose, transcripts | More chunks to store and embed, duplicate hits in results |
| Recursive or separator based | Try to split on paragraphs, then sentences, then words, until under the limit | General text | Still blind to headings and tables |
| Structure based | Split on headings, sections, pages, list items, table rows, code blocks | Policies, manuals, contracts, wikis | Sections vary a lot in size, so long ones still need a cap |
| Semantic | Embed sentences and start a new chunk where similarity to the previous sentence drops | Long mixed documents without good headings | Slower and costlier to build, harder to debug, results depend on a threshold |
| Parent and child | Retrieve small child chunks for precision, but send the larger parent section to the model | Long technical documents | More moving parts in the index and the query |

### Choosing a size

- Start with the shape of the questions. Short factual questions ("What is the claim deadline?") work well with smaller chunks. Questions that need a full procedure need larger ones or the parent and child pattern.
- Respect the embedding model's input limit. Text beyond the limit is usually cut off silently.
- Think about the prompt budget. If you send the top 5 chunks of 500 tokens, that is 2,500 tokens of context per question.
- Try two or three sizes, for example 256, 512 and 1,024 tokens with about 10 percent overlap, and compare recall@k on your evaluation set. Pick by evidence.

### Code: fixed-size windows with overlap, and a heading splitter

Real systems count tokens with the embedding model's tokenizer. This example counts words to keep it simple.

```python
import math
import re


def fixed_chunks(words, size, overlap):
    """Split a list of words into windows of `size` words that share `overlap` words."""
    if overlap >= size:
        raise ValueError("overlap must be smaller than size")
    step = size - overlap
    chunks = []
    for start in range(0, len(words), step):
        chunks.append(words[start:start + size])
        if start + size >= len(words):
            break
    return chunks


def expected_count(n, size, overlap):
    if n <= size:
        return 1
    return math.ceil((n - overlap) / (size - overlap))


def split_by_headings(markdown):
    """Return (heading path, body) pairs, one per section."""
    sections, path, body = [], [], []
    for line in markdown.splitlines():
        m = re.match(r"^(#+)\s+(.*)", line)
        if m:
            if body:
                sections.append((" > ".join(path), " ".join(body).strip()))
                body = []
            level = len(m.group(1))
            path = path[:level - 1] + [m.group(2)]
        elif line.strip():
            body.append(line.strip())
    if body:
        sections.append((" > ".join(path), " ".join(body).strip()))
    return sections


words = [f"w{i}" for i in range(10_000)]
chunks = fixed_chunks(words, size=500, overlap=50)
print("chunks:", len(chunks), "expected:", expected_count(10_000, 500, 50))
print("first chunk:", chunks[0][0], "to", chunks[0][-1])
print("second chunk:", chunks[1][0], "to", chunks[1][-1])
print("last chunk:", chunks[-1][0], "to", chunks[-1][-1], "size", len(chunks[-1]))

doc = """# Leave policy
## Casual leave
Employees get 12 days of casual leave per year.
## Sick leave
Employees get 10 days of sick leave. A medical certificate is needed after 2 days.
# Travel policy
## Local travel
Cab bills within Chennai are reimbursed up to INR 1,500 per month.
"""
for heading, body in split_by_headings(doc):
    print(f"[{heading}] {body}")
```

Output:

```text
chunks: 23 expected: 23
first chunk: w0 to w499
second chunk: w450 to w949
last chunk: w9900 to w9999 size 100
[Leave policy > Casual leave] Employees get 12 days of casual leave per year.
[Leave policy > Sick leave] Employees get 10 days of sick leave. A medical certificate is needed after 2 days.
[Travel policy > Local travel] Cab bills within Chennai are reimbursed up to INR 1,500 per month.
```

What to notice:

- With a step of 450 words, a 10,000 word document gives `ceil((10,000 - 50) / 450) = 23` chunks. Without overlap it would be 20. The 23 chunks hold 11,100 words in total, so overlap stored about 11 percent extra text.
- The heading splitter keeps the full heading path ("Leave policy > Sick leave"). Store it as metadata and also prefix it to the chunk text before embedding. A chunk that only says "10 days" means nothing; "Leave policy > Sick leave: 10 days" is findable.

### Special content

- **Tables.** Keep a table together if it is small. For a large table, chunk by groups of rows and repeat the header row in each chunk.
- **Code.** Split on functions or classes, not on a token count.
- **Chat transcripts and call notes.** Split on speaker turns or time windows, with overlap.
- **Mixed language documents.** Keep Tamil or Hindi sections as their own chunks with a language tag, and check that the embedding model handles those languages.

## Follow-ups they ask

- **How much overlap is normal?** Often around 10 to 20 percent of the chunk size. More overlap means more chunks and more near-duplicate results, so deduplicate retrieved chunks before building the prompt.
- **What happens if chunks are too small?** Precision on single facts can be good, but the model gets fragments without context and may answer half a procedure. Recall can also drop because the right content is split across many weak matches.
- **What happens if chunks are too large?** The embedding becomes an average of many ideas, similarity scores flatten, and fewer chunks fit in the prompt.
- **Does changing the chunking mean re-embedding?** Yes. New chunk boundaries mean new texts and new vectors. Treat it like a new index version and compare it on the evaluation set before switching.
- **What is late chunking or contextual chunking?** Ideas that give each chunk some document-level context, for example by adding a short generated summary of the document or section to each chunk before embedding. They can help retrieval but add build cost, so test them like any other change.

## Common mistakes

- Picking 1,000 tokens because a blog post said so, without testing on your own questions.
- Splitting tables row by row without the header, so numbers lose their meaning.
- Dropping heading and section metadata, which hurts both retrieval and citations.
- Using a chunk size above the embedding model's input limit, so the end of every chunk is silently ignored.
- Generating chunk ids from a running counter across the whole corpus, so one new document shifts every id after it.

## Related questions

- [What is a RAG pipeline, and what does a data engineer own in it?](gen-0001-rag-pipeline-and-data-engineer-role.md)
- [Vector databases and vector search for RAG](gen-0003-vector-databases-and-vector-search.md)
- [How do you evaluate a RAG system?](gen-0005-evaluate-a-rag-system.md)
- [Read a huge file line by line with generators and yield](../python/py-0002-generators-read-huge-file.md)

---

**Darunz** · Darun N · Chennai
