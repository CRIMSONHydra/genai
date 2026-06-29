# Lecture 02 — Prompt Engineering

> The course pivots from *understanding* LLMs (lecture 01: next-token prediction, embeddings) to *building* with them. We stop caring how the model works internally and start treating it as an API: send a well-structured prompt, get a useful response. This is the foundation lecture — the instructor says ~30-40% of all later app work is just writing good prompts and tools. We cover the OpenAI Chat Completions API, the `messages` / `role` format that became the industry standard, statelessness, system prompts, and the five core prompting techniques.

---

## 2.1 GIGO and why prompts matter

LLMs follow **GIGO** — *Garbage In, Garbage Out*. The model only predicts the next token from your input tokens. Bad input → bad output. So the entire job of "prompt engineering" is to feed good input so you get good output.

You are billed on tokens, so the prompt is both the quality lever *and* the cost lever.

> **Key idea:** The model is fixed. The only thing in your control is the input you send — so that's where all the engineering effort goes.

## 2.2 Prompt styles (and the one that won)

A prompt isn't just a raw string — it's sent in a structured *format*. Different model families were trained on different formats:

| Style | Used by | Shape |
|---|---|---|
| Alpaca | open-source models (Llama, Gemma when self-hosted) | `### Instruction / ### Input / ### Response` |
| Instruction (`[INST]…[/INST]`) | Meta / Llama | HTML-tag-like instruction blocks |
| FLAN-T5 | Google internal | `Question / Input / Answer` |
| **ChatML (OpenAI)** | **industry standard** | `messages` array of `{role, content}` |

We use **ChatML** throughout the course. It's a `messages` list where each item has a **role** and **content**:

```js
messages: [
  { role: "system",    content: "..." },  // instructions / persona
  { role: "user",      content: "..." },  // the human's prompt
  { role: "assistant", content: "..." },  // model's reply (also used to feed history)
  // "developer" role also exists
]
```

> **Why ChatML won:** OpenAI dominates the market, so everyone adopted its format. Gemini, Anthropic, and DeepSeek all ship an **OpenAI-compatible** endpoint — you keep the same code and just swap the `baseURL` (and key). DeepSeek copying this format triggered an OpenAI lawsuit; once Google and Anthropic also adopted it, the issue closed. (See [Intro to GenAI](./01-intro-to-genai.md) for tokens/embeddings.)

## 2.3 Calling the API

The instructor used Node.js with the `openai` package and `dotenv`. Minimal call:

```js
import "dotenv/config";
import OpenAI from "openai";

const client = new OpenAI();           // reads OPENAI_API_KEY from env
const res = await client.chat.completions.create({
  model: "gpt-4.1-mini",
  messages: [{ role: "user", content: "Hey, how are you?" }],
});
console.log(res.choices[0].message.content);
```

- The reply lives at `response.choices[0].message` — an `{ role: "assistant", content }` object. (`choices` is an array because older models could return multiple completions.)
- To target Gemini/Anthropic/DeepSeek instead, keep this code and just override `baseURL` — it acts like an adapter.

> **Gotcha:** The dashboard shows token usage and credits *per provider*. OpenAI only bills for OpenAI calls; if you route to Anthropic, billing shows on Anthropic's console.

## 2.4 Statelessness and conversation memory

Every API request is **stateless** — the model has zero memory of previous calls. Ask "my name is Harsh", then ask "what is my name?" in a fresh call and it can't answer.

To give it memory, **append the assistant's replies back into the `messages` array** and resend the whole history each turn. This is exactly what ChatGPT does behind the scenes — every new message resends the accumulated conversation.

```js
messages.push(res.choices[0].message);          // remember what the model said
messages.push({ role: "user", content: "..." }); // then ask the next thing
```

- Resent history is billed as **cached tokens** — much cheaper than fresh input tokens (often near-negligible). Three token types: **input**, **output**, **cached**.
- Long conversations grow cost; later you'll use **rolling summaries** / memory to compress (covered in the RAG / memory lectures — see [RAG 1](./04-rag-1-intro.md)).

> **Common confusion:** ChatGPT "remembering" your earlier message isn't server-side state — the client just keeps resending the transcript.

## 2.5 System prompts

The **system prompt** is the first message in the array and steers the whole conversation — it acts like a project manager telling the model what it may and may not do.

Example: `"You are an AI assistant who is an expert in JavaScript. Only answer JavaScript questions; refuse everything else."` Now the model declines off-topic requests.

- It must come **first** in `messages`.
- Putting the same instruction in a `user` message only works for a short window — it leaks/decays as the chat grows. A real system prompt persists.
- ~30-40% of app behavior is shaped here. *Writing system prompts is what "prompt engineering" actually means.*

## 2.6 The five prompting techniques

**1. Zero-shot** — Give the task with **no examples**; rely entirely on the model's training. Simplest, lowest accuracy.

**2. Few-shot** — Embed several **examples** (input→ideal output) in the prompt, including bad-case examples. Boosts accuracy ~10%. For the assignment the instructor wants 100-150 examples. Tradeoff: longer input tokens = higher cost.

**3. Chain-of-Thought (CoT)** — Force the model to reason in **explicit steps** before answering, like showing your work on a board exam. Implemented with a system prompt that defines an output schema and rules:

```text
Rules: (1) always respond in JSON,
       (2) one step at a time, wait for the next,
       (3) do multiple thinking steps before output.
Output: { "step": "start" | "think" | "output", "content": "..." }
```

Then loop: send messages, parse the JSON reply, print based on `step`, push the assistant reply back, repeat until `step === "output"`.

```js
while (true) {
  const r = await client.chat.completions.create({ model, messages });
  const parsed = JSON.parse(r.choices[0].message.content);
  messages.push({ role: "assistant", content: JSON.stringify(parsed) });
  if (parsed.step === "output") { console.log(parsed.content); break; }
}
```

> **Key idea:** The "thinking" toggle in ChatGPT is *not* magic — it's a system prompt making the model reason step-by-step (and self-check) before replying.

**4. LLM-as-a-Judge** — Add an `evaluate` step: a second LLM scores the first LLM's output/step. If good, continue; if bad, retry that step. Because every provider speaks the OpenAI format, you can **orchestrate across models** — e.g. GPT does the thinking step, Gemini/Claude/DeepSeek evaluates it. Used in tools like Replit's agent.

**5. Self-consistency** — Send the same query to **multiple models** (GPT + Gemini), generate several outputs, then have a judge LLM (or the user) pick the best. This is why ChatGPT sometimes shows two responses to rate.

> **Bonus — Persona prompting (assignment):** Replicate a real person's teaching/answering style via the system prompt, fed with context scraped from their LinkedIn/Twitter/YouTube. The assignment: build a persona chatbot of named instructors, deployed front+back end, backend written by hand.

## Key takeaways
- LLMs obey GIGO; the prompt is your only control surface and your main cost driver.
- **ChatML** (`messages` of `{role, content}`) is the industry standard; Gemini/Anthropic/DeepSeek expose OpenAI-compatible endpoints, so you swap `baseURL`, not code.
- API calls are **stateless** — resend the full message history (billed cheaply as cached tokens) to fake memory.
- The **system prompt** comes first and governs ~30-40% of app behavior; a user-message "system prompt" only works briefly.
- Five techniques: **zero-shot** (no examples), **few-shot** (examples, +~10% accuracy), **chain-of-thought** (explicit reasoning steps), **LLM-as-judge** (one model evaluates another), **self-consistency** (many models + a judge).
- CoT/judge "magic" is just a structured system prompt plus a loop that parses and re-feeds JSON steps.
