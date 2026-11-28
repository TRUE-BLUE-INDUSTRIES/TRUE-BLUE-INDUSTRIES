# Dennis Rotherham

**Building AI systems that survive contact with the real world.**

I work at the boundary between AI agents and the systems they have to actually
run inside: grounding and retrieval, agent orchestration, evaluation and
governance, and workflow automation. My background is in commercial
construction software, where a confident wrong answer is a change order, not a
dashboard. That shapes how I build — I care more about proving an agent behaved
than about demoing that it can talk.

Based in Eugene, Oregon. Targeting forward-deployed engineer and AI-integration
roles.

## The stack

Eight public repos that fit together as one story: an agent runs against real
tools, resolves what actually governs in the source documents, retrieves with
enforced citations, records a trace, gets gated, has its commitments notarized,
and produces an artifact a human can review. All stdlib-only Python, all
offline-capable, all with CI on Linux and Windows.

| Project | Role | What it does |
|---|---|---|
| **[mcp-rail](https://github.com/TRUE-BLUE-INDUSTRIES/mcp-rail)** | Integration | A minimal MCP client and tool-calling agent loop for local OpenAI-compatible models (LM Studio, Ollama, vLLM). Runtime allow/deny lists and budgets, emits tracegate traces. |
| **[specclerk](https://github.com/TRUE-BLUE-INDUSTRIES/specclerk)** | Authority | As-of-date resolution over versioned construction documents: addenda supersede specs, change orders modify, RFIs clarify. Reconstructs missing `supersedes` links and escalates conflicts instead of guessing. Includes an adversarial conformance harness. |
| **[changewake](https://github.com/TRUE-BLUE-INDUSTRIES/changewake)** | Revalidation | When a late addendum or change order arrives, which prior decisions are invalidated, preserved, or must be revalidated? Deterministic, bi-temporal, commitment-aware engine with eight adversarial fixtures and a naive baseline (8/8 vs 1/8). |
| **[specground](https://github.com/TRUE-BLUE-INDUSTRIES/specground)** | Grounding | SQLite FTS5 retrieval over commercial-construction specs with enforced, resolvable citations. Refuses to answer when nothing supports the claim. Fully offline, no model. |
| **[hungry-hippa](https://github.com/TRUE-BLUE-INDUSTRIES/hungry-hippa)** | Memory | A local-first memory runtime for AI agents over MCP: episodic memory, provenance, contradiction handling, quarantine for untrusted writes. Your AI can change; your memory doesn't have to. |
| **[tracegate](https://github.com/TRUE-BLUE-INDUSTRIES/tracegate)** | Eval / governance | CI-grade gates on agent traces: grounding/citations, tool permissions, budgets, injection markers, PII. Exits 0 or 1 so a PR fails when an agent regresses. |
| **[stableboy](https://github.com/TRUE-BLUE-INDUSTRIES/stableboy)** | Custody | Offline tamper-evident receipts for autonomous economic commitments: hash-chained, signed with Lamport one-time SHA-256 signatures, with replay/double-spend guards and Merkle proofs. |
| **[traceviz](https://github.com/TRUE-BLUE-INDUSTRIES/traceviz)** | Observability | Turns a tracegate JSONL trace into one self-contained HTML report — timeline, spans, citation links, budget bars — with no external assets. |

Plus a **[Windows-support PR on Hungry Hippa](https://github.com/TRUE-BLUE-INDUSTRIES/hungry-hippa/pull/2)**:
guarded POSIX imports, a Windows archive-copy implementation, and
platform-aware tests. Production integrations run where the customer runs.

```mermaid
flowchart LR
    D[Local model<br/>LM Studio / Ollama] --> R[mcp-rail]
    R <--> M[MCP tools<br/>hungry-hippa memory]
    R --> S[specclerk<br/>what governs]
    S --> W[changewake<br/>revision impact]
    W --> G[specground<br/>grounded retrieval]
    R --> T[JSONL trace]
    G --> T
    T --> V[tracegate<br/>CI verdict]
    T --> C[stableboy<br/>notarized commitment]
    T --> Z[traceviz<br/>HTML artifact]
```

The traces are the seam: every repo speaks the same JSONL format, so the
output of one is the input of the next. Verified end to end — the demo traces
from mcp-rail, specground and specclerk all pass tracegate's gates.

## How I work

- **Grounding over fluency.** Citations that resolve to retrieved spans, byte-for-byte source archives, and explicit provenance — not vibes.
- **Evaluation before deployment.** Deterministic gates, reproducible traces, and CI that fails when an agent regresses.
- **Governance as code.** Tool allowlists, budget caps, injection checks, and secret/PII redaction declared in reviewable JSON, not buried in prompts.
- **Local-first by default.** Stdlib where possible, local models where useful, and no dependency on a provider's memory.
- **Honest limitations.** Each README says what the tool cannot do, cites prior art, and avoids novelty claims. A green report is one signal, not proof of safety.

## Stack

Python · SQLite / FTS5 · MCP · OpenAI-compatible local inference ·
GitHub Actions · Linux and Windows · commercial construction domain (specs,
submittals, RFIs, addenda, change orders)

## Currently

Deepening the authority/retrieval/eval loop across these repos and building
out evaluation tooling for agentic workflows. Open to forward-deployed
engineering and AI-integration work where the integration is the hard part.

---

*This profile README is intentionally project-first. The repos are the evidence.*
