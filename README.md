# Autonomous AI Agent

A production-shaped **Plan → Execute → Evaluate → Replan** agent built with:

| Component   | Technology                          |
|-------------|-------------------------------------|
| Orchestration | **LangGraph** (StateGraph)        |
| LLM         | **Claude** (Anthropic via `langchain-anthropic`) |
| API         | **FastAPI**                         |
| State / checkpoints | **Redis** (`langgraph-checkpoint-redis`) |
| Packaging   | **Docker** + docker-compose         |

The agent accepts a high-level goal, breaks it into steps, calls tools in a loop, evaluates intermediate results, and continues until the goal is satisfied or a replan budget is exhausted. It then returns a final report.

---

## Architecture

```
┌─────────────┐
│   Planner   │  ← structured plan (3–12 steps)
└──────┬──────┘
       ▼
┌─────────────┐     pending steps?
│  Executor   │◄────────────────┐
│ (ReAct +    │                 │
│  tools)     │─────────────────┘
└──────┬──────┘
       ▼  (no pending steps)
┌─────────────┐
│ Evaluator   │  ← goal_achieved? confidence? missing?
└──────┬──────┘
       │
   ┌───┴───┐
   ▼       ▼
Replanner  Finish → final report
   │
   └──► Executor (new steps)
```

**Tools available to the executor**

- `web_search` – DuckDuckGo search
- `fetch_url` – read a page
- `calculate` – safe math (numexpr)
- `write_report` – emit a structured section
- `current_datetime`

---

## Quick start

### 1. Prerequisites

- Docker & Docker Compose
- An Anthropic API key

### 2. Configure

```bash
cp .env.example .env
# Edit .env and set ANTHROPIC_API_KEY=sk-ant-...
```

### 3. Run

```bash
docker compose up --build
```

API: http://localhost:8000  
Interactive docs: http://localhost:8000/docs  
RedisInsight: http://localhost:8001

### 4. Submit a goal

```bash
curl -X POST http://localhost:8000/run \
  -H "Content-Type: application/json" \
  -d '{
    "goal": "Research the top 3 open-source vector databases in 2026 and write a short comparison report covering license, scalability, and typical use cases."
  }'
```

Response includes:

- `thread_id` – use with `GET /status/{thread_id}` (when Redis is up)
- `plan` – the steps that were generated
- `past_steps` – observations from each step
- `evaluation` – confidence, feedback, missing items
- `response` – the final report

---

## Local development (without Docker)

```bash
python -m venv .venv
source .venv/bin/activate   # or .venv\Scripts\activate on Windows
pip install -r requirements.txt

# Start Redis (example)
docker run -d --name redis -p 6379:6379 redis/redis-stack:latest

export ANTHROPIC_API_KEY=sk-ant-...
export REDIS_URL=redis://localhost:6379/0

uvicorn app.main:app --reload --port 8000
```

### One-off CLI run

```python
from app.agent import run_agent

result = run_agent("Summarize the main features of LangGraph in 2026")
print(result["response"])
```

---

## Configuration

| Variable              | Default                          | Description                    |
|-----------------------|----------------------------------|--------------------------------|
| `ANTHROPIC_API_KEY`   | —                                | Required                       |
| `ANTHROPIC_MODEL`     | `claude-sonnet-4-5-20250929`     | Claude model id                |
| `REDIS_URL`           | `redis://localhost:6379/0`       | Checkpointer connection        |
| `LOG_LEVEL`           | `INFO`                           | Logging level                  |

Agent limits (in `app/config.py`):

- `max_plan_steps` = 12  
- `max_replan_iterations` = 6  
- `recursion_limit` = 50  

---

## API

| Method | Path                  | Description                          |
|--------|-----------------------|--------------------------------------|
| GET    | `/health`             | Liveness + model/redis status        |
| POST   | `/run`                | Run agent to completion on a goal    |
| GET    | `/status/{thread_id}` | Latest checkpointed state (Redis)    |
| GET    | `/docs`               | OpenAPI UI                           |

**POST /run body**

```json
{
  "goal": "string",
  "thread_id": "optional-uuid-for-resume"
}
```

---

## Project layout

```
autonomous-agent/
├── app/
│   ├── __init__.py
│   ├── main.py          # FastAPI routes + lifespan
│   ├── agent.py         # LangGraph graph (plan/execute/eval/replan)
│   ├── state.py         # TypedDict + Pydantic models
│   ├── tools.py         # web_search, calculate, …
│   └── config.py        # Settings
├── tests/
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── .env.example
└── README.md
```

---

## Design notes

1. **Explicit control flow** – Every transition is a node or conditional edge; easy to debug and extend.
2. **Structured outputs** – Planner, evaluator and replanner use Pydantic models via `with_structured_output` for reliable parsing.
3. **Bounded loops** – Per-step tool rounds, max plan steps, and max replan iterations prevent runaway agents.
4. **Checkpointing** – When Redis is available, every node transition is persisted; you can resume or inspect mid-run state via `thread_id`.
5. **Graceful degradation** – If Redis is down the agent still runs (in-memory only).

---

## Extending

- **Add a tool**: decorate a function with `@tool` in `tools.py` and append it to `TOOLS`.
- **Change models**: set `ANTHROPIC_MODEL` or pass different temperatures in `get_llm()`.
- **Async / background jobs**: wrap `/run` with a task queue (Celery/RQ/ARQ) and poll `/status/{thread_id}`.
- **Human-in-the-loop**: compile with `interrupt_before=["evaluator"]` and use LangGraph’s update/resume APIs.
- **Observability**: set `LANGCHAIN_TRACING_V2=true` and a LangSmith key.

---

## License

MIT
```