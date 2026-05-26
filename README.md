# 🤖 Autonomous PM Agent — LLM-Powered Jira Automation

> **Natural language → multi-step Jira actions, automated sprint analysis, and AI-driven project health reports — all through a single FastAPI endpoint.**

---

## 📌 What This Is

A production-grade multi-agent system that lets you manage an entire Jira project using plain English. You type a command; the orchestrator breaks it into a plan; specialized agents execute each step autonomously.

**Example prompt:**
```
"There is a critical production bug — site is down. Create a ticket, add it to the active sprint, and assign it to Bob immediately."
```

**What happens automatically:**
1. `ActionAgent` parses the prompt → structured JSON execution plan
2. `JiraManagerAgent` creates the Bug ticket → gets the new issue key
3. `JiraManagerAgent` moves it to the active sprint
4. `JiraManagerAgent` assigns it to Bob
5. `NotificationAgent` sends an alert confirming execution

All in one API call.

---

## 🏗️ Architecture

```
User Prompt (natural language)
        │
        ▼
┌───────────────────┐
│   FastAPI API     │  POST /execute-prompt
│   (endpoints.py)  │  POST /analyze-project
│                   │  GET  /project-health-report
└────────┬──────────┘
         │
         ▼
┌────────────────────────┐
│   ActionAgent          │  Parses NL prompt → JSON execution plan
│   (LangChain + GPT-4)  │  Supports 12 action types
└────────┬───────────────┘
         │  plan = [step1, step2, step3 ...]
         ▼
┌──────────────────────────────────────────┐
│         OrchestratorAgent                │
│  Executes each step, manages context     │
│  (e.g. NEW_ISSUE_KEY memory between      │
│   create → assign → transition)          │
└──┬──────────┬──────────┬─────────────────┘
   │          │          │
   ▼          ▼          ▼
┌──────┐ ┌────────┐ ┌──────────────────────┐
│Jira  │ │Estima- │ │ AssigneeRecommend-   │
│Mgr   │ │tion    │ │ ationAgent           │
│Agent │ │Agent   │ │ (Skill-based match)  │
└──────┘ └────────┘ └──────────────────────┘
   │
   ▼
┌─────────────────────────────┐
│  ProblemIdentificationAgent │  Proactive risk detection
│  ReportingAgent             │  Console + structured reports
│  NotificationAgent          │  Execution alerts
└─────────────────────────────┘
```

---

## 🤖 Agent Roster (8 Specialized Agents)

| Agent | Responsibility |
|---|---|
| `ActionAgent` | Converts natural language into a structured multi-step JSON plan using GPT-4 + LangChain |
| `OrchestratorAgent` | Executes the plan step-by-step, passing context (e.g. new issue key) between steps |
| `JiraManagerAgent` | All Jira CRUD — create issues, assign, transition, manage sprints |
| `EstimationAgent` | Uses GPT-4 with Fibonacci-sequence prompting to estimate story points per ticket |
| `AssigneeRecommendationAgent` | Matches task requirements to team member skills for intelligent assignment |
| `ProblemIdentificationAgent` | Scans open tickets for stalls, developer overload, scope creep, priority mismatches |
| `ReportingAgent` | Generates structured analysis reports from the full issue set |
| `NotificationAgent` | Sends alerts on plan execution completion |

---

## ⚡ Supported Actions (12 via Natural Language)

```
create_issue          → Create Story / Bug / Task / Epic
assign_issue          → Assign to team member by name
transition_issue      → Move to "In Progress", "Done", etc.
update_issue_parent   → Link issue to parent Epic
move_issues_to_active_sprint
create_sprint
move_issues_to_sprint_by_id
start_sprint_by_id
start_sprint_by_name
complete_sprint
generate_analysis_report   → Story points + assignee recommendations for all open issues
generate_health_report     → Proactive risk detection report
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| API Framework | FastAPI + Uvicorn |
| LLM | OpenAI GPT-4 (via `langchain-openai`) |
| Agent Framework | LangChain + LangGraph |
| Output Parsing | LangChain `JsonOutputParser`, `StrOutputParser` |
| Jira Integration | `jira` Python SDK |
| Data Validation | Pydantic v2 |
| Language | Python 3.8+ |

---

## 🚀 Getting Started

### 1. Clone & install
```bash
git clone https://github.com/yourusername/autonomous-pm-agent
cd autonomous-pm-agent
pip install -r requirements.txt
```

### 2. Configure environment
```bash
cp .env.example .env
```

Edit `.env`:
```env
OPENAI_API_KEY=sk-...
JIRA_URL=https://your-domain.atlassian.net
JIRA_EMAIL=you@example.com
JIRA_API_TOKEN=ATATT3x...
JIRA_PROJECT_KEY=PROJ
JIRA_BOARD_ID=1
```

### 3. Run the server
```bash
uvicorn app.main:app --reload
```

### 4. Open the interactive API docs
```
http://localhost:8000/docs
```

---

## 📡 API Examples

### Execute a natural language command
```bash
POST /execute-prompt
Content-Type: application/json

{
  "prompt": "Create a sprint called 'Release v2', add PROJ-12 and PROJ-15 to it, then start it."
}
```

**Response:**
```json
{
  "status": "success",
  "plan_executed": [
    {"action": "create_sprint", "status": "success", "details": {"id": 42, "name": "Release v2"}},
    {"action": "move_issues_to_sprint_by_id", "status": "success"},
    {"action": "start_sprint_by_id", "status": "success"}
  ]
}
```

### Get AI story point estimates + assignee recommendations for all open issues
```bash
POST /analyze-project
```

### Get proactive project health report
```bash
GET /project-health-report
```
Returns analysis of: stalled tickets (>7 days), developer overload (>3 tickets in progress), scope creep (>10 comments on a Story), priority mismatches (High bugs in "To Do").

---

## 💡 Key Engineering Decisions

**Context passing between steps** — The orchestrator maintains a `context` dict. When `create_issue` returns a new key, it's stored as `NEW_ISSUE_KEY` and automatically substituted into subsequent steps (`assign_issue`, `transition_issue`) in the same plan — enabling true multi-step automation from a single prompt.

**Dynamic API key injection** — The `/execute-prompt` endpoint accepts the OpenAI key via headers (`X-OpenAI-Api-Key`), request body, or env vars — with a deep-scan fallback that recursively searches nested request fields. Designed for multi-tenant SaaS platforms.

**Offline mode** — If the Jira client can't connect, the system returns the generated execution plan (rather than failing) so it can be executed externally by a platform orchestrator.

---

## 📁 Project Structure

```
autonomous-pm-agent/
├── agents/
│   ├── action_agent.py              # NL → JSON plan parser
│   ├── assignee_recommendation_agent.py
│   ├── estimation_agent.py          # Fibonacci story point estimator
│   ├── jira_manager_agent.py        # All Jira CRUD operations
│   ├── jira_ingestion_agent.py
│   ├── notification_agent.py
│   ├── problem_identification_agent.py  # Health report generator
│   └── reporting_agent.py
├── api/
│   └── endpoints.py                 # FastAPI route handlers
├── app/
│   └── main.py                      # FastAPI app init
├── core/
│   └── orchestrator_agent.py        # Plan execution engine
├── models/
│   └── schemas.py                   # Pydantic request/response models
├── utils/
│   └── llm_client.py               # LLM initialization
├── requirements.txt
└── .env
```

---

## 🔒 Note on Company IP

This is a sanitized open-source version of a system built in production. Internal Jira credentials, proprietary data, and client-specific configurations have been removed. The architecture, agent design, and prompt engineering patterns are original work.

---

*Built with LangChain · LangGraph · FastAPI · OpenAI · Jira SDK*
