# GenAI — Flashcards

> Q on top, **A** below. Cover the answer and self-test yourself before revealing it. Grouped by lecture (13 notes).
>
> Companion to the full notes — jump to any topic: [01 Intro to GenAI](./01-intro-to-genai.md) · [02 Prompt Engineering](./02-prompt-engineering.md) · [03 Intro to AI Agents](./03-intro-to-ai-agents.md) · [04 RAG 1](./04-rag-1-intro.md) · [05 RAG 2](./05-rag-2-advanced.md) · [06 LangChain & LangGraph](./06-langchain-langgraph.md) · [07 Agent SDK Fundamentals](./07-agent-sdk-fundamentals.md) · [08 Threads & Tracing](./08-threads-and-tracing.md) · [09 Memory Systems](./09-memory-systems.md) · [10 Graph Databases](./10-graph-databases-memory.md) · [11 Voice AI](./11-conversational-voice-ai.md) · [12 MCP](./12-mcp-agent-communication.md) · [13 Deployment & Scaling](./13-deployment-scaling.md)

---

## 01 — Introduction to GenAI
[Note →](./01-intro-to-genai.md)

**Q. What does a transformer fundamentally do?**
A. Predicts the next token, repeated in a loop (each predicted token is fed back as input) until an end-of-string token is produced.

**Q. What does GPT stand for and what does each part mean?**
A. Generative (produces new output), Pre-trained (grounded in prior training data), Transformer (the architecture).

**Q. Why are embeddings needed if text is already tokenized into integers?**
A. Raw token IDs carry no meaning; embeddings convert tokens into vectors that capture semantic meaning so the model can relate concepts (similar things land near each other).

**Q. What is the difference between the training and inference phases?**
A. Training = run the pipeline, compute loss vs the desired token, and adjust the model (expensive, done by model makers). Inference = use the already-trained model to predict tokens until end-of-string (what app developers do).

**Q. What is the full transformer pipeline in order?**
A. input → tokenize → input embeddings → positional encoding → (multi-head) self-attention → predict next token → detokenize → output.

**Q. What does temperature control, and what do low vs high values do?**
A. Output randomness: low temperature yields only high-probability, predictable outputs; high temperature yields more varied/creative outputs.

---

## 02 — Prompt Engineering
[Note →](./02-prompt-engineering.md)

**Q. Why is every prompting technique ultimately about the input you send?**
A. Because of GIGO — the model just predicts the next token from input tokens. The model is fixed; the only control you have is the prompt, so good input is the only path to good output.

**Q. What is ChatML and why did it become the industry standard?**
A. A messages array of {role, content} objects (roles: system/user/assistant/developer). OpenAI's market dominance made everyone adopt it; Gemini, Anthropic, and DeepSeek all ship OpenAI-compatible endpoints so you only swap the baseURL.

**Q. OpenAI API calls are stateless. How do you give a conversation memory?**
A. Append the assistant's replies back into the messages array and resend the entire history on each new call. The resent history is billed cheaply as cached tokens.

**Q. Where must a system prompt go, and what happens if you put the instruction in a user message instead?**
A. It must be the first message. As a user message it only steers a short window and decays as the chat grows; a real system prompt persists across the conversation.

**Q. What's the difference between few-shot and zero-shot prompting?**
A. Zero-shot gives the task with no examples (relies on training). Few-shot embeds example input→output pairs (including bad cases), raising accuracy ~10% at the cost of longer/more expensive input.

**Q. Is ChatGPT's 'thinking' mode magic? How is chain-of-thought actually implemented?**
A. No — it's a system prompt instructing the model to reason in explicit JSON steps (start/think/output) before answering, driven by a loop that parses each step and re-feeds it until step === output.

---

## 03 — Introduction to AI Agents
[Note →](./03-intro-to-ai-agents.md)

**Q. Why can't an LLM answer 'what's the weather in Delhi right now?' on its own?**
A. It's frozen at training time and runs on the OpenAI server with no internet or filesystem access, so it has no live data. It needs a tool to fetch it.

**Q. Who actually executes a tool — the model or the developer?**
A. The developer's code. The model only emits the intent (tool name + args); your application runs the function and feeds the result back via an observe step.

**Q. What change turns a chain-of-thought loop into an agent loop?**
A. Replace the evaluate step with a tool step: the model can emit {step:'tool', tool_name, tool_args}, the developer runs it, pushes an observe result, and the loop repeats until an output step.

**Q. How does a single generic executeCommand tool reproduce Cursor?**
A. Using Node's child_process.exec, the agent can run mkdir, create files, and write code unattended from a prompt. Cursor/Windsurf do the same but split work into many micro-tools instead of one exec.

**Q. What's the danger of an exec tool and how do you mitigate it?**
A. The model might run destructive commands like rm -rf. Add a safety layer that checks if the command is in a safe range, or an evaluate step that asks a separate LLM 'is this safe?' (LLM-as-judge).

**Q. Why not just pre-fetch all data into the system prompt?**
A. Token waste — you pay per token in/out, so loading every city's weather when the user asked for one city is expensive. Fetch only the context needed, when needed.

---

## 04 — RAG 1: Introduction to Retrieval-Augmented Generation
[Note →](./04-rag-1-intro.md)

**Q. On what two things does an LLM base its output, and why does that motivate RAG?**
A. Pretraining data and the system prompt. Neither contains your private documents, so RAG injects relevant private context at query time.

**Q. Why are fine-tuning and prompt-stuffing rejected in favor of RAG?**
A. Fine-tuning is costly and needs retraining on every new doc; stuffing all docs overflows the context window and wastes tokens. RAG precomputes relevance once (memoization), so each query is fast and cheap.

**Q. What are the two phases of RAG and their steps?**
A. Indexing: load to chunk to embed to store in a vector DB. Retrieval: embed query to similarity search to take top-k chunks to feed as context to the LLM for generation.

**Q. Why must the indexing and retrieval embedding models be identical?**
A. Different models produce different vector spaces, so the query embedding can't be compared to stored embeddings — similarity search breaks (like hashing with one algorithm and reading back with another).

**Q. What does each record in the Qdrant vector store hold, and what role does the system prompt play?**
A. The vector embedding plus the chunk content plus metadata (source, page number, total pages). The strict system prompt forces the LLM to answer only from the retrieved context — the demo even cited source pages.

**Q. What is the exact stack used in the lecture?**
A. Node.js + LangChain (loaders/embeddings/vector store) + OpenAI text-embedding-3-large for embeddings + OpenAI chat completions for generation + Qdrant vector DB run locally via Docker.

---

## 05 — RAG 2: Advanced Retrieval Strategies
[Note →](./05-rag-2-advanced.md)

**Q. What are the three steps of a RAG pipeline?**
A. Indexing (chunk + embed + store), Retrieval (embed query + vector search for nearest chunks), Generation (LLM answers from retrieved chunks as context).

**Q. In a RAG system, which parts are NOT in our control?**
A. The documents the user uploads (GIGO) and the user's query text. Only the retrieval pipeline is in our control — that's where all optimization goes.

**Q. Why is accuracy the most important RAG metric over speed and cost?**
A. A fast, free system that gives wrong answers is useless ('2+2=5 in a nanosecond for $0'). Higher accuracy attracts paying users; speed/cost are trade-offs you pay to get it.

**Q. What is query rewriting and what does the SLM do?**
A. A small-LLM step inserted before embedding the query. It fixes typos and adds context (e.g. 'what is debugging' → 'debugging in Node.js / VS Code'), producing a better embedding and better retrieval. It's driven by a system prompt.

**Q. What is Corrective RAG (CRAG)?**
A. Query translation plus an LLM-as-judge loop: judge each retrieved chunk against the original query; if bad chunks exist, feed that signal back to re-rewrite the query and retrieve more good chunks.

**Q. How does multi-query / sub-query generation improve accuracy?**
A. Several SLMs run in parallel, each producing a different rewritten query variant. Each retrieves its own chunks, widening the search net so relevant chunks the user's wording missed get surfaced.

---

## 06 — LangChain Fundamentals & LangGraph (Orchestration & Stateful Agents)
[Note →](./06-langchain-langgraph.md)

**Q. What core control problem does LangGraph solve compared to a raw agent?**
A. A raw agent is autonomous — the LLM can call any tool at any time, so the developer loses predictability. LangGraph lets the developer define a workflow (graph) the LLM must operate inside, restoring control while keeping some autonomy (train vs airplane).

**Q. What are the three building blocks of a LangGraph workflow?**
A. Nodes (isolated work steps), edges (ordering / which node runs next, including START and END markers), and a shared global state that flows through and is mutated by every node.

**Q. How does state move through a LangGraph workflow?**
A. There's one global state accessible to all nodes; a node receives the current state, makes changes, and the mutated state becomes the input to the next node. Updates can go through a reducer (e.g. the messages reducer appends to an array).

**Q. What was LangChain's original main value, and why did it become obsolete?**
A. It abstracted each provider's different prompting format into uniform Human/AI/System messages plus tool calling. It became obsolete once everyone converged on the ChatML format, letting you call OpenAI/Gemini/Anthropic directly without a third-party wrapper.

**Q. What is LangSmith and what does it track?**
A. LangChain's closed-source observability tool (like Grafana for agents): it traces which nodes/tools ran, in what order, plus latency, token usage, cost, and inputs/outputs.

**Q. Why is the LangChain/LangGraph stack being abandoned, and for what?**
A. Providers maxed out base models and pivoted to the agentic layer, copying LangGraph's features natively. Companies migrated to OpenAI's Agents SDK (launched July 2025, still beta) to avoid a third-party dependency that might break.

---

## 07 — Agent SDK: Fundamentals
[Note →](./07-agent-sdk-fundamentals.md)

**Q. What is an agent, in one equation?**
A. Agent = LLM + tools + instructions. The Agents SDK just packages what was hand-built earlier; a minimal agent is new Agent({name, instructions}).

**Q. How does LangGraph differ from the Agents SDK in routing?**
A. LangGraph is a developer-drawn directed tree where you can't freely hop between nodes (you add conditionals). The Agents SDK implements a real graph and lets the LLM autonomously choose which tool/agent to route to.

**Q. How does an agent know when to call a tool and what arguments to pass?**
A. From the tool's description and its zod parameters schema. The LLM decides when to invoke it and fills the params itself from the user query. A function call is a tool call.

**Q. What is a handoff and what does it need to work?**
A. A handoff transfers execution from one agent to another. You need a gateway/entry agent (Agent.create({handoffs:[...]})) to start routing, since agents otherwise don't know about each other.

**Q. What are the two beta handoff bugs, and the fix?**
A. (1) The gateway, being an LLM, answers simple queries itself instead of handing off (since fixed). (2) Control doesn't return to the gateway after a handoff, so mixed queries break. Fix: expose agents via agent.asTool() so one agent orchestrates the others.

**Q. What does the browser-use assignment require and what's the key gotcha?**
A. Build a Playwright/Chromium browser-use agent (tools: open_browser, goto_url, click, scroll, take_screenshot) on a Plan→Act→Observe loop. Gotcha: the screenshot step breaks most people — encode screenshots as base64; run locally since browsers are compute-heavy.

---

## 08 — Threads & Tracing in the Agent SDK
[Note →](./08-threads-and-tracing.md)

**Q. Is an Agents SDK agent stateful or stateless across separate run() calls, and how do you add memory?**
A. Stateful within a single run (across its tool calls/handoffs) but stateless across runs. Add memory with a thread: persist result.history and replay the whole history on the next run() call.

**Q. Difference between the handoff pattern and the manager pattern?**
A. Handoff transfers control to a specialist agent (control leaves the caller). Manager keeps control and calls another agent as a tool (agent.asTool), then replies itself.

**Q. Why might a gateway agent fail to hand off a simple query, and what's the fix?**
A. The gateway is itself an LLM and may just answer rather than hand off because it doesn't know what 'handoff' means. Fix: prepend OpenAI's recommended handoff prompt prefix to its instructions (few-shot).

**Q. What is a guardrail in the Agents SDK and what does the tripwire flag do?**
A. An LLM-as-a-judge check on input or output; it returns tripwireTriggered. true means validation failed and the run trips (throws), like an MCB cutting power.

**Q. Why are output guardrails needed if you already have input guardrails?**
A. Input filters can be bypassed by prompt injection, so you must also validate the model's response before any critical action runs.

**Q. Where do you view agent tracing, and what does it show?**
A. On the provider dashboard (e.g. platform.openai.com → Traces). It shows each run's step tree, timings, inputs/outputs, instructions, and which guardrails/handoffs/tools fired — LangSmith-style observability.

---

## 09 — Memory Systems in AI Agents
[Note →](./09-memory-systems.md)

**Q. Why can't you just keep sending the whole chat history forever to maintain state?**
A. LLM calls are stateless and the context window is finite (e.g. ~1M tokens). Once full it slides, dropping old turns, so earlier facts (like your name) are lost.

**Q. How is short-term memory handled in production, and why is it considered solved?**
A. A Redis cache of ~50 messages (sliced on overflow), batch-flushed by a cron job to Postgres (+pgvector). It's just the old message-array idea with proper infra.

**Q. What are the three sub-types of long-term memory, and which is not implemented?**
A. Factual (user facts/prefs), episodic (events + learned behavior), semantic (generic knowledge). Semantic is skipped because it's not user-scoped.

**Q. How does the memory layer decide where a message goes without manual if/else?**
A. LLM-as-judge with few-shot prompting: one LLM call decides short vs long-term, a second classifies factual/episodic/semantic. mem0 ships this as a system prompt + examples.

**Q. At request time, how does a memory-aware agent recall a user's facts?**
A. It calls memory.search(query) on the vector store (filtered by user_id), joins the results, and injects them into the system prompt — no message array needed.

**Q. Why does AWS Strands use mem0 instead of building its own memory layer?**
A. Memory is still unstable research (unlike databases). AWS outsources it to avoid the risk; its niche is infra (EC2 etc.), not memory.

---

## 10 — Graph Databases & Relational Memory
[Note →](./10-graph-databases-memory.md)

**Q. What can graph memory represent that vector memory cannot?**
A. Relationships between facts. Vectors store isolated per-user facts; a graph adds edges connecting entities (e.g. two users both WORKS_AT Scaler).

**Q. Give the two relationship-heavy use cases the instructor highlighted for graph memory.**
A. HR/org routing (find colleagues in the IT team) and legal documents with cross-clause references (links a reference to the page holding the actual clause), which fixes a plain-RAG failure.

**Q. Why do social platforms prefer graph DBs over sharded SQL for the follow graph?**
A. The celebrity problem: a high-follower node's rows scatter across shards, so 'who follows X' becomes expensive cross-shard joins; a graph turns that into a cheap edge traversal.

**Q. How are Cypher queries written in the build pattern, and what safeguards apply?**
A. Don't hand-write them — the LLM generates Cypher from natural language. Guardrail against deletions/unconfirmed inserts and optionally verify with LLM-as-judge.

**Q. Why has mem0 moved graph memory out, and what does it need to still work?**
A. Graph retrieval is slow and compute-expensive (edge traversal per query), so mem0 dropped the graph-DB dependency in favor of vectors plus search; you must pin mem0 ~v2.4.6 to use enable_graph.

**Q. What's a subtle gotcha when building the knowledge graph in mem0?**
A. Memory layers aren't case-aware, so 'Harsh' and 'harsh' become two separate nodes.

---

## 11 — Conversational & Voice-Based AI Agents
[Note →](./11-conversational-voice-ai.md)

**Q. Why is building a voice-to-voice model harder than text-to-text or text-to-image?**
A. Sound is a wave and every person's pitch, modulation, and loudness differ, so mapping audio-in to audio-out is far more complex and expensive to train than mapping over a fixed text vocabulary.

**Q. What are the three stages of the classic (pre-speech-to-speech) voice-agent pipeline, and a tool for each?**
A. STT (AssemblyAI / browser Web Speech API) → text→text LLM (OpenAI chat completions) → TTS (openai.fm), returning an mp3 played on the client.

**Q. How did the old production system handle each voice request at scale?**
A. A server on a big EC2 box spun up a Docker container per request that ran the full STT→LLM→TTS pipeline, returned an mp3, then killed the container.

**Q. In the modern architecture, who does the client talk to, and how is WebRTC scaling handled?**
A. The client connects directly to OpenAI over WebRTC; OpenAI doesn't run that infra itself — it offloads WebRTC scaling/reliability to LiveKit.

**Q. How do you let a browser call a paid LLM voice API without exposing your API key?**
A. Keep the real key on the server; have the server mint a short-lived, session-scoped ephemeral token (client_secret) that the client uses to connect directly to OpenAI — same pattern as S3 pre-signed uploads.

**Q. What's the difference between a RealtimeAgent and a RealtimeSession in the Agents SDK?**
A. RealtimeAgent is the agent definition (instructions, tools, handoffs, guardrails); RealtimeSession is the live stateful connection. Text agents were sessionless; voice agents require a session.

---

## 12 — Model Context Protocol (MCP) & Agent Communication
[Note →](./12-mcp-agent-communication.md)

**Q. Why do LLMs need tools at all?**
A. A transformer only predicts the next token — it can describe how to do a task but cannot execute it. Tools are its hands and legs, letting it send mail, buy stocks, or fetch live data.

**Q. What problem does MCP solve?**
A. Before MCP every provider (OpenAI, Gemini, Claude) had its own tool format, so a tool written for one couldn't be reused by another. MCP is a single standard so a tool written once works with any MCP-aware LLM.

**Q. What is the HTTP analogy for MCP?**
A. MCP : tools :: HTTP : TCP. HTTP wraps TCP with agreed rules (headers, body, status codes, verbs) so any client can talk to any server; MCP wraps tool calls in agreed rules so any LLM can use any tool. You use an SDK over MCP like Express over HTTP.

**Q. Describe the MCP client/host/server flow.**
A. Client (Cursor/Claude/Codex) → host (glue inside the client) → server (where tools live). The client never talks to the server directly; the host mediates.

**Q. Which transport is recommended for a local MCP server, and why?**
A. STDIO. Like C's stdio or Java's BufferedReader, the terminal stream carries input to the tool and output back — it serves as the transport channel without needing a network port.

**Q. What is the major v2 breaking change (~28 July) and why does it matter?**
A. MCP moves from stateful to stateless. Stateful servers must persist session state (DB/Redis/in-memory), which is hard to scale; stateless servers verify each request by token (JWT-style) and scale far better. SSE/stateful transports get deprecated.

---

## 13 — Deployment, Scaling & Final Demos
[Note →](./13-deployment-scaling.md)

**Q. A server scaled to handle 1M calls still crashes at 1000 concurrent users. Why?**
A. The bottleneck is the third-party OpenAI API rate limit (on requests/sec and tokens/sec), not the server itself.

**Q. Why doesn't batching requests solve LLM rate limiting?**
A. There's also a token/sec cap — e.g. 100 batched requests at ~10 tokens each still hit a 1000-token/sec limit. The math doesn't fit.

**Q. What's the standard fix for LLM rate limits at scale, and which services?**
A. Put a queue in front of the LLM and drain it below the limit. Services: AWS SQS, RabbitMQ, BullMQ, Kafka.

**Q. Difference between blue-green and rolling-update deployment?**
A. Blue-green = instant cut-over between two full environments; rolling = incremental, server-by-server traffic shift. Both aim for zero downtime.

**Q. Why is a fresh EC2 instance unreachable despite having a public IP?**
A. Its security group (firewall) blocks all access by default; you must add inbound rules (e.g. port 22 for SSH, port 80 for HTTP).

**Q. Why must you Terminate rather than Stop an EC2 instance after a demo?**
A. A stopped instance still bills you because it holds a public IP. Only termination stops the charges.

---

> **Study tip.** Cover the **A** line, answer aloud, then reveal. Drill the cards you miss twice. The recurring threads — GIGO, stateless calls + replayed history, LLM-as-judge, fetch-only-what-you-need, and keep coordination local — show up across nearly every lecture, so master those and most cards follow.
