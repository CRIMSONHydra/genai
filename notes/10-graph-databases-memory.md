# Lecture 10 — Graph Databases & Relational Memory

> Continues the agent **memory** thread from the previous lecture. Short-term and long-term (factual / episodic / semantic) memory stored facts about each user in a **vector store**, but vectors can't represent *relationships between* facts. This lecture adds a **graph memory** layer (a knowledge graph in Neo4j) that connects entities with edges, shows where it helps (legal docs, HR/org graphs, social-graph recommendations) and — importantly — flags that the whole space is unstable: mem0 and most providers have already moved graph memory *out* because graph traversal is slow and expensive. Overview only, not a deep implementation.

---

## 10.1 The gap: vectors store facts, not relationships

Recap from the memory lecture: long-term memory persisted **facts** per user into a vector DB (Qdrant).
- "Harsh works at Scaler", "Harsh's birthday is 1 Jan" — stored as Harsh's memory.
- "Siddharth works at Scaler" — stored as Siddharth's memory.

Each user's memory is an isolated island. The chatbot knows each fact but has **no idea Harsh and Siddharth are connected** (both at Scaler). Vector memory has no notion of *relationship*.

> **Key idea:** A human brain doesn't just store facts — it stores links. Say "RCB" and your brain reaches Virat Kohli, AB de Villiers, Chris Gayle. Graph memory mimics that associative recall by storing the edges, not just the nodes.

**Graph memory** fixes exactly this: it adds an **edge** between Harsh and Siddharth (both `works_at` Scaler), so the model can reason over connections. Also called a **knowledge graph**. (See [memory basics in the prior lecture](./09-memory-systems.md).)

## 10.2 When to use it (and when not)

Graph memory is **use-case specific**, not a default. Reach for it only when *relationships* are the point:

- **HR / org system** — "my laptop is broken, who do I contact?" The bot needs to know who's in the IT team (X, Y, Z are colleagues because all `works_in` IT). Without edges, the per-person facts are useless for routing the query.
- **Legal documents (RAG fix)** — clauses cross-reference each other ("see Clause 46", which actually lives on page 256, referenced from pages 2, 5, 6). Plain RAG embeds the *reference text* and returns the wrong page instead of the clause body. A graph links each reference node to the page where the clause content lives. (Contrast plain chunk-and-embed RAG in [RAG 1](./04-rag-1-intro.md).)
- **Social media recommendations** — the follow/friend graph drives "people you may know" and feed recommendations.

> **Gotcha:** Don't reach for graph memory by default. Graph traversal is **slow and expensive** at retrieval time, so most chatbots should stay on vector memory. The instructor: "Largely you will not implement it."

## 10.3 Graphs 101 + the social-graph / sharding motivation

A graph = **nodes + edges**. A node holds an entity's info; an edge encodes a **relationship**. The same node can have many edges. Almost always **directed** in the real world; **undirected** only for symmetric relations.

- Instagram / Twitter → **directed**: MSD follows Virat creates a one-way `follows` edge; the reverse needs its own edge.
- Facebook → **undirected**: accepting a friend request connects both.

**Why graph DBs over SQL for the social case (celebrity problem):** stored relationally and sharded (e.g. horizontal sharding by user), a celebrity like Virat (~200M followers) spreads those follower rows across many shards. Computing "who follows X" then means **joins across tables on different shards** — the hardest, slowest operation in distributed DBs. A graph DB makes this a cheap edge traversal instead, which is why social platforms use them for recommendations.

> **Why:** Cross-shard joins are brutally expensive. A graph models the follow relationship directly as an edge, so the lookup is a traversal, not a distributed join.

## 10.4 Neo4j + Cypher

Graph DBs the instructor named: **Neo4j** (used in class), **AWS Neptune** (managed), and **Kùzu** (open source but no longer actively maintained — so they picked Neo4j). Neo4j predates the LLM era (around since 2010/2015) and has rebranded toward GenAI / "contextual AI" to ride the funding wave.

Run it via Docker. Config the instructor used:
- Image `neo4j`, container name set, **two ports** exposed — one for the **browser UI**, one for the **API/driver**.
- Username + password via auth env var (same pattern as Postgres in Docker).
- A **volume** for persistence — without it, data vanishes when the container stops.

**Cypher** is to graph DBs what SQL is to relational DBs. Core verbs:

```cypher
// create entity nodes (label = type, like a schema)
CREATE (p:Person {name: 'Harsh', birthday: '1 Jan'})
CREATE (o:Organization {name: 'Scaler'})

// read: MATCH is the SELECT of Cypher
MATCH (p:Person) RETURN p

// create a relationship (edge carries the relation name)
MATCH (p:Person {name:'Harsh'}), (o:Organization {name:'Scaler'})
CREATE (p)-[:WORKS_AT]->(o)

// query across the relationship
MATCH (p:Person)-[:WORKS_AT]->(o:Organization {name:'Scaler'})
RETURN p
```

Relational vs graph: SQL uses **primary/foreign keys + JOINs**; a graph just has **nodes + named relationships** — no join machinery. Querying is easier to express, but **traversal cost grows as you scale**, so queries get slow.

> **Interview tip:** SQL stores relationships *implicitly* via foreign keys you JOIN on; a graph DB stores them *explicitly* as first-class edges you traverse.

## 10.5 You won't hand-write Cypher — the LLM does

Because Cypher is well-established (lots of training data), **LLMs write good Cypher** — often better than you'd write by hand. The instructor leaned on the LLM for every query in the demo. The build pattern:
- Let the LLM generate Cypher from natural language.
- **Guardrail it**: no deletes; only insert after explicit confirmation.
- Optionally verify the generated query with an **LLM-as-judge** check before running it.

> **Gotcha:** The graph never gets fully consistent on its own — memory layers are **not case-sensitive-aware**, so `Harsh` (capital) and `harsh` (lowercase) become **two different nodes**. The space is still evolving.

## 10.6 Wiring it into mem0 (the demo)

The memory layer was **mem0** over Qdrant (vector store), unchanged from last class except: swap the LLM and add a **graph store** config — provider = Neo4j, with the URL, username, password from the Docker compose file, and `enable_graph` turned on.

Flow on each turn: `mem0.add(...)` takes the chat (OpenAI chat-ML format), the LLM **extracts entities**, then **creates the entity nodes and the relationships** between them — this is **entity creation**: detect entity → create entity → link with a relation. The Neo4j browser visualizes the growing **knowledge graph** (each node carries an id, created-at timestamp, embeddings, and the fact fields). Chat for a few days and the graph grows fast, giving the LLM richer per-user context.

Retrieval (e.g. "who am I?") runs over the graph — and is noticeably **slow / compute-heavy** once the graph is large, because you traverse edges to collect info.

> **Gotcha:** Graph memory in mem0 is **version-pinned**. Current mem0 has **removed the graph-DB dependency** (it now uses vector + custom search instead, because graph ops are too expensive). To follow along you must install the older **mem0 v0.x (≈ 2.4.6)** that still supports `enable_graph`.

## 10.7 Why the industry is moving away

The honest framing the instructor stressed: agent **memory is a new, unstable field** (~2-4 years old). Graph memory specifically is being **deprecated by providers**:
- **mem0** dropped the graph-DB dependency in favor of vector stores + efficient search.
- Reason: graph **retrieval is expensive** — traversing nodes/edges costs time and compute on every query.
- Many memory layers exist and are evolving fast (mem0, "super memory", Oracle building one; AWS has none yet).

Verdict: **use graph DBs for exploration / specific relational use cases**, but expect most production memory to stay on vectors. Worth implementing in your RAG capstone for bonus credit, not as a default.

## Key takeaways

- **Vector memory stores facts; graph memory stores the relationships between facts** — that's the only gap it fills.
- Graph = **nodes + edges**, almost always **directed**; the edge name *is* the relationship (`WORKS_AT`, `FOLLOWS`).
- Use it for **relationship-heavy** cases: HR/org routing, **legal cross-references** (a real RAG fix), social recommendations. Default to **not** using it.
- Stack: **Neo4j** in Docker (UI + API ports, volume for persistence), queried with **Cypher** (`CREATE` / `MATCH`), wired via **mem0** with `enable_graph`.
- **Don't write Cypher by hand** — let the LLM generate it; guardrail against deletes and verify with **LLM-as-judge**.
- Graph DBs beat SQL for the **celebrity / cross-shard-join** problem by turning expensive joins into edge traversals.
- **Gotchas:** retrieval is slow/expensive at scale; layers aren't case-aware (`Harsh` ≠ `harsh`); needs **mem0 v≈2.4.6** since current mem0 removed graph support.
- The whole memory space is **unstable and consolidating onto vectors** — graph memory is already being phased out by mem0 and others.
