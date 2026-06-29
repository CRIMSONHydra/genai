# Lecture 09 — Memory Systems in AI Agents

> LLM calls are stateless, and context windows are finite — so production agents need an explicit memory layer. This lecture frames memory by mirroring human cognition (short-term vs long-term, with factual / episodic / semantic sub-types), then designs an architecture to route messages into the right store. It builds directly on the [RAG](./04-rag-1-intro.md) and agent work, and sets up the next class on graph memory.

---

## 9.1 Why agents need memory: stateless LLMs + finite context

- An LLM API call is a plain **stateless HTTP request** — the server does not remember your previous turn.
- We faked statefulness on the **client side** by keeping a `messages` array and re-sending the whole history every call.
- History you resend isn't recomputed — it's billed/handled as **cache tokens**; only your latest turn is the **input token**. The model answers conditioned on the cache.
- The array is the bottleneck: it's the **context memory** (what you actually pass to the LLM), and context windows are finite (GPT-3.5 ≈ 4k → 128k → ~1M tokens today).

> **Key idea:** Context memory cannot be infinite — same as you can't scale a server vertically forever.

## 9.2 The sliding-window problem

Walk-through the instructor drew:
1. Turn 1: "My name is Harsh." → stored.
2. Many turns of chatting fill the window up to its hard limit.
3. Window **slides** (sliding-window: fixed capacity, drop oldest as new arrives).
4. The "my name is Harsh" turn falls out of the window. Ask "what is my name?" → the LLM can't answer.

> **Gotcha:** This isn't magic — it's the DSA sliding-window concept. Once context overflows, early facts are silently lost, which kills UX.

Non-solutions discussed and rejected: *increase context size* (still finite), *compress the chat* (Google has a research paper on memory compression, partly in LLMs already — but too hard for a "fresh startup" to build). So we solve it with an explicit memory layer.

## 9.3 The human-memory analogy

Goal of these companies is AGI = a human replacement, so copy how humans remember.

- **Short-term memory** — the recent conversation; you recall the last minute/10 min, not word-for-word from 30 min ago.
- **Long-term memory** — durable, salient facts (your friend's name, Scaler's founders) but *not* trivia (what you ate together). The brain keeps only useful info.
- Aside: humans also have "long-short" memory (you remember a project only until the deadline/viva passes, then forget) — noted but **not** implemented here.

> **Key idea:** Don't store everything. Decide what is *useful* enough to persist — that decision is the whole problem.

## 9.4 Short-term memory (already a solved problem)

Not the hard part — we were already doing it. Production pattern:

- Keep a **Redis** cache of a sweet-spot ~**50 messages** (~25 user + 25 assistant). When it grows past 50, **slice** (drop oldest).
- A **cron job** periodically batch-flushes Redis → **Postgres** (push-based). Postgres can also hold embeddings via the **pgvector** extension.
- OpenAI and Anthropic do the same internally — your chat-history sidebar is pulled from Postgres.

> **Why 50, not 50,000?** Overloading context causes **hallucinations**, so cap it at a sweet spot where the model reliably answers from the given context.

## 9.5 Long-term memory: three sub-types

| Type | What it stores | Scoped to user? |
|------|----------------|-----------------|
| **Factual** | Stable facts/preferences: name, employer, "answer in bullet points" | Yes |
| **Episodic** | Events + their outcome / learned signal (e.g. "user dislikes politics talk" → avoid political examples) | Yes |
| **Semantic** | General knowledge true for everyone (course fee, PM of India) | No |

- Factual ≈ a flat fact ("name is Harsh"). Episodic ≈ *something happened and I adapt because of it* — like a friend going quiet on a topic, so you learn to avoid it; or a cricketer learning an opponent can't handle a bouncer.
- We **only solve factual + episodic** — they're user-specific. **Semantic memory is skipped** because it's generic, not per-user.

## 9.6 Architecture: routing messages with LLM-as-judge

Each user/assistant message flows through a queue and is classified by LLM calls (no manual if/else):

```
messages → enqueue (FIFO) → dequeue one at a time
   → LLM #1: short-term vs long-term?   (few-shot prompted)
        if long-term →
   → LLM #2: factual | episodic | semantic?  (few-shot prompted)
        factual  → store fact (key/value style)
        episodic → embed message → vector store
        semantic → skip (not user-scoped)
```

- Use a **strong model** for the judge (GPT-5 / a big model), not the cheap `gpt-4.1-mini` used for chatting.
- The router is **LLM-as-judge** + **few-shot prompting**: give example inputs ("My name is Harsh" → store as fact; "hi there" → store nothing) so the model decides routing. This deciding is the layer's only job.
- Storing should ideally be an **async task** (push to queue), not block the request.

> **Interview tip:** "How do you build agent memory?" → graph DB + vector search + an LLM router. That's the common open-source stack.

## 9.7 Using the memory in a request (mem0 + Qdrant)

The instructor coded a Node.js demo with **mem0** (open-source memory layer) backed by **Qdrant** (vector store, run via a small Docker image on port 6333). Core API:

```js
import { Memory } from "mem0ai";        // configured to use Qdrant
// WRITE — after each turn, persist both sides (scoped to a user!)
await memory.add(
  [{ role: "user", content: query },
   { role: "assistant", content: response.choices[0].message.content }],
  { user_id: "harsh" }                  // omit this → error
);
// READ — at session start, semantic search, not "fetch all"
const result = await memory.search(query, { filter: { user_id: "harsh" } });
const userContext = result.results.map(e => e.memory).join("\n");
```

- Then inject `userContext` into the **system prompt** ("You are a memory-aware agent; context about the user: …"). No `messages` array at all — facts come from the vector DB. Asking "what is my name?" now works across sessions.
- `search` returns a **similarity score**; optionally filter (e.g. keep only score > 0.5) instead of dumping everything — same retrieval idea as RAG.
- `user_id` is mandatory because factual/episodic memory is **scoped to user** — in production you'd pull the real DB user id from the session token.

> **Under the hood:** mem0's GitHub (a monorepo) ships the router as a **system prompt with few-shot examples + rules** ("type of information to be remembered"). e.g. "my name is John, I'm a software engineer" → two facts stored. The instructor's point: you could write that prompt yourself — nothing exotic.

## 9.8 Worked example: e-commerce support bot — which memory?

- User: "Hey agent" → fetch **factual** (long-term): get the name → "Hey Harsh, how can I help?" → **memory-aware agent**.
- "What's my order status?" → no memory has the order number → bot asks for it (**short-term** holds it for this session).
- 2 hours later, "what's my order status?" again → **short-term** still has order #135, no need to re-ask.

## 9.9 Market context

- **mem0 (Mem0 AI)** — open-source memory layer, raised ~$25M. An ex-intern built a competing memory layer and also got funded.
- **AWS Strands** agent SDK uses **mem0** as its memory layer. AWS *could* build it but won't — memory isn't stable/standardized yet (unlike databases), so they **outsource** it rather than own the risk.
- Status: memory is **still active research** — expect it to evolve like databases did before stabilizing. Next class: **graph memory / graph databases** (social platforms already use graphs; now adapted for the GenAI era).

## Key takeaways
- LLM calls are stateless; we maintain state by resending history (cache tokens) — but the **context window is finite**, so it slides and drops old facts.
- **Short-term memory is solved**: Redis cache (~50 messages, slice on overflow) → cron → Postgres (+ pgvector).
- **Long-term memory is the real problem**, split into **factual** (facts/prefs), **episodic** (events → learned behavior), **semantic** (generic — skipped).
- Route each message with **LLM-as-judge + few-shot prompting**: short vs long, then factual/episodic/semantic.
- **Factual → key/value-ish store; episodic → embeddings in a vector store; semantic → skip** (not user-scoped).
- At request time, `search` the vector store and inject results into the **system prompt** → a memory-aware agent that persists across sessions.
- Stack used: **OpenAI API + mem0 + Qdrant (Docker)** in Node.js; everything is per-`user_id` scoped.
- Memory is still research; AWS Strands outsources to mem0 rather than build its own.
