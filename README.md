# AgentVerse

**AgentVerse** (`algo_minds_kce`) is an AI-powered enterprise analytics platform that turns plain-English (or voice) business questions into validated, read-only SQL queries, interactive dashboards, statistical insights, root-cause diagnostics, and downloadable PDF reports.

## Architecture

```mermaid
flowchart LR
    UI["React Frontend (Vite :3000)"] -->|POST /api/query| API["Orchestrator API (server.py :8000)"]
    UI -->|POST /api/speech-to-text| API
    UI -->|POST /generate-report| PDF["PDF Report Generator (:8001)"]
    API --> Agents["Multi-Agent Pipeline (Groq LLM)"]
    Agents -->|MCP over HTTP (when MCP_MODE=real)| MCP["Enterprise Data MCP Server"]
    MCP --> DB["PostgreSQL (ecommerce, hrms, crm, erp)"]
```

## Features

- **Natural-language & voice querying** — ask questions in plain English or via browser microphone (lazy local Faster-Whisper transcription).
- **Multi-agent pipeline (Groq LLM)** —
  - `IntentAgent` — classifies the business question, domain, and diagnostic intent
  - `SourceRouter` — selects one or more relevant data sources from discovered tables
  - `SQLAgent` — generates schema-aware, read-only SQL per source
  - `SQLValidator` & `SQLExecutionGuard` — validates SQL safety and retries up to 2 times on errors
  - `AnalyticsAgent` — summarizes returned data, trends, and findings
  - `RootCauseAgent` — provides diagnostic breakdown and recommendations when applicable
  - `VisualizationAgent` — selects suitable charts and KPI views
- **Interactive React dashboard** — KPI grids, Recharts visualizations (bar, line, pie, scatter), sortable tables, agent execution trace, and expandable SQL/technical details.
- **PDF report generation** — FastAPI microservice (`report-generator/`) powered by ReportLab and Matplotlib that exports styled PDF reports with embedded charts.
- **MCP data access** — connects to the Enterprise Data MCP server (`MCP/DB-layer` branch) via Streamable HTTP when `MCP_MODE=real`, or uses `MockEnterpriseMCPClient` for standalone testing.

## Project Structure

```text
.
├── agents/                 # Intent, SQL, Analytics, Root-Cause, and Visualization agents
├── docs/                   # Analysis result contract documentation
├── enterprise_mcp/         # MCP client (mock and real Streamable HTTP client)
├── llm/                    # Centralized Groq LLM client
├── models/                 # Pydantic schemas and mock data/schemas
├── orchestrator/           # Single/multi-source orchestrator, router, context, SQL guard
├── prompts/                # Agent prompt templates
├── report-generator/       # FastAPI + ReportLab + Matplotlib PDF report microservice
├── schemas/                # JSON Schema for analysis results
├── security/               # Read-only SQL validation rules
├── speech/                 # Lazy local Faster-Whisper speech-to-text service
├── src/                    # React + Tailwind + Recharts frontend (Vite)
├── tests/                  # Python unit and integration tests
├── server.py               # Orchestrator HTTP API (default port 8000)
├── server.hf_speech.py     # Alternative Hugging Face speech server
├── main.py                 # CLI entry point for agent pipeline
├── package.json            # Frontend dependencies and scripts
└── requirements.txt        # Python dependencies for the orchestrator API
```

## Branches

| Branch | Purpose |
|---|---|
| `main` | Integrated AgentVerse app (frontend, multi-agent orchestrator, speech, PDF generator) |
| `MCP/DB-layer` | Node.js Enterprise Data MCP server and PostgreSQL demo databases (`ecommerce_db`, `hrms_db`, `crm_db`, `erp_db`) |
| `feature/analysis-details-pdf-download` | Source feature branch for the integrated app |
| `agent-verse-agent-layer` | Earlier standalone Python agent layer |
| `front-end` | Earlier standalone React frontend |

## Prerequisites

- **Node.js** 20+ and **npm**
- **Python** 3.10+ (tested on 3.12)
- **Groq API key** (`GROQ_API_KEY`)
- *(Optional)* **PostgreSQL** and the `MCP/DB-layer` server for live database querying

## Setup

### 1. Install dependencies

Frontend dependencies:
```powershell
npm install
```

Python dependencies (orchestrator & PDF report generator):
```powershell
pip install -r requirements.txt
pip install -r report-generator/requirements.txt
```

> `faster-whisper` is only imported when `/api/speech-to-text` is called. If you don't need local voice transcription, you can skip it.

### 2. Configure environment variables

Copy `.env.example` to `.env` and set your keys:

```powershell
Copy-Item .env.example .env
```

```env
# Required for the multi-agent orchestrator
GROQ_API_KEY=your_groq_api_key_here

# Connect to the live Enterprise MCP Server (omit or set to "mock" for mock mode)
MCP_MODE=real
MCP_SERVER_URL=http://127.0.0.1:3100/mcp

# Frontend API targets (optional overrides)
VITE_API_URL=http://127.0.0.1:8000
VITE_REPORT_API_URL=http://127.0.0.1:8001

# Local speech-to-text (optional)
WHISPER_MODEL=turbo
WHISPER_MODEL_DIR=models/whisper-turbo
WHISPER_DEVICE=cuda
WHISPER_COMPUTE_TYPE=float16
```

## Running the Application

Start each service in its own terminal:

### 1. Orchestrator API (port `8000`)
```powershell
python server.py
```

### 2. PDF Report Generator (port `8001`)
```powershell
npm run report
```
Or directly:
```powershell
python -m uvicorn app.main:app --app-dir report-generator --host 127.0.0.1 --port 8001
```
*(If port `8001` is already in use, change `--port` and set `VITE_REPORT_API_URL` accordingly.)*

### 3. React Frontend (port `3000`)
```powershell
npm run dev
```

Open **http://localhost:3000** in your browser.

### 4. *(Optional)* Live MCP Server (`MCP/DB-layer` branch)
Run the Node.js MCP server from a separate clone/worktree on the `MCP/DB-layer` branch on a non-conflicting port (for example `3100`):
```powershell
$env:MCP_HOST="127.0.0.1"
$env:MCP_PORT="3100"
$env:MCP_TRANSPORT="http"
npm run start:http
```

## Key API Endpoints

| Service | Endpoint | Description |
|---|---|---|
| Orchestrator API | `GET /health` | Health check and speech service status |
| Orchestrator API | `POST /api/query` | Run a natural-language analytics query (`{ "query": "...", "sessionId": "..." }`) |
| Orchestrator API | `POST /api/speech-to-text` | Transcribe uploaded audio via local Faster-Whisper |
| Report Generator | `GET /health` | Health check for ReportLab / Matplotlib service |
| Report Generator | `POST /generate-report` | Generate a PDF report from an `analysis_result` payload |
| Report Generator | `GET /reports/{report_id}/download` | Download a generated PDF |

## Running Tests

```powershell
pytest tests/
pytest report-generator/tests/
```

## Notes & Current Limitations

- **`MCP_MODE` defaults to `mock`:** Set `MCP_MODE=real` and `MCP_SERVER_URL` in `.env` to execute live SQL against PostgreSQL via the MCP server.
- **Root-Cause Analysis evidence:** Secondary diagnostic evidence inside `orchestrator/orchestrator.py` currently uses mock datasets for breakdown examples (`category_decline`, `regional_decline`, etc.).
- **Data Sources UI:** The Data Sources management page (`src/services/dataSourceService.js`) currently stores connector definitions in browser `localStorage` rather than dynamically registering new databases with the MCP server.
- **Do not commit `.env`:** Keep real API keys and database credentials out of Git.
