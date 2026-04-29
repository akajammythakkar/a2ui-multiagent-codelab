# Module 2 — Build the 3 Sub-Agents (ADK + A2UI)

**Duration:** ~20 minutes  
**Goal:** Build PlannerAgent, CoderAgent, and ExplainerAgent using Google ADK Python, each outputting A2UI component JSON.

---

## 2.1 How Each Agent Uses A2UI

Each agent has a **component catalog** — a list of UI components it is allowed to emit. The ADK's `A2uiSchemaManager` generates a system prompt that teaches the LLM to output valid A2UI JSON for that catalog.

```
Agent receives task
      │
      ▼
A2uiSchemaManager generates system prompt
(tells LLM: "you may only use these components")
      │
      ▼
LLM streams JSONL A2UI payload
      │
      ▼
A2UI validator checks output against catalog
      │
      ▼
Valid A2UI parts forwarded via A2A / AG-UI
```

---

## 2.2 PlannerAgent

Create `backend/agents/planner_agent.py`:

```python
from google.adk.agents import LlmAgent
from a2ui.adk import A2uiSchemaManager
from a2ui.catalogs import BasicCatalogProvider

PLANNER_CATALOG = {
    "components": {
        "PlanHeader": {
            "description": "Title header for a plan",
            "props": {"title": "string", "subtitle": "string"}
        },
        "StepItem": {
            "description": "A single step in the plan",
            "props": {
                "id": "string",
                "label": "string",
                "description": "string",
                "status": {"enum": ["pending", "in_progress", "done"]}
            }
        },
        "StepList": {
            "description": "Ordered list of StepItems",
            "props": {
                "children": {"type": "array", "items": "StepItem"}
            }
        }
    }
}

schema_manager = A2uiSchemaManager(
    catalog_provider=BasicCatalogProvider(PLANNER_CATALOG)
)

system_prompt = schema_manager.generate_system_prompt(
    role="You are a software planning expert.",
    workflow=(
        "Given a coding task, break it into 3–6 clear implementation steps. "
        "Output ONLY valid A2UI JSON using the components in your catalog. "
        "Start with a PlanHeader, then a StepList containing StepItems."
    ),
    ui_description="A visual step-by-step plan with status indicators.",
)

planner_agent = LlmAgent(
    name="PlannerAgent",
    model="gemini-2.0-flash",
    instruction=system_prompt,
    description="Breaks a coding task into an ordered implementation plan.",
)
```

---

## 2.3 CoderAgent

Create `backend/agents/coder_agent.py`:

```python
from google.adk.agents import LlmAgent
from a2ui.adk import A2uiSchemaManager
from a2ui.catalogs import BasicCatalogProvider

CODER_CATALOG = {
    "components": {
        "CodeBlock": {
            "description": "Syntax-highlighted code snippet",
            "props": {
                "language": "string",
                "filename": "string",
                "code": "string"
            }
        },
        "SectionHeader": {
            "description": "Section label above a code block",
            "props": {"label": "string"}
        },
        "InfoBadge": {
            "description": "Small badge for metadata like file path or package",
            "props": {"text": "string", "variant": {"enum": ["info", "warning", "success"]}}
        }
    }
}

schema_manager = A2uiSchemaManager(
    catalog_provider=BasicCatalogProvider(CODER_CATALOG)
)

system_prompt = schema_manager.generate_system_prompt(
    role="You are a senior software engineer writing clean, production-ready code.",
    workflow=(
        "Given a list of implementation steps, write the corresponding code. "
        "Output ONLY valid A2UI JSON. Use SectionHeader before each CodeBlock. "
        "Add InfoBadge components for file paths or important notes."
    ),
    ui_description="Code sections with syntax highlighting and contextual badges.",
)

coder_agent = LlmAgent(
    name="CoderAgent",
    model="gemini-2.0-flash",
    instruction=system_prompt,
    description="Writes implementation code for each step of a plan.",
)
```

---

## 2.4 ExplainerAgent

Create `backend/agents/explainer_agent.py`:

```python
from google.adk.agents import LlmAgent
from a2ui.adk import A2uiSchemaManager
from a2ui.catalogs import BasicCatalogProvider

EXPLAINER_CATALOG = {
    "components": {
        "ConceptCard": {
            "description": "Card explaining a concept or code decision",
            "props": {
                "title": "string",
                "body": "string",
                "icon": {"enum": ["lightbulb", "info", "warning", "check"]}
            }
        },
        "KeyPoint": {
            "description": "Highlighted key takeaway",
            "props": {"text": "string"}
        },
        "Divider": {
            "description": "Visual separator between explanation sections",
            "props": {}
        }
    }
}

schema_manager = A2uiSchemaManager(
    catalog_provider=BasicCatalogProvider(EXPLAINER_CATALOG)
)

system_prompt = schema_manager.generate_system_prompt(
    role="You are a developer educator explaining code clearly.",
    workflow=(
        "Given the generated code, explain the key decisions and concepts. "
        "Output ONLY valid A2UI JSON. Use ConceptCards for each major concept, "
        "KeyPoints for important takeaways, and Dividers between sections."
    ),
    ui_description="Explanation cards with key points, readable by junior developers.",
)

explainer_agent = LlmAgent(
    name="ExplainerAgent",
    model="gemini-2.0-flash",
    instruction=system_prompt,
    description="Explains the generated code with concept cards and key points.",
)
```

---

## 2.5 Test an Agent Locally

Before wiring up the orchestrator, verify one agent works:

```python
# backend/test_planner.py
import asyncio
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService
from agents.planner_agent import planner_agent

async def test():
    session_service = InMemorySessionService()
    runner = Runner(
        agent=planner_agent,
        app_name="test",
        session_service=session_service
    )
    session = await session_service.create_session(app_name="test", user_id="dev")

    from google.adk.types import Content, Part
    user_msg = Content(role="user", parts=[Part(text="Build a FastAPI CRUD endpoint for a users table")])

    async for event in runner.run_async(
        user_id="dev",
        session_id=session.id,
        new_message=user_msg
    ):
        if event.content:
            for part in event.content.parts:
                print(part.text)

asyncio.run(test())
```

Run it:
```bash
cd backend && python test_planner.py
```

You should see A2UI JSONL streaming to the terminal with `PlanHeader` and `StepList` components.

---

## Checkpoint

By the end of this module you should have:
- [x] `planner_agent.py` — outputs `StepList` A2UI JSON
- [x] `coder_agent.py` — outputs `CodeBlock` A2UI JSON
- [x] `explainer_agent.py` — outputs `ConceptCard` A2UI JSON
- [x] Tested one agent locally and seen A2UI JSONL output

---

**Next:** [Module 3 — Orchestrator with A2A Protocol](03-orchestrator-a2a.md)
