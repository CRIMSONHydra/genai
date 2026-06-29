# Lecture 13 — Deployment, Scaling & Final Demos

> The final class of the cohort. It steps back from building GenAI apps to ask: how do you actually ship and scale one? It covers why naive client→server→OpenAI architectures break under load (rate limits), the queue/load-balancer/auto-scaling fixes, zero-downtime deployment strategies, and a hands-on AWS EC2 + security-group + Nginx deployment walkthrough. The closing message: GenAI is "cherry on top" of solid full-stack + system-design skills.

---

## 13.1 Where GenAI sits in the stack
- The whole course was really just **making LLM calls** — `client → your server → OpenAI API → response`. Cursor, YC startups, "AI products" all do the same thing internally.
- GenAI is **not a standalone skill**. The marketable profile is **full-stack dev + infra knowledge + GenAI on top**.
- AI now writes most boilerplate, so HLD/LLD and system-design knowledge matter *more*, not less — you must understand the code AI writes to fix it when it hallucinates or breaks.
- System design *for* GenAI is still being figured out industry-wide; it will evolve fast.

> **Key idea:** "Nothing magical is happening behind the scenes — everyone is just making an LLM call." Your differentiation is the engineering around it.

## 13.2 Why a simple architecture crashes under load
Setup: one server forwarding requests to OpenAI works fine for 1 or 100 users, then crashes at ~1000 concurrent users.

The bottleneck is **NOT** your server (assume it's vertically scaled to handle 1M calls). It's the **third-party rate limit** on the OpenAI API:
- **Request rate limit** — e.g. only 100 requests/sec; the 101st gets blocked (can lock you out for minutes).
- **Token rate limit** — e.g. only 1000 tokens/sec consumed.

> **Gotcha:** Batching requests doesn't save you — if each request uses ~10 tokens, 100 batched requests still hit the 1000-token/sec ceiling. The math doesn't fit.

> **Interview tip:** "My server is fine; the third-party API's rate limit is the single point of failure." Any external/third-party dependency *always* has rate limits — design around them.

## 13.3 The fix: a queue in front of the LLM
Instead of calling OpenAI directly, **enqueue** requests and **dequeue** them at a rate below the limit.

```
client → server → [QUEUE] → OpenAI   (drain at < 100 req/s & < token cap)
```

- Queue services named: **AWS SQS**, **RabbitMQ**, **BullMQ**, **Kafka** (Kafka can act as a queue too).
- Worth knowing the difference between **push-based** and **pull-based** queue mechanisms (and when to use each).
- ~90% of the time this queue pattern is the answer to "LLM rate limiting at scale."

For a startup from scratch, two infra primitives carry you 3–4 years:
1. **Load balancers**
2. **Auto-scaling groups**

> **Key idea:** System design happens "on pen and paper, not on the system" — do the back-of-the-envelope user estimates and list what can go wrong *before* you build.

## 13.4 What deployment actually is
- Your code runs on a **private IP** (localhost) — no external user can reach it.
- **Deployment** = moving that code to a **remote machine with a public IP** that runs 24×7 so users can interact with it. On AWS this machine is an **EC2 instance**.
- Three distinct skills, don't conflate them: **building** an app ≠ **deploying/publishing** it ≠ **scaling** it.

## 13.5 Zero-downtime deployment strategies
The naive "stop server, redeploy v1" approach causes **downtime = business loss** — never do it in production (fine for personal projects). Usually a dedicated **DevOps team** owns this.

**Blue-Green deployment**
- Keep the old (blue) server running. Spin up a **new (green) server with v1**, fully tested.
- **Redirect all traffic** blue → green, then kill blue.
- A few in-flight network calls may drop — acceptable.

**Rolling update**
- With many horizontally-scaled v0 servers, bring up new v1 servers and **shift traffic gradually**.
- During rollout some users see v0, some see v1; old machines stay up until traffic is fully migrated, then are stopped.
- This is how Instagram/large platforms actually push code.

> **Common confusion:** Blue-green = instant cut-over between two full environments; rolling = incremental, server-by-server. Both target **zero downtime**.

## 13.6 AWS networking layers around an EC2 instance
A freshly launched EC2 instance has a public IP but is **unreachable by default**. Layers:

- **Security Groups** — the per-instance firewall. You configure:
  - **Inbound rules** — who can send requests *to* the EC2 machine (heavily restricted in companies; SSH access locked to the company's IP).
  - **Outbound rules** — where the EC2 machine can send requests (e.g. allow outbound to `openai.com`).
  - Stateful: if an inbound request is allowed in, its response goes back **without** an outbound-rule check.
- **NACL (Network Access Control List)** — an extra subnet-level layer, **auto-configured**, protects e.g. a database from leaking responses to an attacker who breached the security group. You rarely touch it.

> **Best practice:** Never expose EC2 directly. Put a **load balancer** (public) in front; EC2 stays in a **private subnet**. The load balancer requests EC2 on the user's behalf and returns the response. ~99% of real deployments do this.

These concepts transfer to GCP, Azure, DigitalOcean, Linode — names change, core ideas don't. Hosting like Hostinger abstracts this away; AWS gives the raw control, which is why it's good for learning.

## 13.7 Live AWS EC2 + Nginx deployment (walkthrough)
Steps the instructor ran in the AWS console:
1. **EC2 → Launch instance.** Name it (`genai demo server`).
2. **AMI** = OS image (chose **Ubuntu**); **architecture** = 64-bit.
3. **Instance type** = `t3 micro` (2 vCPU, 1 GB RAM, billed per hour). Choice driven by back-of-envelope load estimate. Families: T, P, C, etc.
4. **Key pair** — download the `.pem` (public/private keys for SSH).
5. Storage (8 GB), launch. Instance gets a **public IP** but is still unreachable.

**SSH in** (after fixing key permissions):
```bash
chmod 400 genai.pem
ssh -i genai.pem ubuntu@<public-ip>
```
This fails until you open inbound **port 22 (SSH)** in the security group — and scope it to your IP, not "anywhere."

**Deploy with Docker + Nginx:**
- Install Docker on the EC2 box, then run the Nginx image on **port 80**:
```bash
sudo docker run -d -p 80:80 nginx
```
- Add an inbound rule for **custom/port 80** (default HTTP port) so users can reach it.
- Hitting the public IP in a browser now serves Nginx; request logs show client IP, time, protocol per request.

**Real app flow:** build app → create Docker image → push to **Docker Hub** → pull image on EC2 → set env vars → run container.

> **Nginx role:** it's a **reverse proxy / "load balancer"** in the middle. Users hit Nginx on port 80; Nginx forwards to your app's internal port and relays the response. Your app port is never directly exposed.

> **Gotcha (money!):** **Stopping** an EC2 instance still charges you — you're holding a public IP. To stop paying you must **Terminate** the instance. Security groups are free; leave them. AWS bills can balloon fast.

## Key takeaways
- A GenAI product is just `client → server → LLM call`; engineering value is the infra around it. GenAI is "cherry on top" of full-stack + system design.
- The first thing to crash at scale is the **third-party (OpenAI) rate limit**, not your server — on both **requests/sec** and **tokens/sec**.
- Fix LLM rate limits with a **queue** (SQS / RabbitMQ / BullMQ / Kafka) draining below the limit; for a startup, **load balancers + auto-scaling groups** cover years.
- **Deployment** = code on a public-IP remote machine (AWS **EC2**) running 24×7. Use **zero-downtime** strategies: **blue-green** (cut-over) or **rolling update** (gradual).
- EC2 is private by default; **security groups** (inbound/outbound firewall) gate access, **NACL** adds a subnet layer; never expose EC2 — front it with a **load balancer**.
- Deploy flow: launch EC2 → set security groups → SSH via `.pem` key (port 22) → run app (Docker image from Docker Hub) → front with **Nginx** reverse proxy on port 80.
- **Terminate** (not Stop) EC2 instances to stop billing — stopped instances still cost money.
- Cohort context: assignments due 18 June, vivas 22–30 June, quiz 30 June. LangChain/LangGraph now considered legacy — industry migrating to OpenAI **Agents SDK**; MCP protocol still shifting. (See [Building Agents](./07-agent-sdk-fundamentals.md), [MCP](./12-mcp-agent-communication.md).)
