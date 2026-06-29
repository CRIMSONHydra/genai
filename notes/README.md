# SST GenAI Engineering — Lecture Notes

> *From "what is a token?" to a load-balanced app on EC2.* Thirteen lectures that build the GenAI developer's full stack: start with the transformer's one job (predict the next token), learn to drive it with prompts, ground it in your own data with RAG, give it hands and a loop to become an agent, then orchestrate, remember, standardize, voice-enable, and ship it. Detailed concept notes distilled from the lecture transcripts.

| # | Note | What it covers |
| --- | --- | --- |
| 01 | [Introduction to GenAI](./01-intro-to-genai.md) | The transformer's core job — next-token prediction — walked end to end from tokenization through embeddings, attention, and inference. |
| 02 | [Prompt Engineering](./02-prompt-engineering.md) | Driving an LLM via the Chat Completions API — ChatML roles, statelessness/conversation history, system prompts, and the five core prompting techniques. |
| 03 | [Introduction to AI Agents](./03-intro-to-ai-agents.md) | Building a tool-calling agent from scratch by extending the chain-of-thought loop with a tool step — the hand-rolled version of Cursor / the Agent SDK. |
| 04 | [RAG 1: Introduction to Retrieval-Augmented Generation](./04-rag-1-intro.md) | The two-phase RAG pipeline — indexing (chunk, embed, store) and retrieval (embed query, similarity search, generate) — in Node.js with LangChain + OpenAI + Qdrant. |
| 05 | [RAG 2: Advanced Retrieval Strategies](./05-rag-2-advanced.md) | Why naive RAG breaks in production and how to fix the retrieval side — query rewriting, query translation, Corrective RAG (LLM-as-judge), and multi-query generation. |
| 06 | [LangChain Fundamentals & LangGraph](./06-langchain-langgraph.md) | LangGraph's node/edge/state workflow model for guardrailing autonomous agents, the LangChain message abstraction, and LangSmith observability — and why the stack is being abandoned. |
| 07 | [Agent SDK: Fundamentals](./07-agent-sdk-fundamentals.md) | OpenAI's Agents SDK — defining agents, attaching zod-typed tools, multi-agent orchestration via handoffs (and the beta bugs + agent-as-tool fix). |
| 08 | [Threads & Tracing in the Agent SDK](./08-threads-and-tracing.md) | Production hardening — the run loop, handoff vs manager patterns, threads for memory, input/output guardrails, human-in-the-loop approval, and tracing. |
| 09 | [Memory Systems in AI Agents](./09-memory-systems.md) | Giving stateless agents persistent memory — short-term (Redis→Postgres) vs long-term (factual/episodic/semantic), routed by an LLM-as-judge and stored via mem0 + Qdrant. |
| 10 | [Graph Databases & Relational Memory](./10-graph-databases-memory.md) | A graph-memory (knowledge-graph) layer in Neo4j on top of vector memory for storing relationships — with the caveat the industry is already moving it back onto vectors. |
| 11 | [Conversational & Voice-Based AI Agents](./11-conversational-voice-ai.md) | Voice agents — from the classic STT→LLM→TTS pipeline to modern speech-to-speech via RealtimeAgent/RealtimeSession, WebRTC offloaded to LiveKit, and ephemeral tokens. |
| 12 | [Model Context Protocol (MCP) & Agent Communication](./12-mcp-agent-communication.md) | How Anthropic's MCP standardizes writing and calling LLM tools across providers, with a hands-on TypeScript MCP server wired to Cursor. |
| 13 | [Deployment, Scaling & Final Demos](./13-deployment-scaling.md) | Shipping and scaling a GenAI app — why naive client→server→OpenAI breaks on rate limits, queue/load-balancer fixes, zero-downtime deploys, and a live AWS EC2 + Nginx walkthrough. |

## Study aids

- [📋 Cheat sheet](./cheat-sheet.md) — the one-page map: the transformer pipeline, prompting techniques, the agent loop, RAG phases and fixes, memory types, MCP architecture, and the scaling/deployment defenses.
- [🎴 Flashcards](./flashcards.md) — Q&A cards across every note: tokens vs embeddings, statelessness, tool-calling, retrieval strategies, handoffs vs manager, short- vs long-term memory, ephemeral tokens, queues, and more.
- [📖 Glossary](./glossary.md) — every load-bearing term, from *token*, *embedding*, and *attention* to *RAG*, *handoff*, *guardrail*, *mem0*, *MCP*, and *ephemeral token*, defined in one line each.

## Course arc

The thirteen lectures build up the stack layer by layer — each phase assumes the one before it:

- **01 Foundations.** What an LLM actually is: a next-token predictor, walked from tokenization → embeddings → positional encoding → attention → inference. Sets the vocabulary for everything after.
- **02 Prompting.** The first interface to the model — the Chat Completions API, ChatML roles, statelessness, and the five techniques (zero/few-shot, chain-of-thought, LLM-as-judge, self-consistency).
- **03 Agents (from scratch).** Giving the model hands: a tool is just a function, and the chain-of-thought loop plus a tool step turns a chatbot into an agent that fetches live data and runs commands.
- **04–05 RAG.** Grounding the model in private data: the indexing + retrieval pipeline (04), then the production fixes when naive retrieval fails — query rewriting, translation, Corrective RAG, multi-query (05).
- **06–08 Orchestration.** Putting structure and guardrails around autonomous agents: LangGraph's workflow model (06), the OpenAI Agents SDK and handoffs (07), then threads, guardrails, human-in-the-loop, and tracing for production (08).
- **09–10 Memory.** Engineering state for stateless models: short- vs long-term memory routed by an LLM-as-judge (09), then a graph layer for relationships — and why it's already being walked back (10).
- **11 Voice.** The conversational frontier: the classic STT→LLM→TTS pipeline vs modern speech-to-speech, WebRTC via LiveKit, and protecting the API key with ephemeral tokens.
- **12 Protocols (MCP).** Standardizing how tools are written and called across providers, with a hands-on TypeScript server wired to Cursor.
- **13 Deployment.** Shipping it: why the naive architecture crashes under load, queues and load balancers, zero-downtime deploys, and a live EC2 + Nginx walkthrough.

## Recurring threads

A handful of ideas show up in nearly every note. Internalizing these is most of the course:

- **An LLM is a stateless next-token predictor.** It has no memory, no actions, and no knowledge of your data — every capability in this course (history, tools, RAG, memory) is an external system bolted onto that one primitive.
- **Context is the real product.** The model is fixed; what you *put in front of it* — the prompt, retrieved chunks, tool results, recalled memories — is the entire lever you control. Garbage in, garbage out, at every layer.
- **Retrieval beats fine-tuning for knowledge.** To make a model "know" your private data, you fetch and inject the relevant pieces at query time (RAG), not re-bake the weights — cheaper, fresher, auditable, and the dominant pattern in production.
- **An agent is just LLM + tools + a loop.** Strip away the frameworks and every agent is the same while-loop: think, call a tool, feed the result back, repeat until done. LangGraph and the Agents SDK are convenience and guardrails on top of that.
- **Memory and state must be engineered.** Because the model forgets everything between calls, persistence is a design problem — sliding-window history, short- vs long-term stores, routing rules, and the right database (vector vs graph) for the access pattern.
- **Evals, guardrails, and tracing are what make it production-grade.** LLM-as-judge to validate input and output, human-in-the-loop for risky actions, and tracing/observability to see what the agent actually did — the difference between a demo and a deployed system.
