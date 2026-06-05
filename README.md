# Obsidian AI Chat Agent

An AI-powered chat agent that integrates with your Obsidian vault / knowledge base. Ask questions about your SOPs and documents, get intelligent answers, and manage your knowledge — all from a clean web UI.

## Features

- **AI Chat** powered by Groq (free, fast) + optional local Ollama fallback
- **Vault Browser** — browse and select markdown files
- **SOP Preview** — read documents with rendered markdown
- **Context-Aware Chat** — AI reads your selected file and answers questions about it
- **Auto-Learning** — remembers corrections and facts from conversations
- **SOP Editor** — edit and merge documents directly from the UI
- **Chat History** — all conversations saved as markdown
- **Approval Workflow** — SOP change requests with admin approval
- **Neural Graph** — visualize connections between your documents
- **Live Updates** — real-time SSE when vault files change
- **Dark Theme** — GitHub-inspired interface

---

## Quick Start

### 1. Clone the repo

```bash
git clone https://github.com/adityasinghrajput0899-dev/Obsidian-web.git
cd Obsidian-web/obsidian-chat
```

### 2. Install dependencies

```bash
cd backend
npm install
cd ..
```

### 3. Get a free Groq API key

1. Go to https://console.groq.com/keys
2. Sign up (free) and create an API key
3. Create a `.env` file in the `obsidian-chat/backend/` folder:

```bash
cd backend
```

Create a file called `.env` with:
```
GROQ_API_KEY=your_key_here
```

### 4. Add your documents

Put your `.md` (markdown) files in:
```
obsidian-chat/Vault/Database/
```

These are the files the AI will read and answer questions about.

### 5. Start the server

```bash
node server.js
```

### 6. Open the app

Open your browser: **http://localhost:3003**

---

## Project Structure

```
obsidian-chat/
├── backend/
│   ├── server.js        # Express API server (main app)
│   ├── package.json     # Dependencies
│   └── .env             # Your API key (create this)
├── frontend/
│   └── index.html       # Full chat UI
├── Vault/
│   ├── Database/        # Put your .md files here
│   └── Chats/           # Chat history (auto-created)
├── .env.example         # Template for .env
├── .gitignore
└── README.md
```

---

## Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `GROQ_API_KEY` | *(required)* | Your free Groq API key |
| `GROQ_MODEL` | `llama-3.1-8b-instant` | AI model to use |
| `VAULT_PATH` | `./Vault/Database` | Path to your markdown files |
| `CHAT_DIR` | `./Vault/Chats` | Where chats are saved |
| `PORT` | `3003` | Server port |

---

## Optional: Local AI with Ollama

If you want fully offline AI (no internet needed):

1. Install Ollama from https://ollama.ai
2. Run: `ollama serve`
3. Pull a model: `ollama pull mistral`

The server will automatically use Ollama as a fallback if Groq is unavailable.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "GROQ_API_KEY not set" | Create `.env` file in backend/ with your key |
| Blank response from AI | Check your Groq key is valid at console.groq.com |
| "Cannot find module" | Run `npm install` inside the `backend/` folder |
| Port already in use | Change port: `PORT=3004 node server.js` |
| No files in vault | Add `.md` files to `Vault/Database/` folder |

---

## License

MIT
