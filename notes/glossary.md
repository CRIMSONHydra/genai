# Glossary — Generative AI

> A single alphabetized reference for every load-bearing term across the 13 lecture notes. Each entry gives a precise one-line definition and links to the note where the term is developed. When a term spans several notes, the link points at the one that *introduces* it, with secondary mentions noted inline. Duplicates across lectures are merged into the clearest definition.
>
> The whole course rests on one idea: an LLM is a next-token predictor, and everything below — prompting, agents, RAG, memory, deployment — exists to feed it the right tokens and act on the ones it emits.

Jump to: [A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [K](#k) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [Q](#q) · [R](#r) · [S](#s) · [T](#t) · [V](#v) · [W](#w) · [Z](#z)

---

## A

**Accuracy / speed / cost trade-off** — The three system-design levers of a RAG/agent system; accuracy is usually weighted most, and every optimization spends speed or cost to raise it. → [./05-rag-2-advanced.md](./05-rag-2-advanced.md)

**Agent** — An LLM brain (decides and reasons) plus a set of tools (hands and legs), run in a propose-execute-feedback loop until the task is done; in the Agents SDK, created with `new Agent({name, instructions, model, tools})`. → [./03-intro-to-ai-agents.md](./03-intro-to-ai-agents.md), [./07-agent-sdk-fundamentals.md](./07-agent-sdk-fundamentals.md)

**Agent-as-tool (manager pattern)** — Exposing one agent to another as a tool via `agent.asTool()`, so the calling agent stays in control, invokes the other, and replies itself; the workaround for broken native handoffs on mixed queries. → [./07-agent-sdk-fundamentals.md](./07-agent-sdk-fundamentals.md), [./08-threads-and-tracing.md](./08-threads-and-tracing.md)

**Agent run loop** — The SDK's internal `while(true)` loop that each turn does an LLM call, tool call, or handoff, terminating on final output and capped by a max-turns guard. → [./08-threads-and-tracing.md](./08-threads-and-tracing.md)

**Agentic platform** — A product (e.g. Perplexity) that owns no model of its own but wires fine-tuned models to micro-task tools it calls behind the scenes. → [./03-intro-to-ai-agents.md](./03-intro-to-ai-agents.md)

**AssemblyAI** — A hosted speech-to-text (STT) service used to transcribe user audio in the classic voice pipeline. → [./11-conversational-voice-ai.md](./11-conversational-voice-ai.md)

---

## B

**Blue-Green deployment** — A zero-downtime strategy: keep the old (blue) server live, bring up a tested new (green) one, cut traffic over, then kill blue. → [./13-deployment-scaling.md](./13-deployment-scaling.md)

---

## C

**Cached tokens** — Re-sent conversation history that the model conditions on but does not recompute; billed at a much lower rate than fresh input tokens, alongside input and output tokens. → [./02-prompt-engineering.md](./02-prompt-engineering.md), [./09-memory-systems.md](./09-memory-systems.md)

**Celebrity problem** — A high-degree graph node (e.g. 200M followers) whose follower rows scatter across shards, making relational joins prohibitively slow; graph traversal avoids it. → [./10-graph-databases-memory.md](./10-graph-databases-memory.md)

**Chain-of-Thought (CoT)** — Prompting the model to reason in explicit steps before answering, typically via a JSON step schema in the system prompt. → [./02-prompt-engineering.md](./02-prompt-engineering.md)

**ChatML** — OpenAI's prompt format: a `messages` array of `{role, content}` objects; the de facto industry standard. → [./02-prompt-engineering.md](./02-prompt-engineering.md)

**Chunking** — Splitting documents into smaller, semantically meaningful pieces (page / sentence / recursive / fixed-length) during indexing; the class chunked page-by-page. → [./04-rag-1-intro.md](./04-rag-1-intro.md)

**Conditional edge** — A LangGraph edge where the LLM decides which node to route to next, enabling branching (e.g. rewrite a bad query vs proceed). → [./06-langchain-langgraph.md](./06-langchain-langgraph.md)

**Context memory** — The history actually passed to the LLM each call; finite (bounded by the model's context window) and the core memory bottleneck. → [./09-memory-systems.md](./09-memory-systems.md)

**Context window** — The maximum number of input tokens that fit in one API request; the limit that kills the dump-everything RAG approach. → [./04-rag-1-intro.md](./04-rag-1-intro.md)

**Corrective RAG (CRAG)** — A self-correcting loop (rewrite → retrieve → judge chunks → feed bad chunks back to re-rewrite and retrieve more); has its own white paper. → [./05-rag-2-advanced.md](./05-rag-2-advanced.md)

**Cypher** — Neo4j's query language; `CREATE` makes nodes/edges and `MATCH` reads them — the SQL-equivalent for graphs. → [./10-graph-databases-memory.md](./10-graph-databases-memory.md)

---

## D

**developer role** — A ChatML message role used to inject tool results or perform app-side actions, alongside system / user / assistant. → [./03-intro-to-ai-agents.md](./03-intro-to-ai-agents.md)

---

## E

**EC2 instance** — An AWS remote machine with a public IP that runs 24×7; the "server" you deploy your code onto. → [./13-deployment-scaling.md](./13-deployment-scaling.md)

**Edge (graph / relationship)** — A typically directed link between two graph nodes whose name encodes the relation (e.g. `WORKS_AT`, `FOLLOWS`). → [./10-graph-databases-memory.md](./10-graph-databases-memory.md)

**Edge (LangGraph)** — Defines which node executes after which, setting workflow order; `START` and `END` are special marker nodes. → [./06-langchain-langgraph.md](./06-langchain-langgraph.md)

**Embedding** — A vector representation of a token or chunk that captures its semantic meaning (OpenAI embeddings are 1536-dimensional); the chunk is the physical text, the embedding its math form. → [./01-intro-to-genai.md](./01-intro-to-genai.md), [./04-rag-1-intro.md](./04-rag-1-intro.md)

**enable_graph** — A mem0 graph-store config flag (graph provider = Neo4j) available only in older mem0 (~v2.4.6); current mem0 removed graph support. → [./10-graph-databases-memory.md](./10-graph-databases-memory.md)

**Entity creation** — mem0's pipeline of detecting entities from chat, creating their nodes, then linking them with relationships. → [./10-graph-databases-memory.md](./10-graph-databases-memory.md)

**Ephemeral token (client_secret)** — A short-lived, session-scoped credential minted server-side so the browser can call OpenAI directly without exposing the real API key. → [./11-conversational-voice-ai.md](./11-conversational-voice-ai.md)

**Episodic memory** — User-scoped events and the behavior learned from them (e.g. avoid politics); embedded into a vector store. → [./09-memory-systems.md](./09-memory-systems.md)

---

## F

**Factual memory** — User-scoped stable facts and preferences (name, employer, output style); stored as key/value-style facts. → [./09-memory-systems.md](./09-memory-systems.md)

---

## G

**Gateway agent** — An entry/router agent (`Agent.create` with `handoffs:[...]`) that routes each query to the right specialist agent. → [./07-agent-sdk-fundamentals.md](./07-agent-sdk-fundamentals.md)

**GIGO (Garbage In, Garbage Out)** — Bad input tokens produce bad output tokens: prompt quality determines result quality, and messy/typo-filled source docs corrupt indexing beyond what any retrieval step can recover. → [./02-prompt-engineering.md](./02-prompt-engineering.md), [./05-rag-2-advanced.md](./05-rag-2-advanced.md)

**Global state** — A single shared, mutable state object passed through every LangGraph node (Redux-style); a node's mutated state becomes the next node's input. → [./06-langchain-langgraph.md](./06-langchain-langgraph.md)

**GPT** — Generative Pre-trained Transformer — a model that generates output grounded in pre-training data using the transformer architecture. → [./01-intro-to-genai.md](./01-intro-to-genai.md)

**Graph memory / Knowledge graph** — A memory layer that stores entities as nodes and their relationships as edges, capturing connections vector memory cannot. → [./10-graph-databases-memory.md](./10-graph-databases-memory.md)

**Guardrail (tripwire)** — An LLM-as-a-judge check run before (input) or after (output) the agent; `tripwireTriggered = true` throws and trips the run. → [./08-threads-and-tracing.md](./08-threads-and-tracing.md)

---

## H

**Handoff** — Transferring a query/execution from one agent to another so control leaves the originating agent, enabling a real multi-agent graph; a gateway/router agent typically performs it. → [./07-agent-sdk-fundamentals.md](./07-agent-sdk-fundamentals.md), [./08-threads-and-tracing.md](./08-threads-and-tracing.md)

**HumanMessage / AIMessage / SystemMessage** — LangChain message classes abstracting each provider's prompting format — user input, assistant output, and system instructions respectively. → [./06-langchain-langgraph.md](./06-langchain-langgraph.md)

---

## I

**Indexing** — RAG's one-time phase: load documents, chunk them, embed each chunk, and store `{embedding, chunk, metadata}` in a vector DB. → [./04-rag-1-intro.md](./04-rag-1-intro.md)

---

## K

**k (top-k)** — How many relevant chunks to retrieve per query; tuning it controls context size, cost, and accuracy. → [./04-rag-1-intro.md](./04-rag-1-intro.md)

---

## L

**LangGraph** — A framework that wraps an agent in a developer-defined workflow graph (nodes + edges) so the LLM follows a constrained flow instead of having total tool-calling freedom. → [./06-langchain-langgraph.md](./06-langchain-langgraph.md)

**LangSmith** — LangChain's closed-source observability/monitoring product (Grafana-like) that traces nodes, latency, token usage, and cost. → [./06-langchain-langgraph.md](./06-langchain-langgraph.md)

**LiveKit** — A WebRTC infrastructure provider that OpenAI uses internally to handle the scaling/reliability of realtime voice connections. → [./11-conversational-voice-ai.md](./11-conversational-voice-ai.md)

**LLM-as-a-Judge** — Using a second LLM to evaluate (approve/reject or score) another LLM's output, reasoning step, or each retrieved RAG chunk — enabling cross-model orchestration and gating what enters the context. → [./02-prompt-engineering.md](./02-prompt-engineering.md), [./05-rag-2-advanced.md](./05-rag-2-advanced.md)

**Long-term memory** — Durable, salient user info persisted beyond the context window; split into factual, episodic, and semantic. → [./09-memory-systems.md](./09-memory-systems.md)

---

## M

**Max-turns guard** — A limit (~10) that throws `MaxTurnsExceeded` so a stuck agent can't loop forever and waste tokens. → [./08-threads-and-tracing.md](./08-threads-and-tracing.md)

**MCP (Model Context Protocol)** — Anthropic's open standard for writing and calling LLM tools so any MCP-aware model can use them. → [./12-mcp-agent-communication.md](./12-mcp-agent-communication.md)

**MCP client** — The app you interact with that supports MCP (Cursor, Claude desktop, Codex, an Agents-SDK app). → [./12-mcp-agent-communication.md](./12-mcp-agent-communication.md)

**MCP host** — Glue code inside the client that actually communicates with the MCP server; clients never hit servers directly. → [./12-mcp-agent-communication.md](./12-mcp-agent-communication.md)

**MCP server** — Where your registered tools live (local or remote); communicates with clients via the host. → [./12-mcp-agent-communication.md](./12-mcp-agent-communication.md)

**Multi-query / sub-query generation** — Running several parallel SLM rewrites to produce multiple query variants, widening the vector-search net and improving recall. → [./05-rag-2-advanced.md](./05-rag-2-advanced.md)

---

## N

**NACL (Network Access Control List)** — An auto-configured subnet-level security layer protecting resources like databases; rarely edited manually. → [./13-deployment-scaling.md](./13-deployment-scaling.md)

**Neo4j** — The graph database used in class (runs in Docker, exposes a UI port and an API/driver port); alternatives are AWS Neptune and the now-unmaintained Kùzu. → [./10-graph-databases-memory.md](./10-graph-databases-memory.md)

**Nginx (reverse proxy)** — Sits on port 80 in front of the app, forwarding requests to the app's internal port so the EC2 port is never directly exposed. → [./13-deployment-scaling.md](./13-deployment-scaling.md)

**Node (graph)** — A graph entity (e.g. a Person or Organization) holding its facts; in mem0 also carries id, timestamp, and embeddings. → [./10-graph-databases-memory.md](./10-graph-databases-memory.md)

**Node (LangGraph)** — An isolated step in a LangGraph workflow where you do work (LLM call, DB call, tool, read/write); maps to a graph vertex. → [./06-langchain-langgraph.md](./06-langchain-langgraph.md)

---

## O

**observe step** — The CoT step holding a tool's returned result; written by the developer (not the model) and pushed back into message history. → [./03-intro-to-ai-agents.md](./03-intro-to-ai-agents.md)

**openai.fm** — OpenAI's text-to-speech demo/endpoint (voices like Nova, Alloy, Ash) used to convert the LLM reply into an mp3. → [./11-conversational-voice-ai.md](./11-conversational-voice-ai.md)

---

## P

**Plan-Act-Observe loop** — The autonomy loop for browser-use agents: plan an action, execute it, screenshot and compare to confirm, repeat. → [./07-agent-sdk-fundamentals.md](./07-agent-sdk-fundamentals.md)

**Positional encoding** — Information added to embeddings so the model knows each token's position, since word order changes meaning. → [./01-intro-to-genai.md](./01-intro-to-genai.md)

**Prompt injection** — Attacker input that overrides system instructions to make the LLM do something unintended — the LLM analogue of SQL injection. → [./08-threads-and-tracing.md](./08-threads-and-tracing.md)

---

## Q

**Query rewriting** — A small/cheap LLM (SLM) step before embedding that fixes typos and adds context to the user query, improving retrieval. → [./05-rag-2-advanced.md](./05-rag-2-advanced.md)

**Query translation** — The overall pattern of transforming the raw user query before retrieval (rewriting/expansion) to get better-matching embeddings. → [./05-rag-2-advanced.md](./05-rag-2-advanced.md)

**Queue (SQS / RabbitMQ / BullMQ / Kafka)** — A buffer placed before the LLM so requests are drained below the API rate limit; push- vs pull-based mechanisms. → [./13-deployment-scaling.md](./13-deployment-scaling.md)

---

## R

**RAG (Retrieval-Augmented Generation)** — The pattern of retrieving relevant context and augmenting the LLM prompt with it before generation; equals indexing + retrieval. → [./04-rag-1-intro.md](./04-rag-1-intro.md)

**Rate limit (request & token)** — Third-party API caps on requests/sec and tokens/sec; the first thing to break a GenAI app at scale, not your own server. → [./13-deployment-scaling.md](./13-deployment-scaling.md)

**RealtimeAgent / RealtimeSession** — OpenAI Agents SDK voice primitives: `RealtimeAgent` is the agent definition; `RealtimeSession` is the live, stateful WebRTC connection to OpenAI. → [./11-conversational-voice-ai.md](./11-conversational-voice-ai.md)

**Recommended handoff prompt prefix** — OpenAI's `RECOMMENDED_PROMPT_PREFIX` prepended to instructions so the agent understands what a handoff is and actually performs it. → [./08-threads-and-tracing.md](./08-threads-and-tracing.md)

**Reducer (messages channel)** — A function that controls LangGraph state updates; the built-in messages reducer appends each new message to an array so the conversation accumulates. → [./06-langchain-langgraph.md](./06-langchain-langgraph.md)

**Retrieval** — RAG's per-query phase: embed the user query, run similarity search over the vector DB, fetch top-k chunks, and feed them to the LLM. → [./04-rag-1-intro.md](./04-rag-1-intro.md)

**Role** — A message's sender label in ChatML — system, user, assistant, or developer. → [./02-prompt-engineering.md](./02-prompt-engineering.md)

**Rolling update** — A zero-downtime strategy: gradually shift traffic from many v0 servers to new v1 servers before stopping the old ones. → [./13-deployment-scaling.md](./13-deployment-scaling.md)

**Runner (run())** — The function that executes an agent for chat; voice uses a separate WebRTC-based runner with the same agent code. → [./07-agent-sdk-fundamentals.md](./07-agent-sdk-fundamentals.md)

---

## S

**Safety / evaluate layer** — A guard (rule-based range check or a separate LLM-as-judge call) that vets whether a requested tool or command is safe before running it. → [./03-intro-to-ai-agents.md](./03-intro-to-ai-agents.md)

**Security Group** — A per-instance EC2 firewall with inbound/outbound rules; stateful, so allowed inbound responses skip the outbound check. → [./13-deployment-scaling.md](./13-deployment-scaling.md)

**Self-attention** — The mechanism where tokens "talk to each other" so neighboring words disambiguate meaning (e.g. river bank vs money bank). → [./01-intro-to-genai.md](./01-intro-to-genai.md)

**Semantic memory** — Generic knowledge true for all users (course fee, general facts); not user-scoped, so it's skipped by the memory layer. → [./09-memory-systems.md](./09-memory-systems.md)

**Short-term memory** — Recent-conversation memory; in production a ~50-message Redis cache flushed by cron to Postgres. Considered a solved problem. → [./09-memory-systems.md](./09-memory-systems.md)

**Similarity search** — Querying the vector DB for the nearest vectors to the query embedding and returning the matching chunks; a fast lookup rather than a per-query scan. → [./04-rag-1-intro.md](./04-rag-1-intro.md)

**Sliding window** — A fixed-capacity buffer that drops the oldest messages as new ones arrive, causing early facts to fall out of context. → [./09-memory-systems.md](./09-memory-systems.md)

**SLM (Small Language Model)** — A nano/cheap model tier (small GPT/Gemini) used for the lightweight rewrite and judge steps. → [./05-rag-2-advanced.md](./05-rag-2-advanced.md)

**Speech-to-speech (voice-to-voice) model** — A model that maps input audio directly to output audio without transcribing to text internally; expensive to train. → [./11-conversational-voice-ai.md](./11-conversational-voice-ai.md)

**Stateful vs stateless (MCP)** — v1 MCP persists session state (hard to scale); v2 (~28 July) goes stateless, verifying each request by token like JWT. → [./12-mcp-agent-communication.md](./12-mcp-agent-communication.md)

**Stateless (API)** — Each API call has no memory of prior calls; you must resend the full history to maintain context. → [./02-prompt-engineering.md](./02-prompt-engineering.md)

**STDIO transport** — The standard input/output channel used as the transport for local MCP servers in v1. → [./12-mcp-agent-communication.md](./12-mcp-agent-communication.md)

**STT → LLM → TTS pipeline** — The classic way to fake a voice agent: transcribe speech to text, run a text→text LLM, then synthesize the reply back to audio (mp3). → [./11-conversational-voice-ai.md](./11-conversational-voice-ai.md)

**System prompt** — The first message in the array that sets the model's instructions/persona and governs the whole conversation. → [./02-prompt-engineering.md](./02-prompt-engineering.md)

**registerTool** — An MCP SDK call defining a tool's title, description, Zod `inputSchema`, and callback; returns a protocol-fixed content array. → [./12-mcp-agent-communication.md](./12-mcp-agent-communication.md)

---

## T

**Temperature** — A sampling parameter controlling output randomness: low = predictable/safe, high = varied/creative. → [./01-intro-to-genai.md](./01-intro-to-genai.md)

**Thread** — One conversation session whose full message history is persisted and replayed to the agent on each call to provide memory across runs. → [./08-threads-and-tracing.md](./08-threads-and-tracing.md)

**Token** — An integer ID a tokenizer maps text to; can be a character, sub-word, or word depending on the library. → [./01-intro-to-genai.md](./01-intro-to-genai.md)

**Tokenization** — The first pipeline step: converting input text into tokens the model can process. → [./01-intro-to-genai.md](./01-intro-to-genai.md)

**Tool** — An ordinary function you write that the LLM can request to call to fetch external data or perform an action; the LLM picks which to call and fills its params, and your code executes it. In the Agents SDK it's wrapped with `tool({name, description, parameters, execute})`. → [./03-intro-to-ai-agents.md](./03-intro-to-ai-agents.md), [./07-agent-sdk-fundamentals.md](./07-agent-sdk-fundamentals.md), [./12-mcp-agent-communication.md](./12-mcp-agent-communication.md)

**Tool calling** — The mechanism where the model emits intent to call a named tool with args, and the developer's code actually executes it. → [./03-intro-to-ai-agents.md](./03-intro-to-ai-agents.md)

**toolMap** — A registry mapping tool names to their functions so the agent loop can look up and invoke the requested tool. → [./03-intro-to-ai-agents.md](./03-intro-to-ai-agents.md)

**Transformer** — The model architecture (from "Attention Is All You Need") whose core job is to predict the next token. → [./01-intro-to-genai.md](./01-intro-to-genai.md)

---

## V

**Vector database** — A database specialized for storing and similarity-searching embeddings; e.g. Qdrant, Chroma, Pinecone, pgvector. → [./04-rag-1-intro.md](./04-rag-1-intro.md)

---

## W

**Web Speech API (SpeechRecognition)** — A browser-only JS API that live-transcribes speech (the mechanism behind Zoom/Meet captions); not available in Node.js. → [./11-conversational-voice-ai.md](./11-conversational-voice-ai.md)

---

## Z

**Zod** — A data-validation / type-safety library used to declare a tool's parameter schema. → [./07-agent-sdk-fundamentals.md](./07-agent-sdk-fundamentals.md)

---

## See also

- **[./01-intro-to-genai.md](./01-intro-to-genai.md)** — the next-token-prediction model that frames everything here.
- The 13 notes build the stack bottom to top: transformer internals → prompting → agents → RAG → orchestration (LangGraph / Agents SDK) → memory (short/long-term, graph) → voice → MCP → deployment. Terms cross-reference accordingly.
