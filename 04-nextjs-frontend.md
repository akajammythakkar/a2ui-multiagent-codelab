# Module 4 — Next.js Frontend with AG-UI + A2UI

**Duration:** ~20 minutes  
**Goal:** Build the 3-panel Next.js UI that connects to the backend via AG-UI and renders each agent's output live using A2UI.

---

## 4.1 Frontend Architecture

```
app/page.tsx
│
├── useAgentStream()         ← AG-UI hook (talks to /api/agent)
│     │
│     ├── onA2uiEvent("planner") → PlanPanel state
│     ├── onA2uiEvent("coder")   → CodePanel state
│     └── onA2uiEvent("explainer") → ExplainPanel state
│
├── <PlanPanel />            ← renders A2UI StepList components
├── <CodePanel />            ← renders A2UI CodeBlock components
└── <ExplainPanel />         ← renders A2UI ConceptCard components
        │
        └── <A2uiRenderer catalog={...} stream={...} />
```

---

## 4.2 Component Catalog (Frontend)

The frontend defines the same catalogs as the backend — this is the **security contract**. The agent can only render what the client's catalog allows.

Create `frontend/lib/catalogs.ts`:

```typescript
import { ComponentCatalog } from "@a2ui/react";

export const plannerCatalog: ComponentCatalog = {
  PlanHeader: ({ title, subtitle }) => (
    <div className="mb-4">
      <h2 className="text-xl font-bold text-blue-600">{title}</h2>
      {subtitle && <p className="text-sm text-gray-500">{subtitle}</p>}
    </div>
  ),
  StepItem: ({ label, description, status }) => (
    <div className="flex items-start gap-3 p-3 border rounded-lg mb-2">
      <span className={`mt-1 w-2 h-2 rounded-full flex-shrink-0 ${
        status === "done" ? "bg-green-500" :
        status === "in_progress" ? "bg-yellow-400" : "bg-gray-300"
      }`} />
      <div>
        <p className="font-medium text-sm">{label}</p>
        {description && <p className="text-xs text-gray-500 mt-1">{description}</p>}
      </div>
    </div>
  ),
  StepList: ({ children }) => <div className="space-y-1">{children}</div>,
};

export const coderCatalog: ComponentCatalog = {
  SectionHeader: ({ label }) => (
    <p className="text-xs font-semibold text-gray-400 uppercase tracking-widest mt-4 mb-1">{label}</p>
  ),
  CodeBlock: ({ language, filename, code }) => (
    <div className="rounded-lg overflow-hidden border border-gray-700 mb-3">
      <div className="bg-gray-800 px-3 py-1 text-xs text-gray-400 flex justify-between">
        <span>{filename}</span>
        <span>{language}</span>
      </div>
      <pre className="bg-gray-900 text-green-300 text-xs p-4 overflow-x-auto">
        <code>{code}</code>
      </pre>
    </div>
  ),
  InfoBadge: ({ text, variant }) => (
    <span className={`inline-block text-xs px-2 py-1 rounded-full mr-2 mb-2 ${
      variant === "warning" ? "bg-yellow-100 text-yellow-800" :
      variant === "success" ? "bg-green-100 text-green-800" :
      "bg-blue-100 text-blue-800"
    }`}>{text}</span>
  ),
};

export const explainerCatalog: ComponentCatalog = {
  ConceptCard: ({ title, body, icon }) => (
    <div className="border rounded-xl p-4 mb-3 bg-white shadow-sm">
      <div className="flex items-center gap-2 mb-2">
        <span className="text-lg">{
          icon === "lightbulb" ? "💡" : icon === "warning" ? "⚠️" :
          icon === "check" ? "✅" : "ℹ️"
        }</span>
        <h3 className="font-semibold text-sm">{title}</h3>
      </div>
      <p className="text-sm text-gray-600">{body}</p>
    </div>
  ),
  KeyPoint: ({ text }) => (
    <div className="bg-yellow-50 border-l-4 border-yellow-400 px-4 py-2 mb-2 text-sm">{text}</div>
  ),
  Divider: () => <hr className="my-4 border-gray-200" />,
};
```

---

## 4.3 The Three Panel Components

Create `frontend/components/PlanPanel.tsx`:

```typescript
"use client";
import { A2uiRenderer } from "@a2ui/react";
import { plannerCatalog } from "@/lib/catalogs";

interface Props {
  stream: object[];
  isLoading: boolean;
}

export function PlanPanel({ stream, isLoading }: Props) {
  return (
    <div className="flex-1 border rounded-xl p-4 bg-gray-50 min-h-[400px]">
      <h2 className="font-bold text-blue-700 mb-3">Plan</h2>
      {isLoading && stream.length === 0 && (
        <p className="text-sm text-gray-400 animate-pulse">PlannerAgent thinking...</p>
      )}
      <A2uiRenderer catalog={plannerCatalog} components={stream} />
    </div>
  );
}
```

Create `frontend/components/CodePanel.tsx`:

```typescript
"use client";
import { A2uiRenderer } from "@a2ui/react";
import { coderCatalog } from "@/lib/catalogs";

interface Props {
  stream: object[];
  isLoading: boolean;
}

export function CodePanel({ stream, isLoading }: Props) {
  return (
    <div className="flex-1 border rounded-xl p-4 bg-gray-900 min-h-[400px]">
      <h2 className="font-bold text-green-400 mb-3">Code</h2>
      {isLoading && stream.length === 0 && (
        <p className="text-sm text-gray-500 animate-pulse">CoderAgent writing...</p>
      )}
      <A2uiRenderer catalog={coderCatalog} components={stream} />
    </div>
  );
}
```

Create `frontend/components/ExplainPanel.tsx`:

```typescript
"use client";
import { A2uiRenderer } from "@a2ui/react";
import { explainerCatalog } from "@/lib/catalogs";

interface Props {
  stream: object[];
  isLoading: boolean;
}

export function ExplainPanel({ stream, isLoading }: Props) {
  return (
    <div className="flex-1 border rounded-xl p-4 bg-white min-h-[400px]">
      <h2 className="font-bold text-purple-700 mb-3">Explanation</h2>
      {isLoading && stream.length === 0 && (
        <p className="text-sm text-gray-400 animate-pulse">ExplainerAgent analyzing...</p>
      )}
      <A2uiRenderer catalog={explainerCatalog} components={stream} />
    </div>
  );
}
```

---

## 4.4 Main Page

Create `frontend/app/page.tsx`:

```typescript
"use client";
import { useState } from "react";
import { useAgentStream } from "@ag-ui/client";
import { PlanPanel } from "@/components/PlanPanel";
import { CodePanel } from "@/components/CodePanel";
import { ExplainPanel } from "@/components/ExplainPanel";

export default function Home() {
  const [task, setTask] = useState("");
  const [planStream, setPlanStream] = useState<object[]>([]);
  const [codeStream, setCodeStream] = useState<object[]>([]);
  const [explainStream, setExplainStream] = useState<object[]>([]);

  const { run, isRunning, reset } = useAgentStream({
    url: "http://localhost:8000/api/agent",
    onCustomEvent: (event) => {
      if (event.type !== "a2ui") return;
      const { agent, components } = event.payload;
      if (agent === "PlannerAgent") setPlanStream((p) => [...p, ...components]);
      if (agent === "CoderAgent") setCodeStream((p) => [...p, ...components]);
      if (agent === "ExplainerAgent") setExplainStream((p) => [...p, ...components]);
    },
  });

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!task.trim()) return;
    reset();
    setPlanStream([]);
    setCodeStream([]);
    setExplainStream([]);
    await run([{ role: "user", content: task }]);
  };

  return (
    <main className="min-h-screen bg-gray-100 p-6">
      <div className="max-w-7xl mx-auto">
        <h1 className="text-2xl font-bold text-center mb-6">
          Multi-Agent Coding Assistant
        </h1>
        <p className="text-center text-sm text-gray-500 mb-6">
          Powered by A2A · AG-UI · A2UI · Google ADK
        </p>

        <form onSubmit={handleSubmit} className="flex gap-3 mb-6">
          <input
            className="flex-1 border rounded-lg px-4 py-2 text-sm shadow-sm"
            placeholder="Describe what you want to build, e.g. 'FastAPI CRUD for a users table'"
            value={task}
            onChange={(e) => setTask(e.target.value)}
            disabled={isRunning}
          />
          <button
            type="submit"
            disabled={isRunning || !task.trim()}
            className="bg-blue-600 text-white px-6 py-2 rounded-lg text-sm font-medium disabled:opacity-50"
          >
            {isRunning ? "Running..." : "Build"}
          </button>
        </form>

        <div className="grid grid-cols-3 gap-4">
          <PlanPanel stream={planStream} isLoading={isRunning} />
          <CodePanel stream={codeStream} isLoading={isRunning} />
          <ExplainPanel stream={explainStream} isLoading={isRunning} />
        </div>
      </div>
    </main>
  );
}
```

---

## 4.5 Run the Frontend

```bash
cd frontend && npm run dev
```

Open [http://localhost:3000](http://localhost:3000). You should see the 3-panel layout. Make sure the backend is also running on port 8000.

---

## Checkpoint

By the end of this module you should have:
- [x] `frontend/lib/catalogs.ts` — trusted component catalogs for all 3 panels
- [x] `PlanPanel`, `CodePanel`, `ExplainPanel` components wired to A2UI renderer
- [x] `app/page.tsx` — 3-panel layout with AG-UI stream hook
- [x] App running at `http://localhost:3000`

---

**Next:** [Module 5 — Live Demo & Extensions](05-live-demo-extensions.md)
