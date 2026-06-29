# Lecture 06 — LangChain Fundamentals & LangGraph (Orchestration & Stateful Agents)

> After hand-rolling a "mini Cursor" agent in earlier classes, our code got messy: the LLM had full control over which tools to call and the flow was unpredictable. This lecture introduces **LangGraph** as a way to put guardrails (a *workflow*) around an agent, plus **LangChain** (the utility wrapper) and **LangSmith** (observability). The instructor is upfront: this whole stack is being abandoned in industry for **OpenAI's Agents SDK** (the next lecture), so treat this as conceptual background and "still-used-by-some" knowledge, not the production target.

---

## 6.1 Why orchestration: from procedural to autonomous

- **Pre-AI era = procedural code.** You write step 1 → step 2 → step 3 (auth, authz, API call). The developer has **100% certainty** what runs and what the output is.
- **Agentic AI era = autonomous code.** You build small tools (functions) and hand the LLM full access. The LLM decides *which* tool to call *when*. You gain flexibility but **lose control and predictability** — with 100 tools, the LLM may call any of them at any time.
- **The problem:** as an agent grows (like the mini-Cursor we built), the flow becomes opaque and hard to reason about.

> **Analogy:** A pure agent is an **airplane** — flies any direction, any altitude. LangGraph is a **train** — it still moves itself (some autonomy: speed), but it can only follow the track you laid down.

## 6.2 LangGraph = a developer-defined workflow

LangGraph lets the developer define a **workflow** (a graph) the LLM must operate inside. You re-take some control while still leaving room for autonomy.

- **Node** — an isolated step where you do work: call an LLM, hit a DB, read/write, run a tool. Maps to a graph vertex.
- **Edge** — defines which node runs after which (the order). Maps to a graph edge.
- **START / END** — special marker nodes telling the graph where to begin and stop (like `main()` being the entry point, or a linked-list head/tail).

Example workflow (this is just our [RAG](./04-rag-1-intro.md) retrieval flow drawn as a graph): user query → embed → vector search → fetch chunks → LLM generation → END. Each box is a node; the arrows are edges.

**Two stated advantages:**
1. **Portable** — abstract your whole workflow into a function and share/publish it; others reuse your pipeline instead of rebuilding.
2. **Debuggable** — if a node breaks, you can isolate it and restart the process from that node.

> **Note:** **n8n** (and similar drag-and-drop tools) are just a *visual representation* of this same node/edge graph idea — for non-coders.

## 6.3 Global state (the "Redux" of LangGraph)

Every node shares one **global state** object, accessible and mutable across all nodes.

- Think React state management (Redux / Recoil / Context API), but for an agent graph.
- A node receives the current state, makes changes, and the **mutated state becomes the input to the next node**.
- State is defined with a schema; the transcript used **Zod** (TypeScript data-validation library) for type safety. (Python equivalent shown briefly in docs.)
- Updates can go through a **reducer** (like Redux). The built-in `messages` channel uses a reducer that **appends** each new message to an array, so the full conversation accumulates — but a node only needs the latest message.

> **Gotcha:** The instructor hit several breakages live because the **LangGraph docs are no longer well-maintained** (the company is "half-hearted" as users leave). Expect API drift if you use it.

## 6.4 Building a graph (TypeScript, the API actually shown)

The pieces used: `ChatOpenAI` (from LangChain's OpenAI package — instructor used **OpenAI**, not the docs' Anthropic example), `StateGraph`, `START`, `END`.

```ts
// 1. state (with messages reducer) + the LLM
const llm = new ChatOpenAI({ model: "..." });

// 2. a node: takes state, does work, returns state changes
const node1 = async (state) => {
  const response = await llm.invoke([...state.messages]); // spread = pass all msgs as context
  return { messages: response };
};

// 3. wire the workflow
const workflow = new StateGraph(State)
  .addNode("node1", node1)
  .addEdge(START, "node1")
  .addEdge("node1", END);

const graph = workflow.compile();
const result = await graph.invoke({ messages: [/* first human msg */] });
```

- A node is an **isolated environment** — put any logic inside it.
- `compile()` turns the workflow into a runnable graph; `invoke()` runs it from START to END.
- Multi-node = chain `addEdge("node1","node2")` etc. (basically a linked list of steps).

## 6.5 Conditional edges & multi-LLM orchestration

LangGraph's real value-add was **branching** and **orchestrating multiple LLMs**:

- **Conditional edge** — the LLM decides which node to go to next. Example: in RAG, if the user query is bad → route to a *rewrite* node; if good → go straight to *embed*.
- **Multi-LLM / LLM-as-a-judge** — e.g. OpenAI generates an answer, then Gemini *judges* it; if good → END, if bad → loop back and ask OpenAI to rewrite. This kind of orchestration was the main reason teams reached for LangGraph.
- Other features mentioned-but-deferred to the Agents SDK class: **parallelization**, **interruptions**, **time travel**, **memory**, and **human-in-the-loop** (a human approves risky steps, e.g. before a DB command in Cursor).

> **Common confusion:** "When does the judge loop stop?" — it's prompt-dependent; there's no universal rule. Some checks (2+2=5) can be automated; ambiguous ones need **human-in-the-loop**.

## 6.6 The message abstraction (HumanMessage / AIMessage / SystemMessage)

The original problem LangChain solved (2021–22): **every provider had its own prompting format/SDK** (OpenAI vs Gemini vs Anthropic). LangChain put a **wrapper** over each so you write generic messages and it translates the API call:

- **HumanMessage** — what the user types.
- **AIMessage** — what the assistant returns.
- **SystemMessage** — system instructions.

It also abstracted **tool calling** (our earlier "hacky" JSON-prompt approach was non-standard).

> **Key idea — why it's now obsolete:** OpenAI became the market leader, so everyone copied its API and converged on the **ChatML format** ([Lecture 02](./02-prompt-engineering.md)). Once all providers speak ChatML, you can call OpenAI / Gemini / Anthropic **directly** — no third-party wrapper needed. A wrapper that might break in future is a liability in a real codebase.

## 6.7 LangSmith — observability

The third LangChain product (after LangChain + LangGraph). It's **monitoring/observability**, like **Grafana** for your agent.

- Traces every node/tool: which ran, in what order, **time taken, token usage, cost, inputs/outputs**.
- Easy to wire up: install the package, set env vars (`OPENAI_API_KEY` + LangSmith personal access token); traces show up automatically.
- **Business model:** LangChain/LangGraph are open source (no revenue); **LangSmith is closed-source** — free tier, then paid past a usage threshold.

## 6.8 Why the whole stack is being abandoned

- LangGraph/LangChain/n8n were huge ~2021–2024. After **OpenAI Agents SDK launched (July 2025)**, companies migrated en masse. (Agents SDK is still officially **beta**, but adopted anyway.)
- Reason: OpenAI/Gemini/Anthropic have largely **maxed out the base-model game**, so they pivoted to the **agentic layer** — building tools, orchestration, multi-provider calls natively. Everything LangGraph did got copied into the SDKs, "and implemented better."
- From OpenAI's SDK you can now natively call Anthropic/Gemini and do multi-LLM orchestration — no third party.
- **Still useful in a few cases:** some companies keep LangGraph; and you can build drag-and-drop agent builders (e.g. with **React Flow** for the UI + LangGraph backend) to sell to non-coders.

> **Career note (enterprise reality):** Companies don't hit public LLM servers. They sign contracts to route all calls through **private/hosted** endpoints — e.g. **Azure** hosting GPT, or **Google One/Vertex** hosting Gemini — for data privacy and cost. CI/CD pipelines vet which packages you're allowed to use.

## Key takeaways
- **LangGraph = guardrails for agents:** define a **workflow graph** (nodes + edges) so the LLM follows your flow instead of having total freedom (train vs airplane).
- **Node** = isolated work step; **edge** = ordering; **START/END** = entry/exit markers; one shared **global state** flows through all nodes (Redux-style, often via a reducer that appends `messages`).
- LangChain's core win was **abstraction**: uniform HumanMessage/AIMessage/SystemMessage + tool calling across providers — made obsolete once everyone adopted **ChatML** and you can call providers directly.
- **Conditional edges + multi-LLM orchestration** (LLM-as-judge, retry loops, human-in-the-loop) were LangGraph's standout features.
- **LangSmith** = observability (Grafana-like): traces nodes, latency, tokens, cost; closed-source/paid.
- **Workflows are portable** — abstract into a function, return the compiled graph, share/publish it.
- **The stack is being dropped** for **OpenAI Agents SDK** (next class) — companies don't want a third-party dependency when providers now offer the same natively.
- Instructor's stack: **OpenAI API + LangChain (`ChatOpenAI`) + LangGraph (`StateGraph`) + Zod**, in **TypeScript** (Python equivalent exists).
