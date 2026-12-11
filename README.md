# ✈️ TripMate AI — Multi-Agent Travel Planner with LangGraph & Local Custom Tools

[![Live Demo (Part 3)](https://img.shields.io/badge/Live%20Demo-Part%203%20%28Latest%29-brightgreen?style=for-the-badge)](https://tripmate-ai-a-multi-agent-travel-planner-g65z.onrender.com)
[![Part 1 Live Demo](https://img.shields.io/badge/Part%201%20Demo-Render-blue?style=for-the-badge)](https://tripmate-ai-a-multi-agent-travel-planner-b4pv.onrender.com)

**TripMate AI** is an end-to-end multi-agent AI travel planning web application built with **LangGraph**, **FastAPI**, **Groq**, **PostgreSQL**, and **local custom Python tools** (Part 1 of the 3-part TripMate AI series). It takes a natural-language travel request, fetches live flight information and hotel recommendations through custom local tools in `tools/`, builds a budget-aware day-by-day itinerary, and delivers a formatted travel plan with one-click copy and PDF download.

> **Latest Live Demo (Part 3):** [https://tripmate-ai-a-multi-agent-travel-planner-g65z.onrender.com](https://tripmate-ai-a-multi-agent-travel-planner-g65z.onrender.com)

---

## 🚀 Project Evolution & Live Deployments

TripMate AI was built iteratively across three progressive architectures, evolving from a sequential baseline with local custom Python tools into an MCP-integrated, guarded, supervisor-routed system with Human-in-the-Loop (HITL) review:

| Stage | Architecture & Focus | GitHub Repository | Live Demo |
| :--- | :--- | :--- | :--- |
| **Part 1 — Sequential Multi-Agent Baseline (Local Custom Tools)** *(This Repo)* | Baseline sequential LangGraph workflow using local custom Python tool functions, FastAPI backend, and PostgreSQL state persistence (`public` schema). | [TripMate-AI-A-Multi-Agent-Travel-Planner-with-LangGraph-Local-custom-tools](https://github.com/Ujjawal07msd/TripMate-AI-A-Multi-Agent-Travel-Planner-with-LangGraph-Local-custom-tools) | [Live Demo](https://tripmate-ai-a-multi-agent-travel-planner-b4pv.onrender.com) |
| **Part 2 — Model Context Protocol (MCP) Integration** | Replaced static local helpers with standardized MCP servers (`MultiServerMCPClient`) across remote Streamable HTTP (`Tavily`), `uvx` stdio (`AviationStack`), and custom `FastMCP` stdio (`OpenWeather`), with PostgreSQL schema isolation (`part2_mcp`). | [TripMate-AI-A-Multi-Agent-Travel-Planner-with-LangGraph-Mcp](https://github.com/Ujjawal07msd/TripMate-AI-A-Multi-Agent-Travel-Planner-with-LangGraph-Mcp) | [Live Demo](https://tripmate-ai-a-multi-agent-travel-planner-cxfz.onrender.com) |
| **Part 3 — Dynamic Supervisor, Input Guardrails, Budget Agent & HITL** | Added model-based input guardrails, dynamic intent-driven supervisor routing with structured constraint extraction, a dedicated budget analysis agent, resumable HITL draft review/feedback (`interrupt()` and `Command(resume=...)`), and PostgreSQL schema isolation (`part3_hitl`). | [TripMate-AI-A-Multi-Agent-Travel-Planner-with-LangGraph-Mcp--Supervisor-HITL-Guardrails](https://github.com/Ujjawal07msd/TripMate-AI-A-Multi-Agent-Travel-Planner-with-LangGraph-Mcp--Supervisor-HITL-Guardrails) | [Live Demo](https://tripmate-ai-a-multi-agent-travel-planner-g65z.onrender.com) |

---

## ✨ Key Features

- **Multi-Agent LangGraph Workflow**: Sequential `StateGraph` coordinating four specialized agents (`flight_agent` → `hotel_agent` → `itinerary_agent` → `final_agent`).
- **Local Custom Tools (`tools/`)**: Self-contained local Python tool modules (`flight_tool.py` and `tavily_tool.py`) imported directly by the LangGraph nodes—no external tool plugins or remote MCP tool servers required.
- **Fast LLM Inference**: Powered by **Groq** via `langchain-groq` (`openai/gpt-oss-20b`).
- **Persistent Thread Memory**: Uses `PostgresSaver` (`langgraph-checkpoint-postgres` + `psycopg`) to store conversation/graph checkpoints per `thread_id`.
- **Modern Web UI**: FastAPI + Jinja2 frontend with quick-prompt chips, Markdown rendering (`marked.js`), `Ctrl + Enter` shortcut, copy-to-clipboard, and PDF export (`html2pdf.js`).
- **Docker Ready**: Includes a `Dockerfile` and `.dockerignore` for containerized deployment.

---

## 🛠️ Local Custom Tools (`tools/`)

All agent tools in this project are implemented locally inside the [`tools/`](./tools) directory and imported directly into `backend.py`:

### 1. Local Flight Search Tool — [`tools/flight_tool.py`](./tools/flight_tool.py)
- **Function**: `search_flights(query: str, limit: int = 10)`
- **Data Source**: [AviationStack](https://aviationstack.com/) live flights API (`https://api.aviationstack.com/v1/flights`) via `requests`.
- **Local NLP & Airport Resolution**:
  - Uses `airportsdata` (IATA airport database) and `pycountry` locally to resolve natural-language countries, aliases (e.g., `usa`, `uk`, `uae`, `dubai`), cities, or 3-letter IATA codes into departure and arrival airport codes (`parse_route`, `resolve_location_to_iata`, `find_location_mentions`).
  - Supports full routes (`from X to Y`, `to Y from X`, `DAC to NRT`), single-ended queries (`from X`, `to X`), single-destination queries (falling back to `DEFAULT_ORIGIN_IATA`, default `DAC`), and global queries (`all countries`, `global flights`, `worldwide flights`).
  - Formats airline name, flight IATA number, flight status, departure/arrival airports, IATA codes, terminals, gates, scheduled times, and delays.
  - *Note*: AviationStack provides live/scheduled flight status data rather than ticket fares.

### 2. Local Hotel & Web Search Tool — [`tools/tavily_tool.py`](./tools/tavily_tool.py)
- **Function**: `tavily_search(query: str)`
- **Data Source**: [Tavily](https://tavily.com/) Search API via `tavily-python` (`TavilyClient`).
- **Behavior**: Queries `Best hotels for <user_query>`, retrieves the top 5 results, and formats each entry with title, URL, and a concise snippet (truncated at 300 characters to keep LLM prompts focused).

---

## 🧠 Multi-Agent Architecture

Defined in [`backend.py`](./backend.py) using LangGraph's `StateGraph(TravelState)`:

```text
START ──▶ flight_agent ──▶ hotel_agent ──▶ itinerary_agent ──▶ final_agent ──▶ END
               │                │                 │                  │
        search_flights()  tavily_search()   ChatGroq LLM       ChatGroq LLM
        (local tool)      (local tool)    (day-by-day plan)   (6-section output)
```

### Shared State (`TravelState`)
- `messages`: Accumulated LangChain messages (`AnyMessage`)
- `user_query`: Original user travel prompt
- `flight_results`: Formatted output from `tools/flight_tool.py`
- `hotel_results`: Formatted output from `tools/tavily_tool.py`
- `itinerary`: Practical, budget-aware itinerary generated by `itinerary_agent`
- `llm_calls`: Step counter across graph execution

### Output Structure (`final_agent`)
The final assistant response is structured into six practical sections:
1. **Trip Summary**
2. **Flight Information**
3. **Hotel Suggestions**
4. **Day-by-Day Itinerary**
5. **Estimated Budget**
6. **Final Recommendations**

---

## 📁 Project Structure

```text
TripMate-AI-A-Multi-Agent-Travel-Planner-with-LangGraph/
├── app.py                  # FastAPI server, API routes, and static/template mounting
├── backend.py              # LangGraph StateGraph, Groq LLM, and PostgresSaver checkpointer
├── test.py                 # Interactive CLI test script for run_travel_agent
├── tools/
│   ├── __init__.py
│   ├── flight_tool.py      # Local custom live flight search & IATA resolution tool
│   └── tavily_tool.py      # Local custom Tavily hotel search tool
├── templates/
│   └── index.html          # Main web UI template
├── static/
│   ├── script.js           # API calls, thread persistence, Markdown & PDF export
│   └── style.css           # Application styling
├── requirements.txt        # Pinned Python dependencies
├── Dockerfile              # Container build configuration (port 8000)
├── .dockerignore
├── .gitignore
├── demo.excalidraw         # Architecture diagram (Excalidraw)
├── LICENSE                 # MIT License
└── README.md
```

---

## 🌐 API Endpoints (`app.py`)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Serves the TripMate AI web interface (`templates/index.html`). |
| `POST` | `/api/travel` | Accepts `{"message": "...", "thread_id": "..."}` and returns the generated plan, `thread_id`, `flight_results`, `hotel_results`, `itinerary`, and `llm_calls`. |
| `GET` | `/health` | Health check returning `{"status": "ok", "message": "AI Travel Planner API is running"}`. |

---

## ⚙️ Environment Variables

Create a `.env` file in the project root (excluded from Git via `.gitignore`) with the following variables:

```env
GROQ_API_KEY=your_groq_api_key
DATABASE_URL=postgresql://user:password@host:port/dbname
TAVILY_API_KEY=your_tavily_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key

# Optional: Default origin IATA code when only a destination is specified (defaults to DAC)
DEFAULT_ORIGIN_IATA=DAC
```

> **Note**: `backend.py` automatically appends `sslmode=require` to `DATABASE_URL` if it is not already present (useful for hosted PostgreSQL instances such as Render).

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Ujjawal07msd/TripMate-AI-A-Multi-Agent-Travel-Planner-with-LangGraph-Local-custom-tools.git
cd TripMate-AI-A-Multi-Agent-Travel-Planner-with-LangGraph-Local-custom-tools
```

### 2. Create a Virtual Environment & Install Dependencies

```bash
python -m venv .venv
```

Activate the virtual environment:
- **Windows (PowerShell)**:
  ```powershell
  .venv\Scripts\Activate.ps1
  ```
- **macOS / Linux**:
  ```bash
  source .venv/bin/activate
  ```

Install requirements:
```bash
pip install -r requirements.txt
```

### 3. Configure `.env`
Add your `GROQ_API_KEY`, `DATABASE_URL`, `TAVILY_API_KEY`, and `AVIATIONSTACK_API_KEY` to `.env`.

### 4. Run the Web Application

```bash
python app.py
```

Or run Uvicorn directly:

```bash
uvicorn app:app --host 127.0.0.1 --port 8000 --reload
```

Open your browser at `http://127.0.0.1:8000`.

### 5. Run CLI Tests (Optional)

Test the full multi-agent pipeline from the terminal:
```bash
python test.py
```

Test the local flight tool directly:
```bash
python tools/flight_tool.py
```

---

## 🐳 Run with Docker

Build the Docker image:
```bash
docker build -t tripmate-ai .
```

Run the container with your `.env` file:
```bash
docker run -p 8000:8000 --env-file .env tripmate-ai
```

Then visit `http://localhost:8000`.

---

## 🧰 Tech Stack

- **Agent Orchestration**: LangGraph, LangChain Core
- **LLM Provider**: Groq (`openai/gpt-oss-20b` via `langchain-groq`)
- **State Persistence**: PostgreSQL (`langgraph-checkpoint-postgres`, `psycopg`)
- **Local Custom Tools**: AviationStack REST API, Tavily Search API, `airportsdata`, `pycountry`
- **Backend API**: FastAPI, Uvicorn, Pydantic, Jinja2
- **Frontend**: HTML, CSS, Vanilla JavaScript, `marked.js`, `html2pdf.js`

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](./LICENSE) file for details.
