# Lecture 01 — Introduction to GenAI

> The course opener. It sets the developer mindset for the whole GenAI track — you build *with* LLMs, you don't build the LLM — and walks through what a transformer actually does (predict the next token) end to end: tokenization, embeddings, positional encoding, attention, prediction, detokenization. Everything later in the course (RAG, agents, the OpenAI Agents SDK) sits on top of this mental model. The stack is OpenAI API + LangChain/LangGraph, coded mostly in JavaScript.

---

## 01.1 Developer track vs ML track
- This course has two lanes: an **AI/ML track** (research, training models, transformer internals) and a **software engineering track**. This course is the **software engineering track** — you use what's already built.
- You do **not** need to know how a transformer works internally to be a GenAI developer. You need to know how to *use* it to solve real-world problems, the same way you use MongoDB efficiently without having written a database.
- This first lecture is the only "optional" one for a working dev — it's pure conceptual intro (transformers, tokens, embeddings). From the next class onward everything is hands-on and required.

> **Key idea:** Your job is to wire up existing LLMs to solve problems, not to train them. Training is expensive (data + compute) and is the ML engineer's domain.

## 01.2 What "GPT" means and the pre-GPT world
- **GPT = Generative Pre-trained Transformer.**
  - *Generative*: it produces new output (words/tokens).
  - *Pre-trained*: that output is grounded in data it was trained on beforehand.
  - *Transformer*: the model architecture doing the work.
- **Conventional programming was deterministic:** given an input you knew the exact output (`if message == X: return Y`). GenAI is *probabilistic* — it generates a likely next token rather than a hardcoded answer.
- Foundational paper: **"Attention Is All You Need"** — the transformer was originally built for Google translation, then generalized.

## 01.3 The transformer's one job: predict the next token
- Strip away the mystique — a transformer does exactly one thing: **predict the next token.**
- Analogy used in class: feed it `1, 2` → it predicts `3`; feed `1, 2, 3` → predicts `4`. Same with text: feed `hello`, it predicts `h`, then you feed `h`, it predicts `e`, and so on.
- This runs as a **loop**: each predicted token is appended to the input and fed back in, repeating until an **end-of-string** token is produced. That's why a chatbot streams output character/word by word.

> **Why LLMs feel magical:** there's no special trick — it's next-token prediction repeated in a loop, scaled up enormously.

## 01.4 Tokens and tokenization
- Computers don't understand "Hello, how are you?" — they need numbers. **Tokenization** converts text into **tokens** (integers), the first step in the pipeline.
- A token can be a character, a sub-word, or a whole word, **depending on the tokenizer library**. Even spaces can become tokens.
- The instructor demoed this in a JS project: install `gpt-3-encoder`-style tokenizer package, then call the tokenizer/detokenizer on a string like `"Hello"` to see the integer tokens, then decode them back.

```js
// rough shape of the demo
const { encode, decode } = require("gpt-3-encoder");
const tokens = encode("Hello, how are you?"); // -> [15496, 11, 703, ...]
const text   = decode(tokens);                // -> "Hello, how are you?"
```

> **Gotcha:** Token boundaries are not word boundaries. The same string tokenizes differently across models, which matters later for context limits and cost.

## 01.5 Embeddings — giving tokens meaning
- Token integers carry **no meaning** on their own; a transformer can't reason over raw IDs. **Input embeddings** convert each token into a **vector** that captures its **semantic meaning**.
- Intuition from class: think of how related concepts sit "close" in your brain — say "CSK" and your mind jumps to "MSD"; say "Virat" and it jumps to "RCB." Embeddings encode that nearness as vector proximity (e.g. `India` and `Italy`, both countries, land near each other).
- Embeddings are **multi-dimensional** (visualized as 2D/3D in class, but real models use many more). The instructor showed OpenAI's embedding model producing **1536 dimensions** (a smaller variant has ~half).
- Demo used the **OpenAI API**: create an API key, store it in a **`.env`** file, load it with `dotenv`, then call the embeddings endpoint.

> **Common confusion:** When marketing says a model "has X billion parameters," that's about model size/dimensions — not the same as the embedding vector length, though both are about the model's capacity to represent meaning.
>
> **Gotcha:** API keys cost money per call. Store keys in `.env`, never hardcode, and use them efficiently.

## 01.6 Positional encoding & attention
- **Positional encoding:** word *order* changes meaning. `I love cat` vs `cat loves me` use the same words but mean different things. Position info is added to embeddings so the model knows where each token sits.
- **Self-attention / multi-head attention:** tokens "talk to each other" so the semantic meaning of the whole sentence sharpens. Classic example: **"river bank" vs "money bank"** — attention to surrounding words disambiguates which "bank" is meant.

> **Key idea:** Attention is what lets context fix meaning — the same word gets a different effective representation depending on its neighbors.

## 01.7 The full pipeline + training vs inference
**Pipeline (in order):**
`input → tokenize → input embeddings → positional encoding → (multi-head) self-attention → predict next token → detokenize → output`

Two phases every LLM has:
- **Training phase:** run the pipeline, compare the predicted token to the desired token, compute the **loss** (error), and feed it back to adjust the model — repeat until predictions are correct. (Building/training an LLM yourself is very expensive — data + compute.)
- **Inference phase:** the model is already trained. You send input (prefixed with a start-of-string), it predicts tokens in a loop until end-of-string, then stops. This is what every app developer uses.

- **Temperature** controls randomness: **low temperature** → only high-probability (safe, predictable) outputs; **high temperature** → more varied/creative outputs.

> **Interview tip:** Be able to state the pipeline in order and clearly separate the *training* phase (loss + backprop, done once by the model maker) from the *inference* phase (what your application calls).

## 01.8 Course arc & stack
- Built on the **OpenAI API** with **LangChain / LangGraph** (LangGraph noted as on its way out — some companies still use it internally). Coding done mostly in **JavaScript** (language-agnostic; Python is fine too).
- Roadmap signposted: prompt engineering → **RAG** (being optimized/evolving) → **Agent SDKs** (OpenAI's **Agents SDK**, positioned as the replacement for LangChain/LangGraph pain points) → system design. Instructor's claim: by ~lecture 10 you can build your own product.
- You may swap in any LLM (Gemini, open-source models you self-host) if you don't want to pay — but the course defaults to OpenAI.
- Next up: [Prompt Engineering / hands-on coding](./02-prompt-engineering.md).

## Key takeaways
- **GPT = Generative Pre-trained Transformer.** A transformer's only job is to **predict the next token**, looped until end-of-string.
- Pipeline: **tokenize → embed → positional encoding → attention → predict → detokenize.**
- **Tokens** are integer IDs (char/sub-word/word, tokenizer-dependent); **embeddings** are vectors that give tokens semantic meaning (OpenAI embeddings = 1536 dims).
- **Positional encoding** captures word order; **attention** uses neighboring words to disambiguate meaning ("river bank" vs "money bank").
- **Training** = predict + compute loss + adjust (expensive, done by model makers); **inference** = use the trained model (what devs do).
- **Temperature**: low = predictable, high = creative/varied.
- This is the **software engineering track** — you use existing LLMs (OpenAI API, LangChain/LangGraph, JS), you don't train them.
- Practical setup: OpenAI API key in a **`.env`** file loaded via `dotenv`; keys cost money, use them sparingly.
