# Lecture 12 — Model Context Protocol (MCP) & Agent Communication

> An LLM only predicts the next token — it has a brain but no hands. **Tools** are its hands and legs. The problem: every provider (OpenAI, Gemini, Anthropic) invented its own tool format, so a tool written for one couldn't be reused by another. Anthropic's **MCP** is a *standard* for writing and calling tools, exactly like HTTP standardized client–server talk. This lecture builds a working MCP server in TypeScript and wires it to Cursor as the client. (Builds on the agent/tools work from earlier classes; see [Voice Agents](./11-conversational-voice-ai.md).)

---

## 12.1 Why tools, and why a standard was needed
- An LLM's transformer does one thing: **predict the next token**. It cannot send an email, buy a stock, or fetch live data on its own.
- **Tools** = functions you expose to the LLM so it can *act*. The LLM decides *which* tool to call and with *what* args; your code runs it. This is how modern Siri/Gemini "do" things.
- Earlier in the course we passed tools several ways: raw JSON dumped into the **system prompt**, then the **OpenAI Agents SDK** `tools` array. Gemini, Claude, etc. each had their own format.
- **The pain:** a tool written for OpenAI's SDK could not be understood by Gemini or Claude. N providers × N tool formats = no interoperability.
- **Anthropic launched MCP** (Model Context Protocol) as the single standard: write a tool once in the MCP format, and *any* MCP-aware LLM can call it.

> **Key idea:** MCP is to AI tools what HTTP is to networking — a shared protocol so everyone stops reinventing the wiring.

> **Gotcha (instructor flagged repeatedly):** MCP is changing fast. He taught **v1**; **v2 ships ~28 July** with breaking changes (notably stateful → stateless). Hype is also cooling — lots of servers, few real business use cases, plus token-cost/hallucination issues.

## 12.2 The HTTP analogy (why a protocol helps)
- Raw transport is **TCP** (reliable, 3-way handshake to open, 4-way to close) or **UDP** (fire-and-forget, unreliable).
- If every site (X.com, LinkedIn) defined its own TCP message shape, you'd need custom code per service. Chaos.
- **HTTP** is a *wrapper over TCP* with agreed rules: headers (e.g. `Content-Type: application/json`), a body, status codes (200/400/500), and verbs (GET/POST/PUT/DELETE). Because everyone follows it, you can talk to any server the same way (REST).
- The **network layer doesn't care** about headers/status codes — that's the **application layer**'s job. HTTP adds *reliability and predictability*, not raw capability.
- **MCP plays the same role for tools:** before ~2025 AI tooling was like "raw TCP" (everyone's own rules); MCP says *create tools in this format, call tools in this format*.

> **Model · Context · Protocol:** the LLM (**model**) is frozen at training time, so you feed it fresh **context**; the **protocol** is the agreed set of rules for doing that.

## 12.3 Express as the abstraction (mental model)
- Nobody writes raw HTTP parsing by hand — you'd parse headers/body/status yourself. Instead you use **Express**, an abstraction layer over Node's HTTP server.
- `app.get('/users', (req, res) => { ... })` + `app.listen(3000)` — `listen` **opens a TCP port** on localhost and waits for connections; Express figures out the verb/status/body for you.
- **MCP is also "hard to write raw,"** so you use an SDK (the abstraction) instead of speaking the protocol directly — just like Express over HTTP, or an **ODM/ORM** (e.g. Mongoose, JDBC) sitting between your server and the database.

## 12.4 MCP architecture: client, host, server
- **MCP client** = the app you interact with: **Cursor**, the **Claude desktop app**, **Codex**, or an Agents-SDK app. Anything that supports MCP.
- **MCP server** = where your tools live (local or remote). Tons exist open-source — e.g. Playwright ships its own MCP server.
- **MCP host** = the glue *inside the client* that actually talks to the server.
- Flow: **client → (host) → server**. The client never talks to the server directly; the **host** mediates the communication.

```
[ Cursor / Claude app ]      [ your MCP server ]
   client  ──►  host  ──────────►  tools (add, buyStock, ...)
```

> **Stateful → stateless (the big v2 change, ~18–28 July):** v1 servers are **stateful** — you must persist session state somewhere (DB, Redis, in-memory hashmap), which makes scaling hard. v2 goes **stateless** (verify each request by a token, like JWT vs. server-side sessions), which scales far better. Same lesson as HLD: stateless servers scale; stateful ones don't.

## 12.5 Transport layer: STDIO vs HTTP+SSE
- An MCP server, like an Express app, needs a **transport** to receive requests.
- **v1 had two transports:** `STDIO` (standard input/output) and `HTTP + Server-Sent Events (SSE)`.
- **For local servers, use STDIO.** Same idea as C/C++ `#include <stdio.h>` or Java's `BufferedReader`: the terminal blocks, reads input (e.g. `a=11`, then `b=12`), runs your function, prints output. The terminal stream *is* the transport channel.
- After v2, SSE/stateful transports get deprecated — you'll talk to plain stateless HTTP servers.

## 12.6 Building an MCP server (TypeScript, v1)
Install the SDK: `npm i @modelcontextprotocol/sdk`. A server = a named object + **registered tools** + a transport you `connect` to.

```ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";

const server = new McpServer({ name: "scaler-server", version: "1.0.0" });

server.registerTool("add",
  {
    title: "Add two numbers",
    description: "Accepts two numbers and returns their sum",
    inputSchema: { a: z.number().describe("first"), b: z.number().describe("second") },
  },
  async ({ a, b }) => ({
    content: [{ type: "text", text: JSON.stringify(a + b) }],   // protocol-mandated shape
  })
);

const transport = new StdioServerTransport();
await server.connect(transport);   // like app.listen(...) in Express
```

- **`registerTool`** mirrors the Agents-SDK tool shape: `title`, `description`, **`inputSchema`** (validated with **Zod**), optional output schema/annotations, and a **callback** that holds the business logic (any DB call, API hit, etc. can go here).
- **Return shape is fixed by the protocol:** a `content` array of typed items — `type: "text" | "image" | "audio" | "resource" | "resource_link"`.

> **Real use cases:** "buy this stock" on a trading platform, or control a smart **Philips bulb / fan** by voice — wrap the device API as MCP tools, point a voice agent at the server, and speak commands. (Demo tool was just `add` to keep it simple.)

## 12.7 Wiring it to Cursor (the client)
- In Cursor's **MCP settings**, register the server as JSON: a name, a `command`, and `args` pointing at your server file.

```json
{ "mcpServers": {
    "scaler-server": { "command": "node", "args": ["/abs/path/server.js"] }
}}
```

- Use `pwd` to get the absolute path to the server file for `args`.
- Cursor's MCP panel then lists the discovered tool (`add`, with typed `a`/`b` inputs — TypeScript gives the type safety).
- Prompt the chat: *"give me the addition of 100 and 500 using the MCP server."* The host discovers `scaler-server`, calls `add(100, 500)`, and returns **600**. Any model that supports MCP can do this — that's the whole point of the standard.

## 12.8 Why the hype is cooling
- **Server glut:** far more people *building* MCP servers than *using* them; many are "feel-good," no real business case.
- **Token cost:** dumping every available tool into context on each request burns tokens — emerging fix is **RAG over the tool list** (surface only the relevant tools, not all of them). See [RAG 1](./04-rag-1-intro.md).
- **Hallucinations** show up once servers get non-trivial.
- **Breaking changes:** v1 → v2 (~28 July) forces migration; stateful transports/SSE deprecated.

## Key takeaways
- LLMs only predict tokens; **tools give them hands**. MCP standardizes how tools are written *and* called so any LLM can use them.
- Mental model: **MCP : tools :: HTTP : TCP** — a protocol/wrapper that adds predictability, not raw power. You use an SDK over it like **Express over HTTP**.
- Architecture is **client → host → server**; the host (inside Cursor/Claude/Codex) mediates, clients never hit servers directly.
- **Transport:** STDIO for local servers (v1); HTTP+SSE the other v1 option, both being superseded.
- Build a server with `@modelcontextprotocol/sdk`: `new McpServer(...)`, **`registerTool`** (Zod `inputSchema`, fixed `content` return), then `server.connect(transport)`.
- **v2 (~28 July)** moves stateful → **stateless** for scalability; expect breaking changes — migrate then.
- Stack as taught: **OpenAI Agents SDK** for agents, **Anthropic's MCP** standard, TypeScript SDK, **Cursor** as the MCP client.
- Hype is fading: server glut, token cost (mitigated by RAG over tools), and few production use cases.
