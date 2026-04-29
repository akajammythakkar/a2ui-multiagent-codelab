# Module 5 — Live Demo & Extensions

**Duration:** ~10 minutes  
**Goal:** Run the complete app end-to-end, understand the "wow moments," and explore bonus extensions.

---

## 5.1 End-to-End Run

Make sure both servers are running:

```bash
# Terminal 1 — Backend
cd backend && uvicorn main:app --reload --port 8000

# Terminal 2 — Frontend
cd frontend && npm run dev
```

Open [http://localhost:3000](http://localhost:3000) and type:

> **"Build a FastAPI CRUD endpoint for a users table with PostgreSQL"**

Click **Build** and watch the three panels stream simultaneously:

| Panel | What you see |
|---|---|
| **Plan** | Step cards appear one by one as PlannerAgent streams |
| **Code** | Code blocks build up as CoderAgent streams |
| **Explanation** | Concept cards appear as ExplainerAgent streams |

All three panels update in real-time — the UI is entirely agent-generated JSON, with zero hardcoded component logic inside the agents.

---

## 5.2 The "Wow Moments" Explained

### No Hardcoded UI
The agents never write HTML, JSX, or CSS. They only emit JSON like:

```jsonl
{"id":"cb-1","component":{"CodeBlock":{"language":"python","filename":"routers/users.py","code":"@router.get('/users')\nasync def list_users(db: Session = Depends(get_db)):\n    return db.query(User).all()"}}}
```

The frontend maps that JSON to your real React components. Swap the renderer and the same agent works on Flutter or Android.

### Security by Design
Try asking the agent to output something outside its catalog, like a raw `<script>` tag or a `DangerousHTML` component. It can't — the `A2uiSchemaManager` restricts the LLM's output vocabulary to your trusted catalog only.

### Protocol Separation
You can replace the LLM (Gemini → Claude → GPT-4o) without touching the frontend. You can replace the frontend framework (React → Flutter) without touching the backend. Each layer is decoupled via open protocols.

---

## 5.3 Try These Prompts

| Prompt | What to observe |
|---|---|
| "Build a Redis cache wrapper in Python" | CoderAgent emits multiple CodeBlocks for different functions |
| "Create a React hook for fetching paginated data" | PlannerAgent generates TypeScript-aware steps |
| "Write a GitHub Actions CI pipeline for a Node.js app" | ExplainerAgent explains YAML concepts via ConceptCards |

---

## 5.4 Extension: Add a ReviewerAgent (Bonus)

Add a 4th agent that reviews the generated code for bugs and security issues.

`backend/agents/reviewer_agent.py`:

```python
from google.adk.agents import LlmAgent
from a2ui.adk import A2uiSchemaManager
from a2ui.catalogs import BasicCatalogProvider

REVIEWER_CATALOG = {
    "components": {
        "ReviewSummary": {
            "description": "Overall review verdict",
            "props": {
                "verdict": {"enum": ["approved", "needs_changes", "rejected"]},
                "summary": "string"
            }
        },
        "IssueCard": {
            "description": "A specific issue found in the code",
            "props": {
                "severity": {"enum": ["critical", "warning", "info"]},
                "title": "string",
                "description": "string",
                "line": "string"
            }
        }
    }
}

schema_manager = A2uiSchemaManager(
    catalog_provider=BasicCatalogProvider(REVIEWER_CATALOG)
)

reviewer_agent = LlmAgent(
    name="ReviewerAgent",
    model="gemini-2.0-flash",
    instruction=schema_manager.generate_system_prompt(
        role="You are a senior code reviewer focused on security and correctness.",
        workflow=(
            "Review the provided code. Output a ReviewSummary followed by IssueCards "
            "for each finding. Be concise. Use severity: critical for security issues, "
            "warning for correctness, info for style suggestions."
        ),
        ui_description="Code review report with severity-tagged issues.",
    ),
    description="Reviews generated code for bugs, security issues, and best practices.",
)
```

Add it to the orchestrator:

```python
from agents.reviewer_agent import reviewer_agent

orchestrator_agent = LlmAgent(
    ...
    tools=[
        AgentTool(agent=planner_agent),
        AgentTool(agent=coder_agent),
        AgentTool(agent=explainer_agent),
        AgentTool(agent=reviewer_agent),   # ← add this
    ],
    instruction="""
...
4. Call the ReviewerAgent tool with the code you received from CoderAgent.
""",
)
```

Add a `<ReviewPanel />` to the frontend using the same pattern as the other panels.

---

## 5.5 Extension: Deploy to Cloud Run

```bash
# Backend
cd backend
gcloud run deploy coding-assistant-api \
  --source . \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars GOOGLE_API_KEY=$GOOGLE_API_KEY

# Frontend — update the API URL in page.tsx to the Cloud Run URL, then:
cd frontend
npx vercel --prod
```

---

## 5.6 What You Built

```
┌─────────────────────────────────────────────────────┐
│                  Full Protocol Stack                 │
│                                                      │
│  Next.js ←──── AG-UI ────→ FastAPI (ADK)            │
│    │                          │                      │
│  @a2ui/react                  ├──A2A──► PlannerAgent │
│  renders JSON                 ├──A2A──► CoderAgent   │
│  components                   └──A2A──► ExplainerAgent│
│                                                      │
│  Protocols used: AG-UI · A2A · A2UI · ADK           │
└─────────────────────────────────────────────────────┘
```

You've built a real production-grade multi-agent app using the complete 2026 agentic stack — with live streaming, security-first UI rendering, and full protocol separation.

---

## Resources

- [A2UI Official Docs](https://a2ui.org/)
- [A2UI v0.9 Specification](https://a2ui.org/specification/v0.9-a2ui/)
- [A2UI Component Gallery](https://a2ui.org/reference/components/)
- [Google ADK Python](https://github.com/google/adk-python)
- [ADK A2UI Integration Guide](https://google.github.io/adk-docs/integrations/a2ui/)
- [AG-UI Protocol Docs](https://docs.ag-ui.com/)
- [CopilotKit AG-UI + A2UI Guide](https://www.copilotkit.ai/blog/build-with-googles-new-a2ui-spec-agent-user-interfaces-with-a2ui-ag-ui)
- [A2A Protocol](https://a2aprotocol.ai/)

---

**Congratulations — you've completed the codelab!**
