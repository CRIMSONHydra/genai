# Lecture 04 — RAG 1: Introduction to Retrieval-Augmented Generation

> RAG was the first AI pattern industry put into production. This lecture motivates it from a real business problem (a lawyer with thousands of private case files an LLM has never seen), rejects the naive solutions, and arrives at the two-phase RAG pipeline: **indexing** (chunk → embed → store) and **retrieval** (embed query → similarity search → feed chunks to the LLM). We build it end-to-end in Node.js with LangChain, OpenAI embeddings, and a Qdrant vector DB. Next classes go deeper (chunking strategies, LangGraph, Agent SDK, memory).

---

## 04.1 The problem: an LLM has no access to your private data
An LLM generates output tokens (next-token prediction) based on only two things:
1. **Pretraining data** — public text seen during training.
2. **System prompt** — context you inject at call time.

A Supreme Court lawyer has thousands of **private** case files. The LLM has zero context on them (unless a case is famous enough to be public, e.g. Harshad Mehta / Scam 1992). We want to build a chat agent that answers queries grounded in these private documents.

> **Key idea:** RAG exists because the model doesn't know your data and you can't / won't put all of it in the prompt.

## 04.2 Why fine-tuning and brute-force fail
Walking through the rejected solutions makes the design forced:

- **Fine-tune on the documents** — too expensive and slow; every new case means retraining. Cost is always the first constraint when designing a solution. Rejected.
- **Dump all 3,000 docs into the system prompt** — *works* but **overflows the context window** (context window = how many input tokens fit in one API request). Also wastes tokens/cost when only ~10 docs are relevant. Not feasible.
- **Loop over every doc, ask a cheap SLM "is this relevant to the query?", collect matches, then call the main LLM** — saves the context window and the SLM filter is near-zero cost. Better, but the **bottleneck is that you re-scan all 3,000 docs on every query**. At 30,000 docs the latency is unacceptable.

> **The insight (DSA analogy):** this is the memoization / precompute move. If we precompute the relevance structure once, every query gets fast. That precomputation is *indexing*.

## 04.3 Embeddings recap
Every chunk of text carries **semantic meaning** (hear "Modi" → "PM of India" fires in your head). Anything with semantic meaning can be represented as a **vector** (an *embedding*).

- The LLM doesn't understand words; everything is encoded into numbers (like 'A' → 65). Embeddings are the semantic, numeric form of text.
- **Chunk vs embedding:** the chunk is the *physical* text; the embedding is its *mathematical* (vector) form.
- Embeddings are produced by an embedding model — you cannot compute them locally by hand; OpenAI's server does it.

## 04.4 Phase 1 — Indexing (precompute, once)
Pipeline: **load → chunk → embed → store**.

1. **Load** the document (e.g. a PDF).
2. **Chunk** it into pieces, each with its own semantic meaning. We use simple page-by-page chunking. Other strategies exist (recursive, sentence, fixed-length) — explore them.
3. **Embed** each chunk with an embedding model.
4. **Store** each `{embedding, chunk}` pair in a **vector database**.

> **Vector DB = the database for embeddings.** Strings go in SQL/Mongo; embeddings go in a vector DB. Options named: **Qdrant** (open-source, used in class), **ChromaDB**, **Pinecone** (great but costly when hosted), **pgvector** (Postgres extension). Not a graph DB.

> **Gotcha:** the embedding model used for indexing MUST be the same one used at retrieval. Different models = mismatched vector spaces = similarity search breaks (like hashing with one algorithm and reading back with another → collision).

## 04.5 Phase 2 — Retrieval (per query)
Pipeline: **embed query → similarity search → feed chunks to LLM**.

1. Take the user query and **embed it with the same model** used for indexing.
2. **Similarity search** the vector DB for the nearest vectors; it returns the matching embeddings *and their chunks*.
3. Limit results with **`k`** (e.g. `k = 3`) to fetch only the top-k relevant chunks — this drastically shrinks the context window.
4. Pass those chunks as **context** + the user query to the LLM, which generates the grounded answer.

> Same idea as `SELECT ... WHERE` on a SQL DB: instead of scanning everything, you query and the DB returns just what's relevant. Lookup is fast (hash-map-like), not a per-query O(n) scan.

## 04.6 The code (Node.js + LangChain + OpenAI + Qdrant)
**LangChain is "an npm registry of utility packages"** for these micro-tasks (loading, chunking, embedding, storing) — DRY, don't rewrite what exists.

Spin up Qdrant locally with Docker (`docker-compose up`); dashboard at `localhost:6333`.

```js
// INDEXING
const docs = await new PDFLoader(filePath).load();   // load + page chunking
const embeddings = new OpenAIEmbeddings({ model: "text-embedding-3-large" });
const vectorStore = await QdrantVectorStore.fromDocuments(docs, embeddings, {
  url: "http://localhost:6333",
  collectionName: "section-b",
});

// RETRIEVAL
const store = await QdrantVectorStore.fromExistingCollection(embeddings, {
  url: "http://localhost:6333", collectionName: "section-b",
});
const retriever = store.asRetriever({ k: 3 });
const chunks = await retriever.invoke(userQuery);

// GENERATION — feed chunks as context to the LLM
const response = await client.chat.completions.create({
  model: "gpt-...",
  messages: [
    { role: "system", content: SYSTEM_PROMPT },   // "answer ONLY from provided context"
    { role: "user",   content: userQuery },
  ],
});
```

- Stored record in Qdrant = the **vector** + the **chunk content** + **metadata** (source, page number, total pages).
- The strict system prompt forces the model to answer *only* from the retrieved chunks — and the answer even cited the source pages (e.g. "page 23, 24"), grounding it in the PDF.

> **Embedding model used:** OpenAI `text-embedding-3-large`. Generation via the OpenAI chat completions API in ChatML message format.

## 04.7 So what is RAG?
**Retrieval-Augmented Generation = Indexing + Retrieval.** You *retrieve* relevant private context and *augment* the LLM's prompt with it before *generation*. That's the whole pattern. (Assignment: build your own "NotebookLM" — a simple UI to upload a PDF *or* CSV and chat against it. Swap `PDFLoader` for `CSVLoader`/`TextLoader`/`JSONLoader` as needed.)

## Key takeaways
- An LLM only knows pretraining data + system prompt — it can't see your private docs. RAG bridges that gap.
- Fine-tuning is rejected on cost/retraining; stuffing all docs blows the context window; per-query scanning is too slow. RAG = precompute (memoize) the relevance once.
- **Indexing** (one-time): load → chunk → embed → store in a vector DB, keeping `{embedding, chunk, metadata}`.
- **Retrieval** (per query): embed the query with the *same* model → similarity search → take top-`k` → feed chunks as context to the LLM.
- The retrieval and indexing embedding models MUST match, or similarity search fails.
- Vector DB is to embeddings what SQL/Mongo is to strings; class used **Qdrant** (open-source, Docker). Alternatives: Chroma, Pinecone, pgvector.
- LangChain provides the utility packages (loaders, embeddings, vector stores) so you mostly wire, not write. Stack: Node.js + LangChain + OpenAI `text-embedding-3-large` + Qdrant.
- Tune `k` per use case to control context size, cost, and accuracy. Next class: chunking strategies (the current open bottleneck).
