# 🤖 Stateful Multi-Agent AI Orchestration System

[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![LangGraph](https://img.shields.io/badge/LangGraph-State_Machine-blueviolet?style=for-the-badge)](https://python.langchain.com/docs/langgraph)
[![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactjs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![Celery](https://img.shields.io/badge/Celery-37B24D?style=for-the-badge&logo=celery&logoColor=white)](https://docs.celeryq.dev/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

A production-grade, stateful, and fully auditable **Multi-Agent AI Orchestration System** built using **LangGraph**, **FastAPI**, **Celery + Redis**, **PostgreSQL**, and **React**. 

This system enables autonomous AI agents (**Planner**, **Researcher**, and **Synthesizer**) to break down complex multi-step user prompts, execute typed custom tools asynchronously, log full thought-and-tool state histories to PostgreSQL, and stream real-time execution events directly to a web dashboard via WebSockets.

---

## 🎥 Project Demo

[![Watch the Multi-Agent AI Orchestration System Demo on YouTube](https://img.youtube.com/vi/4MThMby7vzM/maxresdefault.jpg)](https://youtu.be/4MThMby7vzM)

---

## 🎯 Problem Solved & Real-World Use Cases

Standard LLM integrations are typically **stateless, blocking, and opaque**: a single HTTP request waits for a monolithic prompt-response call, fails completely if an external API times out, and leaves no audit trail of how the model reached its conclusion.

This system solves those production bottlenecks by separating **planning**, **tool execution**, and **synthesis** into an observable state machine:
- **Real-Time Research & Executive Briefings:** Autonomously gathers live web/news data, structures findings, and streams progress to analysts.
- **Financial & Quantitative Triage:** Combines deterministic arithmetic evaluation (`ast.parse`) with market/trend context without risking LLM math hallucinations or `eval()` injection.
- **Travel & Operations Planning:** Pairs live meteorological lookups with activity/packing recommendations in an auditable, replayable timeline.

---

## 🖼️ System Architecture & Visual Overview

### 1. High-Level Architecture Diagram
![System Architecture Overview](assets/architecture_overview.jpg)

> **Why this matters:** Separating the **React UI (`:3000`)**, **FastAPI Gateway (`:8000`)**, **LangGraph Engine**, **Celery/Redis Queue**, and **PostgreSQL Audit Store** ensures that long-running AI reasoning never blocks HTTP clients. `POST /api/tasks` returns a `task_id` immediately while execution continues asynchronously.

### 2. Stateful Agentic Workflow Diagram (Why LangGraph?)
![Multi-Agent State Graph Workflow](assets/multi_agent_workflow.jpg)

> **Why LangGraph over free-form chat loops (e.g., AutoGen):** Instead of unpredictable agent-to-agent conversations, LangGraph models orchestration as an explicit `StateGraph` with a shared `AgentState` (`TypedDict`). Deterministic conditional routing (`should_continue`) guarantees the **Researcher** loops only across the **Planner's** defined steps before handing off to the **Synthesizer**.

### 3. Pydantic-Validated Tools & Multi-Tier Resilience
![Tool Resilience Tiers](assets/tool_resilience_tiers.jpg)

> **Graceful degradation under failure:** External APIs frequently rate-limit or time out. Every custom tool enforces strict **Pydantic** input schemas and cascades through **3 fallback tiers** (e.g., Brave Search → Tavily → contextual fallback; OpenWeather → dynamic forecast; `ast.parse` safe arithmetic evaluator instead of `eval()`)—returning descriptive text rather than crashing the graph.

### 4. Real-Time WebSocket Streaming & PostgreSQL Audit Replay
![WebSocket & Audit Flow](assets/websocket_audit_flow.jpg)

> **Solving cross-thread streaming & reconnects:** Because the LangGraph workflow runs in a background thread separate from FastAPI's main `asyncio` event loop, `ConnectionManager` uses `asyncio.run_coroutine_threadsafe` to push live events safely to connected browsers. On reconnect or page refresh, the endpoint replays historical `agent_events` from PostgreSQL and maintains connection health with a 15-second `ping`/`pong` heartbeat.

### 5. Docker Compose 5-Service Topology
![Docker Compose Topology](assets/docker_compose_topology.jpg)

> **Deterministic startup ordering:** In multi-container stacks, backend services often crash if they boot before PostgreSQL or Redis are ready. `docker-compose.yml` configures `pg_isready` and `redis-cli ping` healthchecks with `depends_on` conditions so `api` and `worker` only start once storage and messaging are healthy.

---

## 🧩 Agent Roles & Custom Toolset

| Component | Role / Responsibility |
| :--- | :--- |
| **Planner Agent** | Breaks the user prompt into a 2-to-3 step execution strategy. |
| **Researcher Agent** | Iteratively selects and invokes Pydantic-validated tools for each step. |
| **Synthesizer Agent** | Compiles all tool findings into a structured Markdown Executive Report. |
| `weather_tool` | Retrieves live weather forecasts with metric/imperial unit support. |
| `data_analysis_tool` | Performs `ast.parse` arithmetic evaluation, trend analysis, and news extraction. |
| `web_search_tool` | Queries live search providers with multi-tier fallback handling. |

---

## 📊 End-to-End System Data Flow

```mermaid
graph TD
    Client["React UI - Port 3000"] -->|1. POST /api/tasks| API["FastAPI Server - Port 8000"]
    Client <-->|2. WS /api/ws/task_id| API
    API -->|3. Persist TaskRun & AgentEvent| DB[("PostgreSQL Database")]
    API -->|4. Dispatch Workflow| Graph["LangGraph State Machine"]
    Graph -->|Planner Agent| Plan["Formulate Sub-steps"]
    Graph -->|Researcher Agent| Tools["Execute Tools via Celery"]
    Tools -->|5. Queue Task| Redis[("Redis Broker")]
    Redis -->|6. Consume Task| Worker["Celery Worker"]
    Worker -->|7. Return Result| Graph
    Graph -->|Synthesizer Agent| Output["Final Markdown Response"]
    Graph -->|8. Push Stream Events| API

    classDef frontend fill:#0c4a6e,stroke:#38bdf8,stroke-width:2px,color:#f8fafc
    classDef api fill:#134e4a,stroke:#2dd4bf,stroke-width:2px,color:#f8fafc
    classDef agent fill:#312e81,stroke:#a78bfa,stroke-width:2px,color:#f8fafc
    classDef worker fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#f8fafc
    classDef db fill:#451a03,stroke:#fbbf24,stroke-width:2px,color:#f8fafc
    classDef redis fill:#450a0a,stroke:#f87171,stroke-width:2px,color:#f8fafc

    class Client frontend
    class API api
    class Graph,Plan,Output agent
    class Tools,Worker worker
    class DB db
    class Redis redis
```

---

## 📂 Project Directory Structure

```text
Multi-Agent-Orchestration-System/
├── assets/                          # Visual architecture diagrams and documentation graphics
│   ├── architecture_overview.jpg    # System architectural overview diagram
│   ├── multi_agent_workflow.jpg     # Agent state graph workflow diagram
│   ├── tool_resilience_tiers.jpg    # Pydantic validation & 3-tier fallback flow
│   ├── websocket_audit_flow.jpg     # WebSocket streaming, heartbeat & DB replay
│   └── docker_compose_topology.jpg  # 5-service Docker Compose network & healthchecks
├── backend/
│   ├── app/
│   │   ├── agents/                  # LangGraph state machine, agent nodes, & state schema
│   │   │   ├── state.py             # AgentState TypedDict schema definition
│   │   │   ├── nodes.py             # Planner, Researcher, and Synthesizer node implementations
│   │   │   ├── graph.py             # LangGraph state graph compilation & routing
│   │   │   ├── prompts.py           # System prompts for all agents
│   │   │   └── events.py            # Event logger for DB persistence & WebSockets
│   │   ├── api/                     # FastAPI routes & WebSocket endpoints
│   │   │   ├── endpoints.py         # REST API (/api/tasks, /api/tasks/{id})
│   │   │   └── websockets.py        # Real-time WebSocket connection manager (/api/ws/{id})
│   │   ├── db/                      # Database configuration & SQLAlchemy models
│   │   │   ├── database.py          # PostgreSQL session management & engine
│   │   │   └── models.py            # TaskRun & AgentEvent database models
│   │   ├── tasks/                   # Celery asynchronous background tasks
│   │   │   └── tasks.py             # Celery tool task definitions (@celery_app.task)
│   │   ├── tools/                   # Pydantic-validated custom tool modules
│   │   │   ├── weather.py           # weather_tool implementation
│   │   │   ├── data_analyzer.py     # data_analysis_tool (math, trends, news)
│   │   │   └── web_search.py        # web_search_tool implementation
│   │   ├── worker/                  # Celery worker application configuration
│   │   │   └── celery_app.py        # Celery app initialization with Redis broker
│   │   ├── config.py                # Environment configuration settings
│   │   └── main.py                  # FastAPI application entry point
│   ├── Dockerfile                   # Backend Docker container specification
│   └── requirements.txt             # Python dependencies
├── frontend/                        # React + TypeScript UI Frontend
│   ├── src/
│   │   ├── components/              # UI Navbar, TaskForm, Timeline, & FinalResultCard
│   │   ├── hooks/                   # useAgentWebSocket hook for live streaming
│   │   ├── App.tsx                  # Main React application shell
│   │   └── types.ts                 # TypeScript type definitions
│   └── Dockerfile                   # Frontend Docker container specification
├── docker-compose.yml               # Multi-container orchestrator configuration
├── EVALUATION.md                    # Deep-dive system evaluation & comparison docs
└── README.md                        # Primary project documentation
```

---

## 🛠️ Quickstart Guide

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed on your machine.

### Spin Up the Complete Stack (Single Command)

```bash
docker compose up --build
```

### Access System Services

| Service | Location / URL | Description |
| :--- | :--- | :--- |
| **React UI Dashboard** | [http://localhost:3000](http://localhost:3000) | Main user interface with real-time trace timeline |
| **FastAPI REST API Docs** | [http://localhost:8000/docs](http://localhost:8000/docs) | Swagger API documentation & OpenAPI schema |
| **PostgreSQL Database** | `localhost:5432` (`orchestrator_db`) | Audit persistence store (`task_runs` & `agent_events`) |
| **Redis Message Broker** | `localhost:6379` | Celery task queue & event broker |

---

## 📡 REST API & WebSocket Specifications

### 1. Initiate Workflow Task
- **Endpoint**: `POST /api/tasks`
- **Request Body**:
  ```json
  {
    "prompt": "What is the current weather in Tokyo, and based on that, what should I pack for a 3-day trip?"
  }
  ```
- **Response** (`201 Created`):
  ```json
  {
    "task_id": "c9b8a7f6-1234-5678-9abc-def012345678",
    "status": "PENDING"
  }
  ```

### 2. Real-Time WebSocket Event Stream
- **Endpoint**: `WS /api/ws/{task_id}`
- **Sample Event Payload**:
  ```json
  {
    "task_id": "c9b8a7f6-1234-5678-9abc-def012345678",
    "event_type": "AGENT_THOUGHT",
    "agent": "Planner",
    "payload": {
      "thought": "Formulated a 3-step dynamic execution plan.",
      "plan": [
        "Look up meteorological conditions for Tokyo using Weather Tool",
        "Search local activity recommendations for Tokyo",
        "Synthesize custom packing strategy for Tokyo"
      ]
    },
    "timestamp": "2026-09-09T18:00:00Z"
  }
  ```

### 3. Retrieve Task Audit History
- **Endpoint**: `GET /api/tasks/{task_id}`
- **Response**: Full task record including prompt, status, final output, and ordered event sequence.

---

## 💾 PostgreSQL Audit Database Schema

```sql
-- Macro Task Runs Table
CREATE TABLE task_runs (
    id VARCHAR PRIMARY KEY,
    prompt TEXT NOT NULL,
    status VARCHAR NOT NULL,
    final_result TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Micro Agent Life Cycle Events Table
CREATE TABLE agent_events (
    id VARCHAR PRIMARY KEY,
    task_id VARCHAR REFERENCES task_runs(id) ON DELETE CASCADE,
    agent_name VARCHAR NOT NULL,
    event_type VARCHAR NOT NULL,
    payload JSONB NOT NULL,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 📖 Deep-Dive System Evaluation

For complete architectural comparisons between **LangGraph vs. AutoGen**, detailed agent prompts, and Pydantic tool schema definitions, refer to [EVALUATION.md](EVALUATION.md).

---

## 🔭 Architectural Trade-offs & Future Roadmap

- **Async Database Replay:** Replace the synchronous `SyncSessionLocal()` query during WebSocket reconnect hydration with SQLAlchemy `AsyncSession` to prevent blocking the event loop under high concurrency.
- **Distributed Tool Dispatch:** Route long-running tool calls inside `researcher_node` through Celery's `.delay()` queue rather than in-process execution for horizontal worker scaling.
- **Reverse Proxy & TLS:** Replace the explicit `:8000` WebSocket port in `useAgentWebSocket.ts` with relative `/api/ws/{task_id}` paths behind an Nginx/Vite reverse proxy for production `wss://` termination.
- **Production Hardening:** Add Alembic schema migrations, automated Pytest + Testcontainers integration tests, and LangGraph human-in-the-loop interruption breakpoints before high-impact tool calls.
