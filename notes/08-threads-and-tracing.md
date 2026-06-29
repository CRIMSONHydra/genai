# Lecture 08 — Threads & Tracing in the Agent SDK

> Production hardening for agents built on the **OpenAI Agents SDK** (TypeScript). Having built tools and a `run()` loop in the previous SDK class, this lecture adds the four things a real deployment needs: **conversation memory (threads)**, **safety filters (guardrails)**, **human approval (human-in-the-loop)**, and **observability (tracing)**. It also opens the SDK source to show the agent loop is the same `while(true)` we hand-built earlier. Sits between the Agent SDK intro and the upcoming Memory and MCP lectures.

---

## 8.1 The agent loop is just a `while` loop
You already built this by hand in the early Kursor/agent class: a `while(true)` that, each turn, inspects the model's output and either makes an **LLM call**, executes a **tool call**, performs a **handoff**, or — if there's a final output — **terminates**.

The Agents SDK does exactly the same thing internally. `run(agent, query)` drives an infinite loop that branches on tool call / handoff / final output, plus a **max-turns** guard (default ~10) that throws `MaxTurnsExceeded` so a stuck agent can't burn tokens forever.

- The SDK is an open monorepo (`packages/agents`, `src/` with `agent`, `tool`, `run`). The OpenAI team started it; Anthropic and Google now ship their own equivalents (e.g. Google's ADK).
- Only Meta (and Chinese labs) open-source actual model weights; OpenAI/Anthropic/Google expose APIs, not models.

> **Key idea:** an "agent" = LLM + tools + instructions. The SDK abstracts the loop, but it's the same control flow you wrote yourself.

## 8.2 Two multi-agent patterns: handoff vs manager
Real systems use specialized agents, not one generic agent. Two ways to wire them:

- **Handoff pattern** — a gateway/router agent receives the query and *transfers* it to the specialist (agent 1 → agent 3). Like calling support: "for refunds I'll transfer you." The call leaves the first agent. Analogous to a load balancer routing to the right server.
- **Manager pattern** — one agent stays in control and calls another *as a tool* (`agent.asTool(...)`). The sales agent (manager) invokes the refund agent, gets the result back, and replies to you itself. Control never leaves the manager.

> **Gotcha — handoffs silently don't fire.** A gateway agent is itself an LLM, so for simple queries ("add two numbers in JS") it may just answer instead of handing off, because it doesn't know what "handoff" *means*. Fix: prompt it. OpenAI ships a **recommended handoff prompt prefix** (`RECOMMENDED_PROMPT_PREFIX` in `src/extensions/handoff_prompt`) — import it and prepend it to your instructions instead of rewriting that boilerplate every time.

> **Interview tip:** that prefix is **few-shot** prompting (gives the agent role + examples + how to act), not zero-shot. There is currently no official way to auto-return control to the gateway after a handoff completes — the instructor's quick fix was using the LLM-as-a-tool (manager) pattern instead.

## 8.3 Threads — giving an agent memory
Within a single `run()` execution the agent is **stateful**: across its tool calls and handoffs it remembers everything until the run completes. But once the run returns, that state is gone — call `chat("my name is Harsh")` then `chat("what is my name?")` and it cannot answer. Each `run()` is just an independent API call.

A **thread** is one conversation session (exactly like a chat in ChatGPT/Claude). You make the agent remember by **passing the prior history back** on each call — the same message-history trick from the early classes, and the same idea as **LangChain/LangGraph checkpointing** ([RAG / LangChain notes](./04-rag-1-intro.md)).

```js
const db = [];                       // any store: array, Redis (fast), Postgres (durable)
async function chat(query) {
  db.push({ role: "user", content: query });   // append the new turn
  const result = await run(mathAgent, db);      // pass the WHOLE history
  console.log(result.finalOutput);
  db = result.history;                          // result.history = full updated transcript
}
```

- `result.history` holds the complete message history of that run; persist it as the thread.
- Store it anywhere — an array for demos, **Redis** for fast retrieval, **Postgres** for large/durable history.
- ChatGPT/Claude do the same: each chat tab is a thread whose history lives in a DB and is replayed to the model.

> **Gotcha — sequential vs concurrent.** Two `chat()` calls fire as concurrent promises; the cheaper/faster one can finish first and corrupt order. `await` each call so turn 1 completes before turn 2. This whole replay-the-history approach is the **bottleneck** that motivates the next lecture on Memory.

## 8.4 Guardrails — validating input and output
**Guardrail = LLM-as-a-judge** sitting before/after the agent to decide whether a query (or response) is safe to act on. Motivating horror story: an intern (or disgruntled engineer) types "delete all customer data" to an agent that owns a Postgres tool — the LLM happily generates the `DELETE`, the tool runs it, data gone. Reliability is the metric that wins or loses users.

Two types:
- **Input guardrail** — runs *before* the agent on the user's input.
- **Output guardrail** — runs *after*, checking the model's response *before* any critical action executes. Needed because input filters can be bypassed by **prompt injection** (the LLM analogue of SQL injection — e.g. "how do I *accidentally not* make a bomb"). Google strips AI Overviews for queries prefixed "disregard…" for the same reason.

In the SDK a guardrail is an object with a check function returning a `tripwireTriggered` flag — `true` means validation failed and the run **trips** (throws), like an MCB cutting power on a voltage spike.

```js
const mathInputGuard = {
  name: "math_input_guard",
  async execute(input) {
    // run a small/nano model as judge; force structured output
    const r = await run(guardrailAgent, input);      // agent w/ outputType {isMathQuery: boolean, reasoning: string}
    return {
      tripwireTriggered: !r.finalOutput.isMathQuery,  // not math -> trip
      outputInfo: r.finalOutput.reasoning,
    };
  },
};
const mathAgent = new Agent({ /* ... */ inputGuardrails: [mathInputGuard] });
```

- Use a **structured output type** (a Zod-style object, e.g. `{ isMathQuery: boolean, reasoning }`) so the judge's verdict is machine-checkable — same JSON-format trick as the first agent class.
- Industry tool the instructor used in production: **guardrails.ai** (B2B, self-hosted on the customer's AWS). Its hub has ready-made guardrails:
  - **detect PII** (input) — block employees from submitting personal data (emails, phone numbers).
  - **competitor check** (output) — stop a Samsung chatbot from badmouthing Apple (legal risk); passes "apple the fruit", trips "Apple the company".
- **Quality depends on the prompt.** A weak judge let "code to add two numbers in Java" through as "basically math." Tighten with **few-shot** examples and explicit rules.
- You can attach **many guardrails**; set the SDK's `runParallel`/parallel flag to run them concurrently instead of sequentially so latency doesn't stack up. Any one tripping throws.

## 8.5 Human-in-the-loop
For dangerous tool calls, require explicit human approval before execution — exactly what Cursor does when an agent wants to run a DB query or touch your filesystem ("execute this or not?"). Before running a tool like `rm -rf /`, the agent pauses and asks for confirmation. Covered in depth later with the voice-agent build; here it's just flagged as a must-have for the web-automation project.

## 8.6 Tracing — observability
The SDK copies **LangSmith**-style tracing: every run is logged automatically. View it on the provider dashboard — `platform.openai.com` → **Traces** (equivalents exist for Gemini and Anthropic).

For each run you see the full execution tree and timings: e.g. the math agent took ~2,542 ms; before the LLM call the **input guardrail** fired, which itself invoked a small/nano model to judge the query. You can inspect every input, output, the instructions used, and the assistant's reply per step.

> **Why it matters:** in production you can't debug agents blind. Tracing shows where latency goes (often a US-hosted API round-trip) and exactly which guardrail/handoff/tool ran.

## Key takeaways
- `run()` is a `while(true)` loop over LLM call / tool call / handoff / final output, capped by a **max-turns** guard. Same loop you hand-built.
- **Handoff** = transfer control to a specialist; **Manager** = call another agent `asTool` and keep control. Add the SDK's **recommended handoff prompt prefix** or handoffs may not fire.
- Agents are **stateful within a run, stateless across runs**. A **thread** = a conversation; give memory by replaying `result.history` on each call (store in array/Redis/Postgres). This is the bottleneck the Memory lecture solves.
- **Guardrails = LLM-as-a-judge**, input + output, returning a `tripwire` that throws on failure. Use structured output, few-shot prompts, parallel execution; tools like guardrails.ai give detect-PII and competitor-check off the shelf.
- Guard against **prompt injection** — the LLM analogue of SQL injection; input filters alone are bypassable, so output guardrails are essential.
- **Human-in-the-loop** gates dangerous tool calls (Cursor-style approval).
- **Tracing** (LangSmith-style, on the provider dashboard) logs every run's steps, timings, inputs, and outputs for production debugging.
