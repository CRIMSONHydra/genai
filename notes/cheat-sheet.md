# GenAI Engineering — One-Page Cheat Sheet

> Every quotable line, decision rule, and real-system mapping in one place. Spans all 13 lectures. Software-engineering track: **use** LLMs, don't train them.

---

## 0. The one mental model (say this first, every time)

**A transformer has exactly one job: predict the next token, looped until end-of-string.** Everything else — prompts, tools, RAG, agents, memory, MCP — is just *engineering around a stateless next-token predictor*: you control the context going in (system prompt + history + retrieved docs + tool results), the model emits intent, and **your code is the hands** that touch the real world. The model never runs anything; it only proposes. [`01`](./01-intro-to-genai.md) · [`03`](./03-intro-to-ai-agents.md)

## 1. LLM fundamentals

- A transformer has one job: **predict the next token**, looped until end-of-string.
- Pipeline: **tokenize → embed → positional encoding → attention → predict → detokenize**.
- **Tokens are integers; embeddings are vectors** that give those tokens meaning (OpenAI = 1536 dims).
- You're on the **software-engineering track**: use existing LLMs (OpenAI API + LangChain/LangGraph in JS), don't train them.

## 2. Prompt engineering

- **GIGO:** the model is fixed — your prompt is the only lever and the main cost driver.
- **ChatML wins:** same `{role, content}` messages everywhere; swap baseURL, not code.
- **Stateless API** — resend the full history (cheap cached tokens) to fake memory.
- **System prompt goes first** and controls ~30–40% of app behavior.
- **Five styles:** zero-shot · few-shot (+10%) · chain-of-thought · LLM-as-judge · self-consistency.

## 3. AI agents (the hand-built loop)

- **LLM = brain** (thinks, decides); **developer = hands** (runs the tool). The model never touches your machine.
- A **tool is just a function**: the model emits intent, your code executes and returns the result via the **observe** step.
- Register tools in a **`toolMap`** + describe each in the system prompt, then loop: **model proposes → you run → feed back → repeat** until output.
- Guard destructive tools with a safety check or an **LLM-as-judge evaluate** step: accuracy up, speed down.

## 4. RAG — Retrieval-Augmented Generation

- **RAG = Indexing** (chunk → embed → store) **+ Retrieval** (embed query → similarity search → generate).
- An LLM only knows **pretraining data + system prompt** — RAG injects your private docs **at query time**.
- Use the **SAME embedding model** for indexing and retrieval, or similarity search collides.
- **Vector DB : embeddings :: SQL : strings**; tune **k** to trade context size vs cost vs accuracy.

### Advanced retrieval

- The **user is uncontrollable** (docs + query); only the **retrieval pipeline** is yours to optimize.
- **Accuracy is the metric;** every RAG fix trades speed and cost to buy it — a good problem to have.
- **Query rewriting** = an SLM that fixes typos + adds context before embedding. **Biggest win, just a prompt.**
- **Corrective RAG (CRAG):** rewrite → retrieve → judge chunks vs the **ORIGINAL** query → re-rewrite the bad ones.

## 5. LangChain / LangGraph (orchestration)

- Pure agent = **airplane** (any direction); LangGraph = **train** (autonomous, but on your track).
- **Node** = do work; **Edge** = ordering; one **global state** flows through all nodes (Redux for agents).
- LangChain abstracted provider formats — **ChatML convergence killed the need for it**.
- **LangSmith = Grafana for agents:** traces nodes, latency, tokens, cost (closed-source/paid).
- Learn it conceptually, but **ship on OpenAI Agents SDK** — nobody wants a third-party dependency.

## 6. Agent SDK — fundamentals, threads & tracing

- **Agent = LLM + tools + instructions** — the SDK just abstracts the hand-built loop.
- LangGraph = **developer-drawn tree** (no free hops); Agent SDK = **real graph**, LLM picks the route.
- **Handoffs** route via a gateway agent; if mixed queries break, use **`agent.asTool()`** as the fix.
- **Tool = `{name, description, zod parameters, execute}`** — the LLM fills the params itself.
- **Browser-use loop:** Plan → Act → Observe; screenshots as base64, run locally.
- **`run()`** = `while(true)` over LLM call / tool call / handoff / final output, capped by **max-turns**.
- **Handoff** = transfer control; **Manager** = call another agent as a tool and keep control.
- **Stateful within a run, stateless across runs** — a thread is just replaying `result.history`.
- **Guardrails = LLM-as-judge with a tripwire:** input + output, because input filters get **prompt-injected**.

## 7. Memory systems

- LLM calls are stateless; the context window is finite — so it **slides and silently forgets** old facts.
- **Short-term** = Redis cache (~50 msgs) → cron → Postgres + pgvector. It's already solved.
- **Long-term** = factual + episodic (store), semantic (skip, not user-scoped); route via **LLM-as-judge + few-shot**.
- **Recall** = vector-search the store, inject hits into the system prompt; everything **scoped to `user_id`** (mem0 + Qdrant).

### Graph databases & relational memory

- **Vectors store facts; graphs store the relationships** between facts — that's the whole point.
- Graph memory is **use-case specific** (HR routing, legal cross-refs, social recs). **Default to NOT using it.**
- **Don't write Cypher by hand** — let the LLM generate it, guardrail deletes, verify with LLM-as-judge.
- Graph retrieval is **slow/expensive at scale**; mem0 and most providers moved memory **back to vectors**.

## 8. Conversational & voice AI

- **True voice-to-voice** = audio in, audio out, no text in between; everything else is STT→LLM→TTS stitched together.
- **Never ship the API key to the browser** — mint a short-lived, session-scoped **ephemeral token** (like S3 pre-signed uploads).
- Client talks directly to OpenAI over **WebRTC**; OpenAI offloads WebRTC scaling to **LiveKit**.
- **`RealtimeAgent`** = definition, **`RealtimeSession`** = live connection; tools/handoffs/guardrails/tracing reused unchanged from text agents.
- **Don't train your own voice model** unless extreme (military/space) — hosting + training cost too much; use an API.

## 9. MCP & agent communication

- LLMs predict tokens; tools are their hands — **MCP standardizes how tools are written AND called**.
- **MCP : tools :: HTTP : TCP** — a protocol that adds *predictability*, not raw power; use an SDK over it like Express over HTTP.
- **Flow:** client → host → server; the host mediates, **clients never hit servers directly**.
- **Local server = STDIO transport;** build with `registerTool` (Zod inputSchema, fixed content return) then `server.connect(transport)`.
- **v2 (~28 July)** = stateful → stateless for scaling; expect **breaking changes** and migrate then.

## 10. Deployment & scaling

- **Your server isn't the bottleneck** — the third-party API rate limit (**requests/sec AND tokens/sec**) is.
- Rate-limited LLM? **Put a queue in front** and drain below the limit; startups get years from just load balancers + auto-scaling groups.
- **Production = zero downtime:** blue-green (cut-over) or rolling update (gradual) — **never stop-and-redeploy**.
- **Never expose EC2 directly:** private subnet behind a load balancer / Nginx proxy; and **Terminate (not Stop)** to stop the bill.

---

## "Memorize-this" defenses

- **One job: predict the next token.** Everything else is engineering around a stateless predictor.
- **LLM = brain, developer = hands.** The model proposes; your code executes.
- **Stateless API** — resend full history to fake memory; **cheap cached tokens**.
- **System prompt first** ≈ 30–40% of behavior. **Five prompt styles** (zero/few-shot, CoT, judge, self-consistency).
- **Same embedding model** for index + retrieval, or similarity search collides.
- **Query rewriting = biggest RAG win, just a prompt.** Accuracy is the metric; everything else trades speed/cost.
- **LangGraph = train (your track); Agent SDK = real graph (LLM picks route).** ChatML convergence killed LangChain.
- **Guardrails on input AND output** — input filters get prompt-injected.
- **Memory scoped to `user_id`.** Default to vectors, not graphs.
- **Ephemeral token, never the API key, in the browser.** True voice = no text in between.
- **MCP : tools :: HTTP : TCP.** Client → host → server, never direct.
- **The rate limit is the bottleneck** — queue in front; zero-downtime deploys only.

---

See also: lecture notes [`01`](./01-intro-to-genai.md) · [`02`](./02-prompt-engineering.md) · [`03`](./03-intro-to-ai-agents.md) · [`04`](./04-rag-1-intro.md) · [`05`](./05-rag-2-advanced.md) · [`06`](./06-langchain-langgraph.md) · [`07`](./07-agent-sdk-fundamentals.md) · [`08`](./08-threads-and-tracing.md) · [`09`](./09-memory-systems.md) · [`10`](./10-graph-databases-memory.md) · [`11`](./11-conversational-voice-ai.md) · [`12`](./12-mcp-agent-communication.md) · [`13`](./13-deployment-scaling.md)
