# Developer Guide & Architecture

Signal Scout Pro Max uses a **Decoupled Backend-for-Frontend (BFF)** architecture. This ensures the heavy AI processing does not freeze the user interface.

## System Architecture

```mermaid
graph TD
    User[Analyst] --> Frontend[GitHub Pages]
    Frontend -- Async Fetch --> Backend[Render / FastAPI]
    Backend --> Orchestrator[Custom AsyncIO Scanner]
    Orchestrator --> Tools[Google Search / OpenAlex]
    Orchestrator --> LLM[OpenAI GPT-4o]
    Backend -- Strict Append --> Database[(Google Sheets)]
```
## Key Technologies

* **Frontend:** Vanilla ES6 JavaScript (No React/Vue build steps required). Tailwind CSS via CDN for rapid iteration.
* **Backend:** Python 3.10+ running **FastAPI**.
* **Orchestration:** Custom Python `asyncio` logic (No LangChain dependency).
* **Database:** Google Sheets API (via `gspread`).

## File Structure Explained

### `/static/js/modules/` (The Brains of the UI)

* `main.js`: The central controller. Handles initialisation, event listeners, and mode switching.
* `ui.js`: Pure functions for rendering HTML (creating cards, updating DOM). **Edit this to change how cards look.**
* `api.js`: The bridge. Contains all `fetch()` calls to the backend.
* `triage.js`: Handles the governance queue logic.

### `/app/services/` (The Backend Logic)

* `scan_logic.py`: The **Scan Orchestrator**. It manually manages the chain of thought: generating queries → running parallel searches (AsyncIO) → synthesising results.
* `radar.py`: The API route handler that triggers the orchestrator.
* `research.py`: The logic for "Deep Dive" generation.
* `sheet_svc.py`: **Critical.** Handles all interactions with Google Sheets. Implements the "Strict Append" logic to prevent overwriting.

## Local Development Setup

### Clone the Repo

```bash
git clone https://github.com/phia-francis/nesta-signal-scout.git

```

### Environment Variables

Copy `.env.example` to `.env` and fill in:

* `OPENAI_API_KEY`: Key for GPT-4o.
* `Google Search_API_KEY` & `CX`: For the Custom Search JSON API.
* `GOOGLE_CREDENTIALS`: The **entire JSON string** of your Service Account Key.

### Run Backend

```bash
uvicorn app.main:app --reload

```

### Run Frontend

Open `index.html` with Live Server (VS Code Extension).
