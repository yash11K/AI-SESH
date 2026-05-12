# Presenter Script — Agentic AI Internal Session

> **Private document. Not for distribution.**
> Duration: ~75 min | 28 slides | Solo presenter

---

## PART 1 — FOUNDATIONS (~15 min)

### Slide 1 — Title

- Welcome everyone, thanks for carving out time.
- This session is a practitioner's walkthrough of agentic AI — what it is, how to think about cost, and how to build it on AWS.
- Mixed audience, so I'll keep foundations accessible and go deeper on the AWS and production sections.
- No need to hold questions — jump in anytime, but there's also a dedicated Q&A at the end.

### Slide 2 — Roadmap

- Six parts. We'll start with what "agentic" actually means, then talk money (tokens and cost), dive into the AWS stack with Bedrock and Strands, cover grounding and memory, then close with production concerns.
- Heaviest section is Part 3 (AWS Stack) — that's where the hands-on detail lives.
- If we're running long, I'll trim the wrap-up. The meat is in Parts 3–5.

### Slide 3 — What is "Agentic"?

- Key distinction: a chatbot is stateless, single-turn, and human-driven. You ask, it answers, done.
- An agent is a loop. It receives a goal, makes a plan, takes actions, observes results, and decides what to do next — autonomously.
- The word "agentic" means the system has agency — it can choose which tools to use, when to ask for clarification, and when to stop.
- Think of it as the difference between a calculator and an intern. The calculator does what you tell it. The intern figures out what needs doing.

### Slide 4 — What is an Agentic Solution?

- Four primitives: LLM (the brain), Tools (the hands), Memory (the context), Loop (the autonomy).
- The LLM alone is just a text predictor. Add tools and it can act. Add memory and it can remember. Add a loop and it can persist toward a goal.
- None of these are new individually — it's the combination that's new.
- **Transition cue:** "So when should we actually reach for this pattern?"

### Slide 5 — When to Use Agents / When NOT

- Left column: good fit — multi-step reasoning, dynamic tool selection, ambiguous paths, changing context mid-task.
- Right column: skip it — if a simple chain or flowchart covers the logic, if you need deterministic auditability, if latency/cost budgets are tight.
- **The quote is the takeaway:** "If a flowchart can solve it, don't use an agent."
- Agents add cost, latency, and non-determinism. They earn their keep only when the task is genuinely open-ended.
- Real example: "Should I use an agent for invoice classification?" Probably not — rule-based or a simple classifier works. "Should I use an agent for researching a topic across 10 sources and writing a summary?" Yes.

### Slide 6 — The Agent Loop (ANIMATED)

- Walk through the animation step by step:
  1. **Prompt** — user sends a goal
  2. **LLM** — model reasons about what to do
  3. **Tool call** — model picks a tool and calls it
  4. **Observation** — tool returns a result
  5. **Loop** — model decides: do I have enough? If not, go again. If yes, respond.
  6. **Answer** — final response to the user
- Emphasize: the LLM decides when to loop and when to stop. That's the "agentic" part.
- The loop can run 1 time or 20 times. That has cost implications — we'll get to that in Part 2.

### Slide 7 — Components of an Agentic App

- Five components: Model, Tools, Instructions (system prompt), Memory, Orchestrator.
- **Model** — the reasoning engine. Pick based on task complexity.
- **Tools** — functions the model can call. APIs, databases, code interpreters, search.
- **Instructions** — the system prompt. This is where you define personality, constraints, guardrails.
- **Memory** — short-term (conversation context) and long-term (vector stores, databases).
- **Orchestrator** — the runtime that manages the loop, routes between agents, handles errors.

### Slide 8 — Tool Definitions (CODE)

- Show the Python `@tool` decorator pattern.
- Key points: the docstring IS the tool description the model sees. Name it clearly, describe it precisely.
- The model decides when to call this based on the name + description. Bad descriptions = bad tool selection.
- Input/output types matter — they become the schema the model uses.
- Keep tools focused. One tool = one capability. Don't build Swiss Army knives.

---

## PART 2 — ECONOMICS (~10 min)

### Slide 9 — Tokens 101

- A token is roughly ¾ of a word (English). "ChatGPT" is 3 tokens. "Hello" is 1.
- Two meters running: input tokens (what you send) and output tokens (what the model generates).
- Output tokens cost 3–5x more than input tokens depending on the model.
- Why this matters for agents: every loop iteration adds to BOTH meters.

### Slide 10 — Token Flow in an Agent (ANIMATED)

- Walk through the animation:
  - Iteration 1: prompt + response = X tokens
  - Iteration 2: prompt + previous context + new response = X + Y tokens
  - Iteration 3: everything compounds — the context window grows each turn
- This is why agents can get expensive fast. A 5-iteration agent doesn't cost 5x a single call — it costs more like 10–15x because of the compounding context.
- **Practical tip:** set max iterations. Monitor token usage per agent run. Use smaller models for simple sub-tasks.

### Slide 11 — Cost vs Latency Tradeoff

- Bigger models (Claude Opus, GPT-4) = better reasoning, higher cost, higher latency.
- Smaller models (Claude Haiku, GPT-4o-mini) = faster, cheaper, good enough for simple tasks.
- The smart move: use a big model for planning/orchestration, small models for execution sub-tasks.
- This is called "model routing" — and it's one of the highest-leverage optimizations you can make.

---

## PART 3 — AWS STACK (~25 min)

### Slide 12 — What is Bedrock

- One API to access multiple foundation models (Claude, Llama, Titan, Mistral, etc.).
- Enterprise plumbing included: IAM integration, VPC endpoints, CloudWatch logging, no data leaves your account.
- Not just inference — also fine-tuning, knowledge bases, guardrails, model evaluation.
- Think of it as "managed AI infrastructure" rather than just "model hosting."

### Slide 13 — What is Strands

- Open-source Python SDK for building agents. Built by AWS, model-agnostic (works with Bedrock, OpenAI, etc.).
- Philosophy: code-first, not config-first. You write Python, not YAML.
- Key difference from other frameworks: the agent loop is a simple Python loop. No hidden abstractions, no magic.
- If you can write a Python function, you can build a Strands agent.

### Slide 14 — Strands vs LangChain

- Walk through the comparison table.
- **Strands:** lightweight, code-first, explicit control flow, easier to debug, newer.
- **LangChain:** mature ecosystem, lots of integrations, heavier abstraction layer, steeper learning curve for customization.
- Strands is opinionated about simplicity. LangChain is opinionated about abstraction.
- **Footnote:** AgentCore exists (AWS managed agent runtime) — we won't cover it today, but it's the managed deployment layer if you want to skip the infra work.
- No right answer — depends on team, project, existing investment. But for new AWS-native projects, Strands is worth evaluating.

### Slide 15 — Strands Capabilities

- Walk through the feature pills/tags.
- Highlight: built-in tool support, streaming, conversation memory, multi-agent orchestration, model-agnostic, observability hooks.
- Emphasize what's NOT here: no vector store built-in (use Bedrock KB for that), no UI framework.

### Slide 16 — Minimal Strands Agent (CODE)

- ~10 lines of Python. That's a working agent.
- Walk through line by line: import, define tools, create agent, run.
- Point out: no boilerplate, no config files, no framework ceremony.
- "This is the hello world. Production agents add error handling, memory, guardrails — but the core loop is this simple."

### Slide 17 — Agent Orchestration

- Four patterns:
  - **Single agent** — one agent, one task. Simplest.
  - **Supervisor** — one agent delegates to specialist sub-agents. Good for complex workflows.
  - **Sequential** — agents hand off to each other in order. Pipeline pattern.
  - **Swarm** — multiple agents collaborate peer-to-peer. Most complex, least predictable.
- Start with single. Move to supervisor when tasks get complex. Avoid swarm unless you really need it.
- Each pattern has different cost, latency, and debuggability characteristics.

### Slide 18 — AWS Ecosystem Grid

- This is the "big picture" slide — all the AWS services that play a role in agentic AI.
- Don't try to memorize this. The point is: the ecosystem exists, and the pieces fit together.
- Core: Bedrock (models), Strands (agents), Knowledge Bases (RAG), Guardrails (safety).
- Supporting: Lambda (compute), Step Functions (orchestration), OpenSearch (search), S3 (storage), CloudWatch (monitoring), IAM (auth), VPC (network).
- AgentCore sits in the middle as the managed runtime — optional but useful for production.

---

## PART 4 — GROUNDING & MEMORY (~15 min)

### Slide 19 — Why Grounding Matters

- LLMs hallucinate. They generate plausible-sounding text that may be factually wrong.
- Grounding = giving the model access to real, verified data at inference time.
- Without grounding, your agent is improvising. With grounding, it's referencing.
- This is non-negotiable for enterprise use cases. You cannot ship an agent that makes things up about your products, policies, or customers.

### Slide 20 — Vector Stores & RAG (ANIMATED)

- Walk through the 5-stage animation:
  1. **Embed** — convert documents into vector representations
  2. **Store** — save vectors in a vector database
  3. **Retrieve** — when a query comes in, find the most relevant vectors
  4. **Augment** — inject retrieved content into the prompt
  5. **Generate** — model answers using the grounded context
- RAG is the most common grounding pattern. It's not perfect (retrieval quality matters a lot), but it's practical and proven.
- Key gotcha: garbage in, garbage out. If your documents are messy, your retrieval will be too.

### Slide 21 — Bedrock Knowledge Bases

- Managed RAG. You point it at S3, it handles chunking, embedding, indexing, and retrieval.
- Supports multiple vector stores: OpenSearch Serverless, Pinecone, Redis, Aurora.
- You don't have to build the RAG pipeline yourself — but you should understand what it's doing.
- Limitations: chunking strategy is configurable but limited, embedding model options are constrained, no custom retrieval logic.
- Good for: getting started fast, standard document Q&A. Less good for: highly custom retrieval needs.

### Slide 22 — Memory in Agents

- **Short-term memory** — the conversation context window. Grows with each turn. Expensive.
- **Long-term memory** — persisted state across sessions. Vector stores, databases, key-value stores.
- Tradeoffs:
  - Short-term is accurate but expensive and limited by context window.
  - Long-term is cheaper but requires retrieval (which can miss).
- Production agents typically use both: short-term for the current conversation, long-term for user history and knowledge.
- Memory management is an unsolved problem. No framework does it perfectly yet.

---

## PART 5 — PRODUCTION READINESS (~15 min)

### Slide 23 — Human-in-the-Loop

- Three scenarios where you MUST have human oversight:
  1. **High-stakes actions** — anything involving money, customer data, or irreversible operations.
  2. **Low-confidence decisions** — when the model's uncertainty is high.
  3. **Compliance requirements** — regulated industries, audit trails, approval workflows.
- Implementation patterns: approval gates, confidence thresholds, escalation paths.
- The goal isn't to remove humans — it's to put them in the right place in the loop.

### Slide 24 — Scoring & Evaluation

- How do you know if your agent is good? You measure it.
- **LLM-as-judge** — use a model to evaluate another model's output. Fast, scalable, but subjective.
- What to score: correctness, relevance, completeness, harmfulness, tool selection accuracy.
- Caveats: LLM judges have biases (they prefer verbose answers, they're bad at math evaluation). Use human evaluation for high-stakes metrics.
- Build eval into your CI/CD. Don't ship agent changes without regression testing.

### Slide 25 — Guardrails & Governance

- **Input guardrails** — filter what goes INTO the model. Block prompt injection, PII, off-topic requests.
- **Output guardrails** — filter what comes OUT. Block harmful content, hallucinated claims, policy violations.
- **Bedrock Guardrails** — managed service. Define policies (topics to avoid, word filters, PII detection), apply them to any Bedrock call.
- Guardrails are not optional for production. They're the seatbelt.
- Layer them: application-level checks + Bedrock Guardrails + model-level system prompts.

---

## PART 6 — WRAP (~5 min)

### Slide 26 — What We Didn't Cover

- Acknowledge the gaps honestly:
  - **Max iterations / loop of hell** — agents can loop forever. Set limits.
  - **Prompt injection** — adversarial inputs that hijack agent behavior. Real threat.
  - **Eval frameworks** — RAGAS, DeepEval, custom harnesses. Worth a separate session.
  - **Observability** — tracing agent runs, debugging failures. Critical for production.
  - **Cost optimization** — caching, model routing, prompt compression. Money on the table.
- "Each of these could be its own session. Happy to go deeper on any of them."

### Slide 27 — Key Takeaways

- Deliver these crisply, one by one:
  1. Agents = LLM + tools + memory + loop. The loop is what makes it agentic.
  2. Don't use an agent when a flowchart works. Agents add cost and non-determinism.
  3. Tokens compound in loops. Model your costs before you scale.
  4. Ground everything. Ungrounded agents hallucinate, and hallucinations erode trust.
  5. Guardrails and human oversight are not optional — they're the difference between a demo and a product.

### Slide 28 — Q&A

- "That's the deck. What questions do you have?"
- If silence: "One thing people usually ask about is cost — anyone curious about real-world token costs for a production agent?"
- Have these back-pocket answers ready:
  - **"How much does this cost?"** — A simple agent run (3–5 iterations) on Claude Sonnet costs roughly $0.02–0.05. Scales with complexity.
  - **"Can we use this with our existing data?"** — Yes, Bedrock Knowledge Bases can ingest from S3. Most document formats supported.
  - **"How do we get started?"** — Strands has a quickstart that gets you a working agent in 15 minutes. Bedrock access needs an AWS account with model access enabled.
  - **"Is this production-ready?"** — Bedrock is GA. Strands is open-source and actively developed. Companies are shipping with both.

---

## General Presenter Notes

**Pacing:**
- Watch the clock at slide 11 (should be ~25 min in). If behind, compress slides 14–15.
- Part 3 is the longest — keep momentum by using the code slides as "show, don't tell" moments.

**Audience reads:**
- If the room is more technical, spend more time on code slides (8, 16) and orchestration (17).
- If the room is more business, spend more time on economics (9–11) and production readiness (23–25).

**Energy management:**
- Parts 1–2 are conceptual — keep energy up with questions and examples.
- Part 3 is dense — slow down, let diagrams breathe.
- Part 5 is where skeptics get won over — don't rush guardrails and human-in-the-loop.

**Backup material (if you have time or get questions):**
- Real pricing examples for Bedrock models
- Strands GitHub repo walkthrough
- Live demo of a simple agent (if you've prepped one)
