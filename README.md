> This codebase was developed using OpenAI Codex as an AI-assisted development tool, under my direct technical supervision. I personally reviewed, validated, and approved every change, taking responsibility for the architecture, implementation decisions, code quality, and overall project integrity.

# Desk Agent

Desk Agent is a local desktop task assistant. It combines a React chat interface with a FastAPI backend, Gemini, and LangGraph. The agent can create folders and write new text files inside a configured workspace after you approve the proposed actions.

## How it works

1. Enter a task in the chat interface.
2. Gemini responds or proposes a registered file tool.
3. LangGraph pauses and the interface displays the proposed actions.
4. Approve or decline the actions. Approved tools run in the workspace.
5. The agent receives the tool results and replies in the chat.

The backend stores graph checkpoints in SQLite. The browser stores the visible chat history in local storage.

## Project structure

| Path | Purpose |
| --- | --- |
| `main.py` | FastAPI routes, Gemini integration, and LangGraph workflow |
| `tools.py` | Folder creation and new text-file writing |
| `requirements.txt` | Python dependencies |
| `frontend/` | React, Vite, and interface styles |
| `tests/test_agent.py` | Offline behavioral tests with a simulated model |
| `.env` | Local configuration and Gemini API key |

## Requirements

- Python 3.14, as configured in this project
- Node.js and npm
- A Gemini API key
- An existing directory to use as the agent workspace
- Internet access for Gemini requests and dependency installation

## Setup on Windows

Run the following commands from the project root in PowerShell.

### 1. Install backend dependencies

Create a virtual environment if one does not already exist.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

If your environment was created with uv and does not include pip, use the following command instead.

```powershell
uv pip install --python .\.venv\Scripts\python.exe -r requirements.txt
```

### 2. Configure the environment

Create or edit `.env` in the project root. Replace the example values with your own.

```dotenv
GOOGLE_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-3.5-flash-lite
DESK_AGENT_WORKSPACE=C:/Users/YourName/Documents/AgentWorkspace
```

`GEMINI_API_KEY` is also accepted. The workspace must already exist. File paths supplied to the agent are relative to this directory. Keep the API key private. The repository ignores `.env`.

### 3. Install frontend dependencies

```powershell
cd frontend
npm install
cd ..
```

## Run locally

Start the backend in one terminal from the project root.

```powershell
.\.venv\Scripts\python.exe -m uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Start the frontend in a second terminal.

```powershell
cd frontend
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). The backend API documentation is available at [http://localhost:8000/docs](http://localhost:8000/docs).

The frontend defaults to `http://localhost:8000`. Set `VITE_API_URL` in `frontend/.env.local` to use a different backend address. The backend currently permits browser requests from localhost and 127.0.0.1 on port 5173.

## Try a task

Ask the agent to create a folder named `daily-notes` and write a file named `daily-notes/today.txt` containing a short checklist. Review each proposed action before approving it. The agent may request approval in separate steps.

## Available tools

| Tool | Behavior |
| --- | --- |
| `create_folder` | Creates a folder and missing parent directories within the workspace |
| `write_text_file` | Creates a UTF-8 text file in an existing folder and refuses to overwrite an existing file |

The current implementation does not provide general shell execution, file deletion, or arbitrary desktop control.

## API endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/health` | Returns backend readiness |
| POST | `/chat` | Sends a message with a UUID `thread_id` |
| POST | `/approve` | Resumes a pending action with `thread_id` and `approved` |

Chat and approval responses contain either a completed message or an approval request.

## Tests

Run the offline test suite from the project root.

```powershell
.\.venv\Scripts\python.exe -m pytest -q
```

Tests simulate Gemini and use temporary directories and an in-memory database. They cover grounding instructions, approval, refusal, tool failures, and conversation continuity. These tests do not establish that a live model never hallucinates.

Build the frontend with

```powershell
cd frontend
npm run build
```

## Local data and limitations

- Backend checkpoints are stored in `agent_state.sqlite` by default. Set `DESK_AGENT_CHECKPOINT_DB` to change the location.
- Browser history is stored locally and is separate from backend checkpoints.
- Gemini requests send conversation context to Google and may incur API charges.
- The server is intended for local use. It does not implement user authentication.
- Model responses can be inaccurate. Review proposed actions and verify results before relying on them.
- A live Gemini folder-creation test passed using `gemini-3.5-flash-lite`. The older default model was unavailable for the tested account, so keep `GEMINI_MODEL` configured.
