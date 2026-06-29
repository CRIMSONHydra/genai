# Lecture 11 — Conversational & Voice-Based AI Agents

> How to build voice agents. We start from first principles — the pre-2024 STT → LLM → TTS pipeline and its system design — then move to today's speech-to-speech models exposed via the OpenAI Agents SDK (`RealtimeAgent` + `RealtimeSession`). Key infra ideas: WebRTC is hard to scale (OpenAI offloads it to LiveKit), and the API key must never reach the browser (use ephemeral tokens). Builds directly on the text-agent work from the [Agents SDK lecture](./07-agent-sdk-fundamentals.md).

---

## 11.1 Why voice-to-voice is hard
- A transformer just predicts the **next token**. Text→text is easy (fixed vocabulary/dictionary); text→image and image→image are also tractable.
- **Voice→voice is the hard case.** Sound is a *wave*; every person's pitch, modulation, and loudness differ, so a model mapping audio-in to audio-out is expensive and tricky to train. This is why **ElevenLabs** (voice cloning, voice agents) can charge a lot.
- Real, true voice-to-voice models do **not** transcribe to text internally — they generate output tokens directly from the input audio.

> **Key idea:** A *true* speech-to-speech model skips text entirely. The pipeline in 11.2 only *simulates* this by stitching text models together.

## 11.2 The classic pipeline (pre-2024, no voice-to-voice model)
Before speech-to-speech models existed, you faked it by chaining three stages:

```
user voice → [STT] → text → [LLM text→text] → text → [TTS] → mp3 → play on client
```

- **STT (speech-to-text):** transcribe audio to text. Tool used in production: **AssemblyAI**. (You can also use raw browser JS — see 11.3.)
- **LLM (text→text):** the part you already know — `client.chat.completions.create`, ChatML format, tools, handoffs, agent-as-tool (all from the [Agents SDK lecture](./07-agent-sdk-fundamentals.md)).
- **TTS (text-to-speech):** convert the reply back to audio. Demoed with **openai.fm** (voices like Nova/Alloy/Ash). Output is an **mp3** played on the client.

> **Real-world example:** Call Urban Company / Swiggy / Blinkit support today and the **first responder is a voice agent**, not a human. The AI agent decides whether to resolve the ticket itself or hand off to a human.

## 11.3 Browser-native STT with the Web Speech API
You don't always need a hosted STT model — the browser ships one.
- `SpeechRecognition` (a.k.a. speech synthesizer in the lecture) is a **browser-only** API (not in Node.js); the JS/HTML/CSS layer is a wrapper over C++.
- It live-transcribes whatever you speak — the same mechanism behind **Zoom / Google Meet captions**.
- Pattern: **batch** — wait until the user stops speaking (utterance complete), *then* fire the backend request.

> **Gotcha:** Web Speech API runs in the browser only. Polished products (e.g. mock-interview voices) still use ElevenLabs for the actual voice generation, not this raw API.

## 11.4 System design of the old pipeline (Docker-per-request)
How this ran in production circa 2023:
- **Client** (browser / mobile / watch) sends the captured audio to a **server**.
- The server is essentially a dispatcher (not a load balancer): for each request it **spins up a Docker container** that runs the full STT → LLM → TTS process, returns an **mp3**, then the container is **killed**.
- Hosted on a big **EC2** machine doing this "docs-in process" manually (external managed tools were too costly).
- **Never handle large files on the server** — same lesson as file uploads (see 11.6).

> **Why containers per request:** isolation + clean teardown. Cost: spin-up latency (~10–20s depending on the machine).

## 11.5 The modern way: speech-to-speech + Agents SDK
- The **OpenAI Agents SDK** (launched ~March 2025; TS + Python) lets you skip the manual pipeline and use a **speech-to-speech model** directly.
- Architecture flips: the **client talks directly to the OpenAI server** over a persistent connection — your backend is no longer in the audio path.
- Connection type is **WebRTC** (think WebSockets, but harder). **Scaling WebRTC is very hard** — stateful connections at scale break the usual HLD/LLD caching tricks.
- **OpenAI doesn't run that WebRTC infra itself — it uses LiveKit** internally. LiveKit is built on top of WebRTC and owns the scalability/reliability problem. (Anthropic Claude and Google's kit have equivalent setups.)

```ts
// agents/agent.ts
import { RealtimeAgent, RealtimeSession } from "@openai/agents/realtime";

const salesAgent = new RealtimeAgent({
  name: "sales-agent",
  instructions: "You are a helpful sales agent...",
  // tools, handoffs, input/output guardrails — same API as text agents
});

export const session = new RealtimeSession(salesAgent, {
  model: "gpt-realtime",   // capable but pricey; charges per minute of speech
});
```

> **Key distinction:** A **RealtimeAgent** is just the agent definition; a **RealtimeSession** is the live, stateful connection. Text agents were stateless/sessionless — voice agents require a session.

## 11.6 The ephemeral-token problem (don't leak your API key)
The client now talks straight to OpenAI, so it needs credentials — but you **must not** ship the real API key to the browser (anyone could exhaust your credits).

**Analogy — S3 file uploads (remote proxy / pre-signed pattern):** to upload a profile picture you don't stream the file through your server (it would choke). Instead the server hands the client a **temporary key** and the client uploads **directly to the data store (S3 / Cloudinary)**. Same idea here.

Flow:
```
client → your server (holds OPENAI_API_KEY secret)
       ← ephemeral token (short-lived, session-scoped)
client → OpenAI server  (authenticates with ephemeral token, NOT the real key)
```
- The temporary credential is called an **ephemeral token / ephemeral key** (`client_secret`). It is **short-lived and session-bound** — copy it and it's useless once the session ends; you can also rate-limit per session.
- OpenAI does **not** call back to verify the token with the server that minted it — the token itself carries the (short) authorization.

> **Interview tip:** "How do you let a browser call a paid LLM API without exposing the key?" → mint a **short-lived ephemeral token** server-side; the client uses that, never the master key. Same shape as S3 pre-signed uploads.

## 11.7 Building it in Next.js
The lecture used **Next.js** (full-stack framework) instead of separate React + Express/Node, plus **axios** for HTTP.

**File-based routing recap (the "rules" of the framework):**
- A folder under `src/app/` = a route. `app/home/page.tsx` → `/home`. Dynamic segment: `app/user/[id]/page.tsx` → `/user/:id` (slug).
- **Frontend** lives in `page.tsx`; **backend APIs** live in `app/api/<name>/route.ts` (note `.ts`, not `.tsx`). Export `GET`/`POST`/`PUT`/... functions by name.
- `"use client"` at the top marks a **client component** (needed for interactivity like buttons/clicks); otherwise it's a server component. (Review SSR vs CSR vs SSG separately.)

**The backend GET that mints the ephemeral token** (`app/api/route.ts`):
```ts
export async function GET() {
  const url = "https://api.openai.com/v1/realtime/client_secrets"; // OpenAI's token endpoint
  const response = await axios.post(url, { /* session config */ }, {
    headers: { Authorization: `Bearer ${process.env.OPENAI_API_KEY}` },
  });
  return new Response(JSON.stringify(response.data)); // returns ephemeral token, not the key
}
```

**The client** fetches the token, then connects the session directly to OpenAI:
```ts
"use client";
import { session } from "@/agents/agent";

async function getEphemeralToken() {
  const response = await axios.get("/api");        // hit our own backend
  await session.connect({ apiKey: response.data.value }); // connect with ephemeral token
}
```

- The real `OPENAI_API_KEY` stays in `.env` on the server and is never exposed.
- Voice/personality is configurable on the agent (`voice: "alloy" | "ash" | ...` plus "vibe"); **tools, handoffs, guardrails, and tracing are identical to text agents** — copy-paste from the [Agents SDK lecture](./07-agent-sdk-fundamentals.md).

> **Gotcha (live in class):** the demo threw a WebRTC error because OpenAI had changed their SDK two days earlier (indentation/shape change). Reminder that voice/agent SDKs move fast — always check current docs. The same instability is flagged for [MCP](./12-mcp-agent-communication.md), covered next.

## Key takeaways
- True **voice-to-voice** models map audio→audio without going through text and are expensive; that's the gap ElevenLabs and OpenAI's realtime models fill.
- The fallback pipeline is **STT → LLM (text→text) → TTS** (AssemblyAI / your LLM / openai.fm), returning an mp3 to the client.
- The browser's **Web Speech API** gives free, client-side transcription (same as Meet/Zoom captions) — browser-only, not Node.
- Old production design: a server **spun up a Docker container per request** on EC2, ran the pipeline, returned mp3, then killed the container.
- Modern design: client talks **directly to OpenAI over WebRTC**; OpenAI offloads WebRTC scaling to **LiveKit**.
- Never ship the API key to the browser — mint a **short-lived, session-scoped ephemeral token** server-side (same pattern as S3 pre-signed uploads).
- In the SDK, a **RealtimeAgent** is the definition and a **RealtimeSession** is the live stateful connection; tools/handoffs/guardrails/tracing are reused unchanged from text agents.
- Don't train your own voice model unless your use case is extremely specific (military, space) — hosting and training are very costly; use a third-party API.
