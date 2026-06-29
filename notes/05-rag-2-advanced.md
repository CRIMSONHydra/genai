# Lecture 05 — RAG 2: Advanced Retrieval Strategies

> Naive RAG works in a demo and breaks in production. This is a system-design lecture (no new framework code): we take the indexing → retrieval → generation pipeline from [RAG 1](./04-rag-1-intro.md), find where it fails on real users, and bolt retrieval-side optimizations onto it — query rewriting, query translation, LLM-as-judge / corrective RAG, and multi-query (sub-query) generation. The recurring theme: **accuracy is the metric that matters, and every fix trades speed/cost for it.**

---

## 05.1 Recap: the three-step RAG pipeline

From RAG 1, a RAG system has three steps:

1. **Indexing** — split docs into **chunks** (per a chunking strategy), embed each chunk, store `(chunk, embedding)` in a vector DB. Done once, offline.
2. **Retrieval** — embed the user query, do a vector (similarity) search, get back the closest chunks.
3. **Generation** — feed those chunks as **context** to the LLM and ask it to answer from that context.

> **Interview tip:** Know the chunking strategies cold — the instructor said this is a guaranteed viva question (fixed-size, recursive/structural, semantic, etc.). Picking chunking by use-case is part of indexing quality.

## 05.2 Why naive RAG fails in production (GIGO + bottlenecks)

Everything looks fine in the demo because *you* know the technical terms and feed clean docs. Real users don't. Map each failure to a pipeline stage and ask: **is it in our control?**

- **Bottleneck 1 — bad documents (GIGO).** Garbage In, Garbage Out: if the user uploads a messy, typo-ridden, badly formatted PDF, indexing is corrupted and no retrieval can save it. **Not in our control** — we just assume/require clean source docs.
- **Bottleneck 2a — user doesn't know what to ask.** Like humming a tune into YouTube: the query doesn't contain the right technical terms, so retrieval misses the relevant chunks.
- **Bottleneck 2b — typos in the query.** `Node.js` vs `node SJ` produce *drastically* different embeddings → vector search hits the wrong chunks.
- Pulling **too many chunks** bloats the context and causes hallucination.

> **Key idea:** The user is the uncontrollable part of the system. Indexing quality depends on what they upload; the query depends on what they type. **What we *can* fix is the retrieval pipeline** — so that's where all the optimization goes.

## 05.3 The metric that matters: accuracy > speed > cost

Three system-design levers: **accuracy, speed, cost** (same trio as HLD/LLD). If two RAG products are otherwise identical, the differentiator is accuracy.

- Speed/cost without accuracy is worthless: "2+2 = 5 in one nanosecond for $0" — fast and free, but nobody uses it.
- More accuracy → more users → users pay more. Spending a little extra to win accuracy is **a good problem to have**.

> **Gotcha:** Every optimization below *increases cost and latency* (extra LLM calls). That's an accepted trade-off because accuracy is the weighted metric. Speed/cost are later "cherry on top" (more GPUs, self-hosting the SLM).

## 05.4 Query rewriting

Insert one step **before** embedding the user query: a small/cheap model (an **SLM** — a nano GPT/Gemini tier) that does two things:

1. **Fix typos** in the user query.
2. **Add context** to the query.

Example: user types *"what is debugging"* → rewriter expands to *"what is debugging in Node.js and how to set up debugging in VS Code."* The embedding of the rewritten query is far better than the raw one, so vector search hits more relevant chunks.

```text
user query → [SLM: fix typos + add context]  ← query rewriting
            → embed → vector search → chunks → LLM
```

> **Why it works:** the quality of retrieval is entirely downstream of the query embedding. Improve the query text and every later step improves for free. Behaviour is driven entirely by the rewriter's **system prompt** — no fancy code, just a good prompt.

## 05.5 Query translation + LLM-as-judge → Corrective RAG

The whole rewrite-then-retrieve pattern is called **query translation**. Bolt an **LLM-as-judge** onto the retrieved chunks to make it self-correcting:

1. Rewrite query → embed → retrieve chunks.
2. **Judge** each chunk against the *user query*: relevant = good chunk, irrelevant = bad chunk. (Iterate one chunk at a time; the bar is simply "related to the user query or not.")
3. If bad chunks exist, **send feedback to the rewriter** ("this query produced an irrelevant chunk"), rewrite again, retrieve again, accumulate more good chunks.

This rewrite → retrieve → judge → re-rewrite loop is **Corrective RAG (CRAG)** — there's a white paper for it. Net effect: more, higher-quality chunks in the final context → higher accuracy.

```text
user query → query translation → embed → vector search → chunks
                  ▲                                          │
                  └──── LLM-as-judge: any bad chunk? ◄────────┘
                        (feed bad-chunk signal back, re-rewrite)
```

> **Coding-wise it's trivial:** two prompts. Prompt 1 = "fix typos and add context." Prompt 2 (judge) = "given the user query and this chunk, is it relevant? good/bad." The bad chunks drive another rewrite pass.

> **Common confusion:** judge the chunks against the **original user query**, not the rewritten one — the rewrite is a means to retrieval, but relevance is defined by what the user actually wanted.

## 05.6 Multi-query / sub-query generation

Push query translation wider: instead of one rewrite, run **several SLMs in parallel**, each producing its own rewritten/sub-query variant (rewrite-1, rewrite-2, rewrite-3, …). Each variant retrieves its own chunks; the union is merged as context.

- Why: a single embedding lands at one spot in vector space and only "sees" nearby chunks. Multiple phrasings cast a wider net and surface chunks the user's wording would have missed (again, the "hum the tune" problem).
- Same trade-off: more LLM calls = more cost/latency, traded for recall and accuracy.

> Briefly raised by students but deferred to later classes: **hybrid search** (combine vector + keyword), **re-ranking** retrieved chunks, trying **different embedding models**, **caching**, and tuning the **chunk count (top-k)** — fetch too few and you miss context, too many and you hallucinate.

## Key takeaways

- RAG = **indexing → retrieval → generation**; demos pass but production fails on real users.
- **GIGO:** bad uploaded docs corrupt indexing — that and the user's query are the uncontrollable parts; **only the retrieval pipeline is in our control.**
- The metric that matters is **accuracy**; speed and cost are trade-offs you pay to get it.
- **Query rewriting:** an SLM step before embedding that fixes typos and adds context — biggest bang for the buck, just a system prompt.
- **Query translation + LLM-as-judge = Corrective RAG (CRAG):** judge retrieved chunks vs the original query, feed bad ones back to re-rewrite and retrieve more.
- **Multi-query / sub-query generation:** several parallel rewrites widen the search net and improve recall.
- Every accuracy gain costs extra LLM calls (latency + $) — an accepted, "good problem to have" trade-off.
