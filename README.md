# HELIX — Your Personal AI Assistant

**Building a self-hosted, local-first personal AI assistant from scratch.**

HELIX is an open-source personal AI assistant designed to run locally on your computer. The goal is to build an assistant that can understand conversations, remember useful information, manage tasks, perform searches, send reminders, and eventually connect with services such as WhatsApp, Gmail, and Google Calendar.

The project is being developed step by step, with each milestone documented publicly.

## 🚀 Project Goals

The long-term vision for HELIX includes:

- **Local AI:** Run language models locally using Ollama.
- **Memory:** Store and retrieve useful information from previous conversations.
- **Tasks:** Create, manage, and track personal tasks.
- **Reminders:** Schedule reminders and notifications.
- **Search:** Retrieve useful information when needed.
- **Voice:** Interact with HELIX using voice.
- **WhatsApp:** Explore personal WhatsApp integration.
- **Gmail:** Connect and manage email through authorized access.
- **Calendar:** Integrate with Google Calendar.

These are development goals, not all currently implemented features.

## 🛠️ Current Tech Stack

| Component | Technology |
|---|---|
| Backend | Python |
| API Framework | FastAPI |
| Local AI Runtime | Ollama |
| Initial AI Model | Llama 3.2 |
| Database | SQLite |
| Frontend | HTML, CSS, JavaScript |
| Server | Uvicorn |

## ✅ Current Progress

### Phase 1 — Local AI Foundation

- [x] Set up the local development environment.
- [x] Install and configure Ollama.
- [x] Run the Llama 3.2 model locally.
- [x] Create the FastAPI backend.
- [x] Set up SQLite storage.
- [x] Build the initial chat interface.
- [x] Connect the backend to Ollama.
- [x] Implement basic conversation history.
- [x] Implement manually saved memories.
- [ ] Complete end-to-end HELIX testing.
- [ ] Improve error handling and documentation.

*Progress will be updated as development continues.*

## 📁 Project Structure

```text
HELIX/
│
├── app.py
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
│
├── static/
│   └── index.html
│
└── helix.db          # Generated locally at runtime
```

The database and virtual environment are created locally and should not be committed to GitHub.

## 💻 Getting Started

### Prerequisites

- Windows 10/11
- Python 3.12 or compatible version
- Ollama installed
- Git

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/HELIX.git
cd HELIX
```

### 2. Create a virtual environment

```bash
py -3.12 -m venv .venv
```

### 3. Activate the environment

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Download the AI model

```bash
ollama pull llama3.2:latest
```

Make sure the Ollama application is running.

### 6. Start HELIX

```bash
python app.py
```

Open the application in your browser:

http://127.0.0.1:8000

## 🔐 Privacy and Security

HELIX is being designed with a local-first approach.

- The initial AI model runs locally through Ollama.
- The initial database is stored locally using SQLite.
- The development server is intended to listen on localhost.
- API keys, credentials, private messages, and personal data must never be committed to the public repository.

External integrations will be added carefully, with authentication and user approval where appropriate.

## 🗺️ Development Roadmap

| Phase | Planned Work | Status |
|---|---|---|
| Phase 1 | Local AI foundation | In progress |
| Phase 2 | WhatsApp integration | Planned |
| Phase 3 | Advanced memory and retrieval | Planned |
| Phase 4 | Tasks and reminders | Planned |
| Phase 5 | Voice interaction | Planned |
| Phase 6 | Gmail and Calendar integration | Planned |
| Phase 7 | Autonomous workflows | Planned |

## 🤝 Contributing

HELIX is an open-source learning and development project. Suggestions, bug reports, and contributions are welcome.

If you want to contribute:

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Submit a pull request.

## 📜 License

HELIX is licensed under the MIT License.
See the [LICENSE](LICENSE) file for details.

---

**HELIX — Built from scratch, one feature at a time.**

*This repository documents the development journey, including experiments, improvements, and lessons learned.*