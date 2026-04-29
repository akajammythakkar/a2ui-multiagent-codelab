# Module 3 — Orchestrator with A2A Protocol

**Duration:** ~15 minutes  
**Goal:** Build the FastAPI orchestrator that routes tasks to sub-agents via A2A and exposes an AG-UI endpoint to the frontend.

---

## 3.1 How the Orchestrator Works

The orchestrator is itself an ADK agent. Its job is to:

1. Receive the user's coding task from the frontend (via AG-UI)
2. Call PlannerAgent via A2A → get back a plan
3. Call CoderAgent via A2A (passing the plan) → get back code
4. Call ExplainerAgent via A2A (passing the code) → get back explanation
5. Stream all three A2UI payloads back to the frontend simultaneously

```
Frontend sends: "Build a FastAPI CRUD endpoint for users"
                        │
                        ▼ (AG-UI SSE stream)
              OrchestratorAgent (ADK)
             /           |           \
            A2A          A2A          A2A
           /             |             \
    PlannerAgent   CoderAgent   ExplainerAgent
         │               │               │
    A2UI JSONL       A2UI JSONL      A2UI JSONL
         \               |               /
          └──────────────┼───────────────┘
                         │ (merged stream)
                    AG-UI events → Frontend
                 (3 panels update simultaneously)
```

---

## 3.2 Register Sub-Agents as A2A Tools

Create `backend/orchestrator.py`:

```python
from google.adk.agents import LlmAgent
from google.adk.tools.agent_tool import AgentTool
from agents.planner_agent import planner_agent
from agents.coder_agent import coder_agent
from agents.explainer_agent import explainer_agent

orchestrator_agent = LlmAgent(
    name="OrchestratorAgent",
    model="gemini-2.0-flash",
    description="Coordinates Planner, Coder, and Explainer agents to fulfill a coding request.",
    instruction="""
You are an orchestrator for a multi-agent coding assistant.

When the user gives you a coding task:
1. Call the PlannerAgent tool with the task description.
2. Call the CoderAgent tool with the plan you received.
3. Call the ExplainerAgent tool with the code you received.

Always call all three agents. Pass outputs between them as described.
Do not generate code or plans yourself — delegate everything.
""",
    tools=[
        AgentTool(agent=planner_agent),
        AgentTool(agent=coder_agent),
        AgentTool(agent=explainer_agent),
    ],
)
```

---

## 3.3 FastAPI Entry Point with AG-UI

Create `backend/main.py`:

```python
import os
from dotenv import load_dotenv
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from google.adk.web import create_agui_handler
from orchestrator import orchestrator_agent

load_dotenv()

app = FastAPI(title="Multi-Agent Coding Assistant")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_methods=["*"],
    allow_headers=["*"],
)

# create_agui_handler wraps the ADK agent in an AG-UI compatible SSE endpoint
agui_handler = create_agui_handler(
    agent=orchestrator_agent,
    app_name="coding-assistant",
)

app.include_router(agui_handler, prefix="/api/agent")


@app.get("/health")
async def health():
    return {"status": "ok"}
```

---

## 3.4 AG-UI Event Flow

When the frontend connects to `/api/agent`, the AG-UI handler streams typed events:

| Event Type | When it fires | Contains |
|---|---|---|
| `RUN_STARTED` | Agent begins | run ID |
| `TEXT_MESSAGE_CHUNK` | Agent streams text | partial text |
| `CUSTOM` | Agent emits A2UI | `{ type: "a2ui", payload: [...] }` |
| `TOOL_CALL_START` | Sub-agent called via A2A | tool name |
| `TOOL_CALL_END` | Sub-agent response received | — |
| `RUN_FINISHED` | All agents complete | — |

The frontend subscribes to `CUSTOM` events where `type === "a2ui"` to feed each panel's renderer.

---

## 3.5 Run the Backend

```bash
cd backend
uvicorn main:app --reload --port 8000
```

Test the health endpoint:
```bash
curl http://localhost:8000/health
# {"status":"ok"}
```

Test the AG-UI endpoint (should return an SSE stream):
```bash
curl -N -X POST http://localhost:8000/api/agent/runs \
  -H "Content-Type: application/json" \
  -d '{"thread_id":"test-1","messages":[{"role":"user","content":"Build a FastAPI CRUD endpoint for a users table"}]}'
```

You should see a stream of `data: {...}` AG-UI events with A2UI payloads nested inside the `CUSTOM` events.

---

## 3.6 Parallel vs Sequential Agent Calls

By default, ADK calls sub-agents sequentially (Planner → Coder → Explainer). For a better demo, you can stream each agent's output as it arrives rather than waiting for all three to finish.

The `create_agui_handler` does this automatically — it forwards partial A2UI payloads from each sub-agent to the frontend as they stream, so all three panels start rendering immediately.

---

## Checkpoint

By the end of this module you should have:
- [x] `orchestrator.py` — wires 3 agents via `AgentTool` (A2A)
- [x] `main.py` — FastAPI app with AG-UI SSE endpoint at `/api/agent`
- [x] Backend running at `http://localhost:8000`
- [x] Verified streaming A2UI events via `curl`

---

**Next:** [Module 4 — Next.js Frontend with AG-UI + A2UI](04-nextjs-frontend.md)
