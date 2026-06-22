# AI IDE — Cursor-like AI Coding Assistant

A full-stack AI-powered IDE inspired by **Cursor AI**. Write code, chat with an AI agent that can read/edit files, search your codebase, and run terminal commands.

![Features](https://img.shields.io/badge/AI-Agent%20Mode-blue)

## Features (like Cursor)

| Feature | Status |
|---------|--------|
| Monaco code editor (same engine as VS Code) | ✅ |
| File explorer with tabs | ✅ |
| AI chat with streaming responses | ✅ |
| **Agent mode** — AI reads/writes files | ✅ |
| Codebase search | ✅ |
| Integrated terminal | ✅ |
| Dark theme UI | ✅ |
| Context-aware (active file + selection) | ✅ |

## Quick Start

### 1. Install dependencies

```bash
npm install
cd backend && npm install
cd ../frontend && npm install
```

### 2. Configure AI

Copy the example env file and add your OpenAI API key:

```bash
cd backend
copy .env.example .env
```

Edit `backend/.env`:

```
OPENAI_API_KEY=sk-your-real-key-here
OPENAI_MODEL=gpt-4o
```

Get a key at [platform.openai.com](https://platform.openai.com/api-keys).

### 3. Run the IDE

From the project root:

```bash
npm run dev
```

- **Frontend:** http://localhost:5173
- **Backend API:** http://localhost:3001
- **Workspace folder:** `./workspace/` (AI edits files here)

## How to Use

1. Open http://localhost:5173 in your browser
2. Browse files in the left sidebar (workspace folder)
3. Use the **AI Agent** panel on the right — ask things like:
   - *"Create a React todo app in this workspace"*
   - *"Fix the bug in welcome.js"*
   - *"Add error handling to all API routes"*
   - *"Run npm init and set up a Node project"*
4. The AI will use tools to read/write files and run commands — just like Cursor's agent mode
5. Use the terminal at the bottom for manual commands
6. Press **Ctrl+S** to save files

## Architecture

```
website/
├── backend/          # Express API + AI agent
│   └── src/
│       ├── services/
│       │   ├── agentService.ts   # OpenAI agent with tools
│       │   ├── fileService.ts    # File CRUD + search
│       │   └── terminalService.ts
│       └── routes/
├── frontend/         # React + Monaco editor UI
│   └── src/
│       ├── components/
│       └── App.tsx
└── workspace/        # Your project files (AI workspace)
```

## AI Agent Tools

The agent can call these tools automatically:

- `read_file` — Read file contents
- `write_file` — Create or update files
- `list_directory` — Browse project structure
- `search_files` — Search text across codebase
- `run_command` — Execute shell commands

## Roadmap (to match Cursor fully)

- [ ] Inline code completions (Tab autocomplete)
- [ ] Codebase embeddings / semantic search
- [ ] Multi-file composer diff view
- [ ] Git integration
- [ ] Electron desktop app
- [ ] Support for Claude, Gemini, local models
- [ ] @-mentions for files in chat
- [ ] Voice input

## Tech Stack

- **Frontend:** React, TypeScript, Vite, Monaco Editor
- **Backend:** Node.js, Express, OpenAI API
- **AI:** GPT-4o with function calling (agent loop)

## License

MIT
