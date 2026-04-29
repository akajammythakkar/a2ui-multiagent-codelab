# Build a Multi-Agent Coding Assistant with A2A, AG-UI & A2UI

> The complete 2026 agentic app stack in one hands-on codelab

---

## What You'll Build

A **Multi-Agent Coding Assistant** where three specialized AI agents collaborate in real-time — each streaming its own live UI panel directly into your Next.js app.

| Agent | Role | UI Output |
|---|---|---|
| **PlannerAgent** | Breaks task into steps | StepList card |
| **CoderAgent** | Writes code per step | CodeBlock card |
| **ExplainerAgent** | Explains the code | InfoCards |

---

## Protocol Stack

```
User (Next.js)
    │  AG-UI (transport)
    ▼
FastAPI Orchestrator  (Google ADK Python)
    │       │       │
   A2A     A2A     A2A
    ▼       ▼       ▼
Planner  Coder  Explainer
              ↓
         A2UI payloads
    (streamed → AG-UI → UI)
```

| Protocol | Role |
|---|---|
| **AG-UI** | Frontend ↔ Backend transport (events + streaming) |
| **A2A** | Orchestrator ↔ Sub-agent communication |
| **A2UI** | Declarative UI payload format (what to render) |
| **ADK** | Agent runtime (Google Agent Development Kit) |

---

## Codelab Modules

| # | File | Topic | Time |
|---|---|---|---|
| 1 | [01-setup-and-concepts.md](01-setup-and-concepts.md) | Setup & Protocol Concepts | 15 min |
| 2 | [02-build-sub-agents.md](02-build-sub-agents.md) | Build the 3 Sub-Agents (ADK + A2UI) | 20 min |
| 3 | [03-orchestrator-a2a.md](03-orchestrator-a2a.md) | Orchestrator with A2A Protocol | 15 min |
| 4 | [04-nextjs-frontend.md](04-nextjs-frontend.md) | Next.js Frontend with AG-UI + A2UI | 20 min |
| 5 | [05-live-demo-extensions.md](05-live-demo-extensions.md) | Live Demo & Extensions | 10 min |

**Total time: ~80 minutes**

---

## Tech Stack

- **Frontend:** Next.js 14, AG-UI (CopilotKit), `@a2ui/react`
- **Backend:** FastAPI, Google ADK Python, Uvicorn
- **LLM:** Gemini 2.0 Flash (via ADK)
- **Protocols:** A2A, AG-UI, A2UI v0.9

---

## Prerequisites

- Node.js 20+
- Python 3.11+
- A Google AI Studio API key (Gemini)
- Basic familiarity with Next.js and FastAPI

---

## Resources

- [A2UI Official Docs](https://a2ui.org/)
- [Google ADK Python](https://github.com/google/adk-python)
- [AG-UI Protocol](https://docs.ag-ui.com/)
- [A2A Protocol](https://a2aprotocol.ai/)
- [A2UI v0.9 Spec](https://a2ui.org/specification/v0.9-a2ui/)
