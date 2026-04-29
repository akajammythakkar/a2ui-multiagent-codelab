# Module 1 — Setup & Protocol Concepts

**Duration:** ~15 minutes  
**Goal:** Understand the 2026 agent protocol stack and scaffold the project.

---

## 1.1 The 2026 Agent Protocol Stack

Before writing any code, understand how the four protocols fit together:

```
┌─────────────────────────────────────────────┐
│              Next.js Frontend                │
│         (@ag-ui/client + @a2ui/react)        │
└──────────────────┬──────────────────────────┘
                   │  AG-UI (SSE / WebSocket)
                   │  transport layer
┌──────────────────▼──────────────────────────┐
│         FastAPI Orchestrator Agent           │
│              (Google ADK Python)             │
└──────┬───────────┬────────────┬─────────────┘
       │ A2A       │ A2A        │ A2A
┌──────▼──┐  ┌─────▼───┐  ┌────▼──────┐
│ Planner │  │  Coder  │  │ Explainer │
│  Agent  │  │  Agent  │  │   Agent   │
└──────┬──┘  └─────┬───┘  └────┬──────┘
       └───────────┴────────────┘
              A2UI JSON payloads
         (streamed back to frontend)
```

| Protocol | What it does | Analogy |
|---|---|---|
| **AG-UI** | Streams events between frontend and backend | HTTP/WebSocket transport |
| **A2A** | Lets agents call other agents | RPC between services |
| **A2UI** | Describes UI components as JSON | HTML, but for agents |
| **ADK** | Agent runtime that ties it together | Express.js for agents |

---

## 1.2 What is A2UI?

A2UI is a **declarative, JSONL-based UI protocol**. Instead of an agent returning:

```
"Here are 3 steps: 1. Create a router..."
```

It returns structured JSON:

```jsonl
{"id":"plan-header","component":{"Text":{"text":{"literalString":"Implementation Plan"},"usageHint":"h2"}}}
{"id":"step-1","component":{"ListItem":{"label":{"literalString":"Step 1: Create a FastAPI router"},"status":"pending"}}}
{"id":"step-2","component":{"ListItem":{"label":{"literalString":"Step 2: Add CRUD endpoints"},"status":"pending"}}}
```

The client renders these with its own trusted component catalog — **no arbitrary code execution**.

---

## 1.3 Project Structure

```
a2ui-multiagent-codelab/
├── backend/
│   ├── agents/
│   │   ├── planner_agent.py
│   │   ├── coder_agent.py
│   │   └── explainer_agent.py
│   ├── orchestrator.py
│   ├── main.py
│   └── requirements.txt
└── frontend/
    ├── app/
    │   ├── page.tsx
    │   └── api/
    │       └── agent/route.ts
    ├── components/
    │   ├── PlanPanel.tsx
    │   ├── CodePanel.tsx
    │   └── ExplainPanel.tsx
    └── package.json
```

---

## 1.4 Backend Setup

```bash
mkdir -p backend/agents && cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install google-adk fastapi uvicorn a2ui-python
```

Create `backend/requirements.txt`:

```txt
google-adk>=1.0.0
fastapi>=0.115.0
uvicorn[standard]>=0.30.0
a2ui-python>=0.9.0
python-dotenv>=1.0.0
```

Create `backend/.env`:

```env
GOOGLE_API_KEY=your_google_ai_studio_key_here
```

---

## 1.5 Frontend Setup

```bash
cd frontend
npx create-next-app@latest . --typescript --tailwind --app
npm install @ag-ui/client @a2ui/react @copilotkit/react-core
```

---

## 1.6 Verify Installations

**Backend:**
```bash
cd backend && python -c "import google.adk; import a2ui; print('ADK and A2UI ready')"
```

**Frontend:**
```bash
cd frontend && npm run build 2>&1 | tail -5
```

---

## Checkpoint

By the end of this module you should have:
- [x] Understood how AG-UI, A2A, and A2UI relate to each other
- [x] Scaffolded the `backend/` and `frontend/` directories
- [x] Installed all dependencies
- [x] A valid `GOOGLE_API_KEY` in `backend/.env`

---

**Next:** [Module 2 — Build the 3 Sub-Agents](02-build-sub-agents.md)
