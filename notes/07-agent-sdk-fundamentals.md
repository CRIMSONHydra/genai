# Lecture 07 — Agent SDK: Fundamentals

> First of two classes on **OpenAI's Agents SDK** — the production framework for building agents. We've already hand-built agents (the "mini cursor") and touched LangGraph; now we see how the SDK abstracts all of that into a few lines. Core ideas: defining an `Agent`, attaching `tool()`s, multi-agent orchestration via **handoffs**, the two current bugs in handoffs and the **agent-as-tool** fix. Closes with the course assignment: a browser-use / autonomous-testing agent.

---

## 7.1 Why a framework — and why not just LangGraph

A bare LLM API call isn't useful: the model only knows its pretraining data and can't touch the live world. Tell ChatGPT "call this person" — it can't. We give the LLM **hands and legs** (tools) so it can actually *do* things, and that's what creates business value.

**Agent = LLM + tools + instructions.** We already built this from scratch in the cursor class; the SDK just packages it.

LangGraph's limitation: you, the developer, hand-draw the **workflow** and the system marches through it node by node. It's really a *directed graph / tree*, not a free graph — you **cannot freely hop** between nodes. If a step should be skipped (e.g. the user query is already well-formed, so no rewrite needed), you must hand-code a conditional edge. The control sits with the developer, not the agent.

> **Key idea:** Pre-GPT-3.x models weren't smart enough to self-route, so explicit workflows made sense (good for 2021–2023). Today's models *are* smart enough to decide which tool/agent to invoke — we want **autonomous** systems, so the framework hands routing control to the LLM.

Where it sits in production: modern support flows (Blinkit returns, Urban Company, ElevenLabs' agent teams) put an **AI layer** between user and human. The AI handles what it can and only escalates to a human when needed. See [Intro to AI Agents](./03-intro-to-ai-agents.md) and [LangChain & LangGraph](./06-langchain-langgraph.md).

## 7.2 Creating an agent

Stack used: **`@openai/agents`** + **`zod`**, coded in JavaScript (a Python SDK also exists; Google has its *Agent Development Kit*, Anthropic/Claude has its own Agent SDK).

An agent needs just a **name** + **instructions** (instructions = the old system prompt). No `messages` array, no model field, no `chat.completions.create` boilerplate — it's all abstracted.

```js
import 'dotenv/config';          // loads OPENAI_API_KEY from .env
import { Agent, run } from '@openai/agents';

const cookingAgent = new Agent({
  name: 'Cooking Agent',
  instructions: 'You are a cooking agent who helps the user.',
  model: 'gpt-4o',              // optional — abstracted, but configurable
});

const result = await run(cookingAgent, 'What should I cook?');
console.log(result.finalOutput);
```

- The env var **name must match the docs** (`OPENAI_API_KEY`) or it won't load.
- `model` and `modelSettings` (temperature, max input/output tokens) are optional overrides — defaults are abstracted away.
- `run(agent, query)` returns a rich object: `finalOutput`, `history`, `input`, `activeAgent`, guardrail results, interruptions, etc.

> **Why so short:** Everything we wrote by hand before (message roles, tool map, model call loop) still happens — the SDK just hides it. The earlier hand-built classes are what make this legible.

## 7.3 Tools

A tool is a plain function wrapped with `tool()`, declaring **name**, **description**, **parameters** (a `zod` schema), and an **execute** function.

```js
import { tool } from '@openai/agents';
import { z } from 'zod';

const getCurrentTime = tool({
  name: 'get_current_time',           // snake_case is the doc convention
  description: 'This tool gives the current time.',
  parameters: z.object({}),           // empty = no params
  execute: async () => new Date().toString(),
});

// attach to the agent:
const agent = new Agent({ name: '...', instructions: '...', tools: [getCurrentTime] });
```

- `description` + `parameters` are how the LLM decides *when* and *how* to call the tool — same role the system-prompt tool listing played in the hand-built version.
- The **LLM fills in the parameters itself** from the user query (e.g. a `z.object({ name: z.string() })` param gets populated by the model).
- **Zod** is a data-validation / type-safety library: validate request/response shapes before a DB call. (Aside: the instructor strongly pushed migrating JS → **TypeScript** for production — catches type errors at compile time, like Java; JS would only break at runtime in prod.)

**Worked example (the agentic loop, visible in `result.history`):** ask *"what should I cook based on the current time?"*
1. Without the tool, the agent just asks the user for the time (no real-time access).
2. With the tool attached, history shows: user message → **function/tool call** `get_current_time` → tool returns the time → LLM generates the final answer.

> **Gotcha / vocabulary:** a "function call" *is* a tool call. Multiple tools chain in one run — e.g. a hotel agent with `get_current_time` + `get_menu` calls both, then composes the answer.

## 7.4 Multi-agent orchestration & handoffs

Build **specialized, isolated agents** (one good at coding, one at web search, one at DB) rather than one generic agent — a specialist performs its task better.

**Handoff** = transferring the query/execution from one agent to another. The SDK *actually implements a graph* here (vs LangGraph's tree), so the network of agents is real. You need a **gateway/entry agent** to start routing — agents don't know about each other otherwise.

**Analogy — microservices gateway.** Like an API gateway routing `/auth`, `/orders`, `/payments` to the right microservice (not the load balancer — that just spreads load), a **gateway agent** routes each query to the right specialist by handoff. The LLM decides the route; you don't write the if/else.

```js
import { Agent } from '@openai/agents';

const gatewayAgent = Agent.create({   // .create() (not new) for handoff type-safety
  name: 'Gateway Agent',
  instructions: 'Route the user query to the right specialist agent.',
  handoffs: [cookingAgent, codingAgent],
});
```

**Bank-counter analogy:** LangGraph = you personally walk to counter 1, then 2, then 3 in fixed order. Agent SDK = you hand all your documents to an assistant who skips closed counters and goes straight to whichever counter is needed.

## 7.5 The two handoff bugs (and the fix)

The instructor flagged the SDK is **beta** (~9 months old at lecture time); two issues he hit:

1. **Gateway answers simple queries itself.** The gateway is also an LLM, so for an easy query it just responds instead of handing off. (He noted this one *has since been fixed* — explore the docs for the fix.)
2. **Control doesn't return to the gateway after a handoff.** Once a query is handed off to, say, the cooking agent and it runs its tools, output is returned **from that agent directly** — the execution context is *not* passed back to the gateway. So a **mixed query** ("tell me what to cook *and* give me Java code to add two numbers") only gets handled by whichever agent it landed on; you can't hop on to the second specialist.

> **Gotcha:** Like a normal function call, after a tool finishes, control returns to *its* caller — but the SDK doesn't bubble the agent execution context back up to the gateway, which is what breaks multi-step mixed queries.

**Quick fix — agent-as-tool.** Instead of a handoff, expose an agent *as a tool* to another agent. Now the orchestrating agent splits the query, handles part itself, and calls the other agent (with an LLM-chosen input) as a tool:

```js
const cookingAgentAsTool = cookingAgent.asTool({
  name: 'cooking_agent',
  description: 'This tool helps with cooking suggestions.',
});

const codingAgent = new Agent({
  name: 'Coding Agent',
  instructions: 'You are a smart coding expert who helps the user.',
  tools: [cookingAgentAsTool],   // another agent, used as a tool
});
```

This makes orchestration of mixed queries work today; OpenAI will likely fix native handoffs later.

## 7.6 Running agents: chat vs voice

Two ways to communicate with an agent, **same agent code** — only the runner differs:
- **Chat** — the `run()` / runner function (used all of this class). Next class: dig into how the runner is implemented in the SDK source.
- **Voice** — a separate function using **WebRTC** / real-time sockets, covered in a dedicated later class. See [Conversational & Voice Agents](./11-conversational-voice-ai.md).

## 7.7 Assignment — autonomous browser-use agent

Build a miniature **browser-use** agent: an autonomous web/UI tester (think "Selenium on steroids"). It echoes OpenAI's scrapped *Computer Use* / OpenClaw concept. A real startup doing this raised ~$43M (B2B testing — Capgemini-style manual/Selenium QA replaced by an agent).

**The agent loop** (mirror how a human works): **Plan → Act → Observe**, repeat until done.
- *Plan*: decide the action (e.g. cursor to x,y).
- *Act*: click / scroll / `goto(url)` / type.
- *Observe*: take a **screenshot**, compare to previous state to confirm the action worked. Loop.

Build it as tools the agent calls: `open_browser`, `goto_url`, `click`, `scroll`, `take_screenshot`. Use **Playwright** (preferred) or Puppeteer, importing **Chromium** (`page.click`, `page.goto`, etc.). Example task: *"go to scaler.com and find the HTML/CSS issues"* → opens browser, downloads HTML/CSS, a validation agent checks them.

> **Gotcha (hint from instructor):** the **screenshot** step is what breaks for most people — encode screenshots as **base64 images** to pass them into the tool. Spinning up a browser is compute-heavy, so run/demo it **locally**, no need to deploy.

## Key takeaways
- **Agent = LLM + tools + instructions.** The Agents SDK packages what we hand-built; `new Agent({name, instructions})` is the whole thing.
- Stack: **`@openai/agents` + `zod`**, JS/TS (instructor urges TypeScript for prod). `model`/`modelSettings` are optional overrides.
- **Tools** = `tool({name, description, parameters (zod), execute})`; the **LLM picks the tool and fills its params** from the query. A function call *is* a tool call.
- LangGraph = developer-drawn directed tree (no free hops); Agent SDK = real graph with the **LLM** choosing routes autonomously.
- **Handoff** transfers execution between specialized agents via a **gateway agent** (`Agent.create({ handoffs: [...] })`).
- Two beta bugs: gateway answers easy queries itself; **control doesn't return to the gateway after handoff**, breaking mixed queries.
- **Fix: `agent.asTool()`** — expose an agent as a tool so orchestration of mixed queries works now.
- One agent, two runners: **chat** (`run`) vs **voice** (WebRTC) — same agent code.
- Assignment: a **Playwright-based browser-use agent** on a **Plan → Act → Observe** loop; screenshots as base64.
