# HELIX — Phase 1 starter

Local-first personal AI assistant using Ollama, FastAPI and SQLite.

## Requirements
- Windows 11
- Python 3.11+
- Ollama for Windows
- A local Ollama model (the default configuration is `llama3.2:latest`)

## 1. Check Ollama
Open PowerShell:
```powershell
ollama --version
ollama list
```
If `llama3.2:latest` is not listed:
```powershell
ollama pull llama3.2:latest
```
If you prefer a smaller download, use `ollama pull llama3.2:1b` and change `OLLAMA_MODEL` in `app.py` to `llama3.2:1b`.

## 2. Set up Python
From this folder:
```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```
If PowerShell blocks activation, run this once in the current terminal:
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

## 3. Run HELIX
Make sure Ollama is running (the Windows app normally runs in the background), then:
```powershell
python app.py
```
Open http://127.0.0.1:8000

## 4. Useful checks
- Backend health: http://127.0.0.1:8000/api/health
- API docs: http://127.0.0.1:8000/docs
- Ollama local API: http://127.0.0.1:11434

## Data and privacy
- Chat history and manually saved memories are stored in `helix.db` in this project folder.
- The app binds to `127.0.0.1`, so it is not exposed to your local network by default.
- This starter sends prompts to your local Ollama server only. Do not expose the API publicly without authentication and security hardening.
- Phase 1 memory is manually saved memory plus persistent chat history. Automatic memory extraction and semantic retrieval are planned for a later phase.

## Troubleshooting
- `Cannot reach Ollama`: open the Ollama desktop app, then check `http://127.0.0.1:11434/api/tags`.
- `model missing`: run `ollama list`, then pull the model configured in `app.py`.
- `ModuleNotFoundError`: activate `.venv` and run `pip install -r requirements.txt`.
