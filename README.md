## Kausha Trivedi

I build the **memory and reliability layer for AI agents** — the part that decides what
an agent remembers, whether it stays correct over time, and how it fails safely.

🧠 Founder of **Hebbrix**, building memory infrastructure for AI agents.

[![Memory Playground — a typed-constraint memory retracting a stale fact](https://raw.githubusercontent.com/Kausha3/memory-playground/main/docs/retraction.gif)](https://memory-playground-kausha-trivedis-projects.vercel.app)

*Above: my [Memory Playground](https://memory-playground-kausha-trivedis-projects.vercel.app) — tell it a fact, change it, and watch the stale value get retracted instead of silently winning. [Try it live.](https://memory-playground-kausha-trivedis-projects.vercel.app)*

### Selected work

- **[Memory Playground](https://memory-playground-kausha-trivedis-projects.vercel.app)**
  ([code](https://github.com/Kausha3/memory-playground)) — a live, interactive demo:
  type facts and watch a typed-constraint memory retract stale ones in real time. Runs
  entirely in the browser.
- **[The State of Agent Memory](https://github.com/Kausha3/state-of-agent-memory)** — a
  reproducible study: agent memory built on similarity search scores **0% on retraction
  and 0% on conflict** — and it's architectural, not embedding quality. Runs offline in
  one command.
- **[agent-memory-bench](https://github.com/Kausha3/agent-memory-bench)** — an open
  benchmark for the failure modes of agent memory (retraction, collision, recall,
  conflict). Offline, zero-dependency, reproducible in one command.
- **[llmtape](https://github.com/Kausha3/llmtape)** — deterministic testing for LLM apps:
  record real model calls once, replay them in CI with no network or API key, assert
  semantically. Redacts secrets from tapes, handles streaming, verified end-to-end against
  the real Anthropic SDK.
- **[mcp-forge](https://github.com/Kausha3/mcp-forge)** — `npx @kausha17/mcp-forge <openapi-spec>` —
  turn any REST API into an MCP server an AI agent can call. Auth passthrough and a search
  mode that scales to large APIs. Verified end-to-end against the live Swagger Petstore.
- **[typed-memory](https://github.com/Kausha3/typed-memory)** — `npm i typed-memory` —
  a tiny temporal typed-constraint memory: facts retract instead of overwriting. Zero
  deps, ESM + CJS, fully typed.
- **[ccc-typed-constraint-memory](https://github.com/Kausha3/ccc-typed-constraint-memory)** —
  context-colliding constraint benchmark and typed-constraint memory research.
- **[ariadne-semantic-deadlock](https://github.com/Kausha3/ariadne-semantic-deadlock)** —
  probabilistic semantic deadlock detection for multi-agent systems.
- **[mcp-evidence-recorder](https://github.com/Kausha3/mcp-evidence-recorder)** —
  audit evidence recorder and policy sidecar for MCP.

### What I care about

Agents fail in production not because retrieval missed, but because the fact they
recalled was stale, about the wrong entity, or contradicted something they already
believed. I work on making that layer correct, inspectable, and hard to fool.
