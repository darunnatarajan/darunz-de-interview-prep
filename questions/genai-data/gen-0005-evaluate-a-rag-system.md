---
id: gen-0005
title: How do you evaluate a RAG system?
topic: genai-data/rag-evaluation
level: [3-5y, 5-8y]
difficulty: hard
roles: [genai-data-engineer, data-engineer]
rounds: [system-design, scenario, coding]
platforms: [python]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# How do you evaluate a RAG system?

## Question

The business says the support chatbot "sometimes gives wrong answers". How would you measure the quality of a RAG system in numbers? Explain retrieval metrics like recall@k, precision@k and MRR, how you judge answer quality and groundedness, and how you would build the evaluation set.

## 30-second answer

I evaluate the two halves separately. For retrieval, I need a labelled set of questions with the chunks that answer them, and I measure recall@k (did the right chunk make it into the top k), precision@k (how much of the top k is useful) and MRR (how high the first right chunk ranks). For generation, I check groundedness (is every claim supported by the retrieved context), answer relevance, and correctness against a reference answer, using human review plus an LLM judge that I calibrate against the humans. The evaluation set comes from real user questions, reviewed by subject experts, including hard and unanswerable ones. I run it on every change to chunking, embeddings, prompts or models, and compare against the last version.

## Full answer

### Split the problem

A wrong answer has one of three causes:

1. **The right content was not retrieved** (retrieval problem, or the content is missing from the index).
2. **It was retrieved, but the model ignored or misread it** (generation problem).
3. **The source itself is wrong or outdated** (data problem).

Measuring retrieval and generation separately tells you which one to fix.

### Retrieval metrics

For each question you know the set of relevant chunks. The retriever returns a ranked list.

| Metric | Formula in words | What it tells you |
|---|---|---|
| recall@k | relevant chunks in the top k / all relevant chunks | Did we find what is needed? The most important one for RAG, because the model cannot use what it never sees |
| precision@k | relevant chunks in the top k / k | How much noise goes into the prompt |
| hit rate@k | share of questions with at least one relevant chunk in the top k | A simpler version of recall |
| MRR | average over questions of 1 / rank of the first relevant chunk (0 if none found) | Whether the best chunk is near the top |
| nDCG@k | rewards relevant chunks more when they rank higher, and supports graded relevance | Useful when some chunks are more relevant than others |

Worked example with four questions and k = 3:

```python
def recall_at_k(retrieved, relevant, k):
    return len(set(retrieved[:k]) & relevant) / len(relevant)


def precision_at_k(retrieved, relevant, k):
    return len(set(retrieved[:k]) & relevant) / k


def reciprocal_rank(retrieved, relevant):
    for rank, chunk in enumerate(retrieved, start=1):
        if chunk in relevant:
            return 1 / rank
    return 0.0


eval_set = [
    {"q": "How many days for a refund to UPI?",
     "relevant": {"c12"}, "retrieved": ["c12", "c40", "c07", "c33", "c90"]},
    {"q": "Can I cancel after the restaurant accepts?",
     "relevant": {"c21", "c22"}, "retrieved": ["c05", "c21", "c64", "c22", "c18"]},
    {"q": "Is cash on delivery allowed in Coimbatore?",
     "relevant": {"c77"}, "retrieved": ["c03", "c11", "c19", "c25", "c31"]},
    {"q": "What is the late delivery compensation?",
     "relevant": {"c50", "c51"}, "retrieved": ["c51", "c09", "c50", "c88", "c14"]},
]

k = 3
recalls = [recall_at_k(e["retrieved"], e["relevant"], k) for e in eval_set]
precisions = [precision_at_k(e["retrieved"], e["relevant"], k) for e in eval_set]
rrs = [reciprocal_rank(e["retrieved"], e["relevant"]) for e in eval_set]
for e, r, p, rr in zip(eval_set, recalls, precisions, rrs):
    print(f"{e['q'][:42]:42} recall@3={r:.2f} precision@3={p:.2f} rr={rr:.2f}")
print(f"mean recall@3    = {sum(recalls) / len(recalls):.3f}")
print(f"mean precision@3 = {sum(precisions) / len(precisions):.3f}")
print(f"MRR              = {sum(rrs) / len(rrs):.3f}")
```

Output:

```text
How many days for a refund to UPI?         recall@3=1.00 precision@3=0.33 rr=1.00
Can I cancel after the restaurant accepts? recall@3=0.50 precision@3=0.33 rr=0.50
Is cash on delivery allowed in Coimbatore? recall@3=0.00 precision@3=0.00 rr=0.00
What is the late delivery compensation?    recall@3=1.00 precision@3=0.67 rr=1.00
mean recall@3    = 0.625
mean precision@3 = 0.333
MRR              = 0.625
```

How to read it:

- The Coimbatore question found nothing in the top 5. Check whether the city-specific policy is in the index at all, whether a metadata filter excluded it, or whether keyword search would have found the city name.
- The cancel question found only one of the two needed chunks in the top 3 (c22 is at rank 4), so the answer may be incomplete. Raising k to 5, adding a reranker, or merging the two chunks could help.
- Here MRR equals mean recall@3 by coincidence. They measure different things and usually differ.

### Answer quality

| Check | Question it answers | How to measure |
|---|---|---|
| Groundedness (faithfulness) | Is every claim in the answer supported by the retrieved context? | Split the answer into claims, check each against the context |
| Answer relevance | Does it answer what was asked? | Judge rating against the question |
| Correctness | Does it match the reference answer from an expert? | Compare key facts (numbers, days, amounts) |
| Citation accuracy | Do the cited chunks actually contain the claim? | Check each citation |
| Refusal when unanswerable | Does it say "I don't know" when the content does not exist? | Include questions with no answer in the corpus |

Ways to score:

- **Human review** by support leads or domain experts. Most trusted, slowest. Use it for a sample and to set the standard.
- **LLM as a judge.** A model grades each answer against a rubric. Fast and cheap enough to run on every change, but it has biases. Calibrate it: have humans grade 100 answers, have the judge grade the same 100, and check how often they agree before trusting it.
- **Rule checks.** For facts like "refund in 3 to 5 working days", check that the number in the answer matches the reference.

Open-source frameworks such as Ragas, DeepEval and TruLens, and the evaluation features in platforms like MLflow, package many of these metrics. They still need your labelled data.

### Building the evaluation set

1. **Start from real questions.** Pull a few hundred from search logs, chat logs or support tickets, after masking personal data.
2. **Cover the spread.** Common questions, rare ones, questions that need two chunks, questions with exact codes or numbers, Tamil or Hindi questions if users ask them, and questions the corpus cannot answer.
3. **Label with experts.** For each question, record the relevant chunk ids (or document ids plus section, so labels survive re-chunking) and a short reference answer.
4. **Add synthetic questions carefully.** A model can generate questions from chunks to fill gaps, but review them, because generated questions often copy the chunk's wording and make retrieval look easier than it is.
5. **Version it.** Store it as a table with a version number, keep it out of the index, and update it when policies change, or old reference answers become wrong.
6. **Keep a holdout.** Do not tune every setting on the same questions you report on.

### Make it a pipeline

Run the evaluation set automatically whenever chunking, the embedding model, the index settings, the prompt or the LLM changes. Store the scores per run in a table, compare with the last accepted run, and block the release if recall@k or groundedness drops beyond an agreed limit. In production, add online signals: thumbs up and down, how often users rephrase, escalation to a human agent, and sampled answers reviewed every week.

## Follow-ups they ask

- **Which k do you report?** The k you actually send to the model. If the prompt gets 5 chunks, recall@5 matters most. Report recall at a larger k too, to see whether a reranker could help.
- **How many questions do you need?** Enough that one question does not swing the score much. A few hundred well chosen ones is a practical start; 20 is a smoke test, not an evaluation.
- **Your labels point to chunk ids. What happens when you re-chunk?** The ids change and labels break. Label at document and section level, or store the answer text span, and map it to the new chunks automatically.
- **Groundedness is high but users still complain. Why?** The answer may be faithful to the wrong chunk, or to an outdated document. Check retrieval and freshness, not just faithfulness.
- **How do you evaluate without labelled data on day one?** Start with a small expert-labelled set, use LLM-judged groundedness and relevance on real traffic, and grow the labelled set from questions that got thumbs down.

## Common mistakes

- Judging the whole system by reading ten answers by hand.
- Reporting only answer scores, so you cannot tell retrieval failures from generation failures.
- Trusting an LLM judge without checking it against human labels.
- Building the evaluation set only from synthetic questions generated from the same chunks.
- Not including unanswerable questions, so a bot that never says "I don't know" looks perfect.
- Changing chunking, model and prompt in one go, so you cannot tell which change helped.

## Related questions

- [What is a RAG pipeline, and what does a data engineer own in it?](gen-0001-rag-pipeline-and-data-engineer-role.md)
- [Chunking strategies for RAG and their trade-offs](gen-0002-chunking-strategies-and-trade-offs.md)
- [Vector databases and vector search for RAG](gen-0003-vector-databases-and-vector-search.md)
- [Keep a RAG index fresh, and handle PII before embedding](gen-0004-keep-rag-index-fresh-and-handle-pii.md)

---

**Darunz** · Darun N · Chennai
