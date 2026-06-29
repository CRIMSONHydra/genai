# Lecture 03 — Introduction to AI Agents

> Builds the first real agent from scratch: an LLM that doesn't just talk but *acts*, by calling tools. Extends the chain-of-thought loop from [Prompt Engineering](./02-prompt-engineering.md) with a `tool` step, so the model can fetch live data and run commands on your machine. This is the hand-rolled version of what [MCP](./12-mcp-agent-communication.md) and the [Agent SDK](./07-agent-sdk-fundamentals.md) will later make plug-and-play.

---

## 3.1 The core problem: LLMs can't act
An LLM is frozen at training time and lives on the OpenAI server with **no internet, no filesystem, no access to your code**. So it fails at anything needing *live* or *external* state.

Worked motivation — "what's the weather in Delhi?":
- **Bad idea 1:** retrain the model daily with fresh data. Not feasible.
- **Bad idea 2:** pre-fetch weather for *all* cities and stuff it in the system prompt. Wastes tokens — you pay per token in/out, and the user only asked for Delhi.
- **Right idea:** fetch *only* the context that's needed, *when* it's needed, via a function call. That function is a **tool**.

> **Key idea:** the LLM is a brain that thinks and decides. It has no hands. *You* (the developer) are the hands — you run the actual function and feed the result back.

## 3.2 A tool is just a function
A tool is an ordinary function you write in your own code. First example fetches live weather via a free API using Axios:

```js
async function getWeatherCity(city) {
  const url = `https://wttr.in/${city}?format=...`;
  const { data } = await axios.get(url, { responseType: "text" });
  return `The weather of ${city} is ${data}`;
}
```

The OpenAI server can *decide* to call this, but **cannot execute it** — it has no access to your local machine. The model only emits intent ("call `getWeatherCity` with `Delhi`"); your code does the running.

> **Common confusion:** "does OpenAI spin up a VM to call my function?" No. Your chat app calls your function locally; the model never touches your machine.

## 3.3 Extending the chain-of-thought loop with a `tool` step
Reuse the CoT format from the prompt-engineering class, but swap the `evaluate` step for a `tool` step. Each LLM reply is a JSON object with a `step`:

- `start` — restate what the user wants
- `think` — reason, e.g. "do I have a tool for live weather?"
- `tool` — emit `{ step, tool_name, tool_args }` to request a call
- `observe` — the tool's returned result (filled in by the developer, not the model)
- `output` — final answer to the user

Roles in the message list: **system** (system prompt), **user** (the question), **assistant** (model replies), **developer** (used to inject tool results / perform actions in the app).

> **Gotcha:** the model writes the `tool` step; the *developer* writes the `observe` step after actually running the tool, then pushes it back into the message history and re-calls the LLM.

## 3.4 The tool-calling loop (how it actually runs)
Keep a `toolMap` registering each available tool by name, and describe each tool in the system prompt so the model knows it exists and what args it takes.

```js
const toolMap = { getWeatherCity, getGithubInfo, executeCommand };

if (step.step === "tool") {
  if (!toolMap[step.tool_name]) {
    messages.push({ role: "developer",
      content: JSON.stringify({ step: "observe", content: "tool not available" }) });
  } else {
    const data = await toolMap[step.tool_name](step.tool_args);
    messages.push({ role: "developer",
      content: JSON.stringify({ step: "observe", content: data }) });
  }
}
```

The loop: model emits a step → if it's a `tool` step, developer runs it and pushes an `observe` result → loop until an `output` step appears. For "weather of Delhi, Bangalore and Mumbai + average," the model fires one tool call *per city*, then reasons over the results — a genuine multi-step agent run.

> **Gotcha:** forgetting `await` on the tool call returns an empty/undefined observation. A typo in the city name ("Bengaluru" misspelled) made the API return junk — tool reliability matters as much as the prompt.

## 3.5 Two more tools: GitHub lookup and shell commands
**GitHub info** — hit the public API `api.github.com/users/<name>` and return just the fields you want (`login`, `name`, `blog`, `public_repos`) to avoid token bloat.

**Execute shell command** — the powerful one. Uses Node's `child_process.exec`, wrapped in a Promise:

```js
async function executeCommand(command) {
  return new Promise((resolve, reject) => {
    exec(command, (error, data) => error ? reject(error) : resolve(data));
  });
}
```

With this one generic tool + a good system prompt, the agent built a full to-do app: it ran `mkdir`, created `index.html`, wrote the HTML/CSS/JS, all unattended. **This is exactly how Cursor / Windsurf / Codex CLI work.** The only difference: production tools split this into many *micro* tools (one to make a dir, one to write code, one to run a file) instead of a single catch-all `exec`.

## 3.6 Safety: don't let the agent nuke your machine
A raw `exec` tool will happily run `rm -rf` if the model decides to — the origin of last year's "the AI deleted my repo / OS" horror stories. Mitigations the instructor flagged:
- A **safety layer** that checks whether a requested tool/command is in a safe range before executing.
- An **evaluate step**: before running a risky action, make an LLM call to a *different* model (e.g. Gemini / Claude) asking "is this command safe to run?" — same idea as **LLM-as-a-judge** from the prompt class.

> **Trade-off:** adding evaluation lowers speed but raises accuracy/safety. Speed can be recovered later via caching of recurring tool decisions.

## 3.7 Where this fits — what agents really are
- **Perplexity** has no LLM of its own — it's an *agentic platform*: open-source models, fine-tuned, wired to micro-task tools (e.g. fetch-weather) it calls behind the scenes.
- An agent = **LLM brain (decides + reasons) + a set of tools (hands & legs)**. Generalizes far beyond coding: e.g. a robot with `moveLeftHand()` / `moveRightHand()` tools and an LLM choosing which to invoke step by step.
- More tools → more capability, but also more **hallucination** risk about *which* tool to call — hence the evaluate/safety steps.

> **Interview tip:** "agent" isn't a model feature — it's the loop: model proposes an action, your code executes it, result feeds back, repeat until done.

## Key takeaways
- LLMs can think and decide but **cannot act** — no internet, no filesystem. Tools bridge that gap.
- A **tool is just a function**; the model only emits the *intent* to call it, the **developer executes** it and returns the result.
- The agent loop extends chain-of-thought with `tool` + `observe` steps over `system`/`user`/`assistant`/`developer` roles.
- Register tools in a `toolMap` and describe each in the system prompt so the model knows what's available.
- Fetch only the context needed, when needed — pre-loading everything wastes tokens.
- A generic `exec` tool reproduces Cursor/Windsurf in miniature; production splits work into many micro-tools.
- Guard destructive tools with a safety layer or an LLM-as-judge evaluate step (accuracy up, speed down).
- All of this is hand-rolled here; [MCP](./12-mcp-agent-communication.md) and the [Agent SDK](./07-agent-sdk-fundamentals.md) collapse it to a few lines later.
