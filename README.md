<div align="center">

# Ollama Chat UI

Modern, local-first chat UI for talking to models hosted on your own machine via Ollama.

[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Ollama](https://img.shields.io/badge/Ollama-Local%20LLMs-000000)](https://ollama.ai)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

## Table of Contents

- Overview
- Quickstart (Windows, PowerShell)
- Prerequisites
- Step‑by‑Step Setup
  - Install dependencies
  - Prepare Ollama (models)
  - Enable CORS for the web app
  - Run the dev server
  - Verify connectivity
- Usage
- Configuration
- Troubleshooting
- FAQ
- Project Structure
- Build and Preview
- Notes on Privacy & Security

---

## Overview

This app is a sleek React chat interface that connects directly to your local Ollama server. It renders a familiar chat layout, lists your installed models, and lets you converse with them—no cloud, no accounts, everything runs locally.

Highlights:

- Professional UI with smooth animations and responsive layout
- Model selector populated from your local Ollama installation
- Works fully offline once models are downloaded
- Clear error messages and helpful empty state

> Important: The UI currently uses non‑streaming responses for simplicity. You can enable streaming in code later if desired.

## Quickstart (Windows, PowerShell)

Copy/paste the following in a PowerShell terminal, in order:

```powershell
# 1) Install JS deps (from the project folder)
npm install

# 2) Pull a very small model (tinyllama) or any other you prefer
ollama pull tinyllama
# optional: other small models
# ollama pull llama3.2:1b-instruct
# ollama pull mistral
# You can pull any other model you want.

# 3) Allow the web app (localhost:3000) to call Ollama (CORS)
$env:OLLAMA_ORIGINS = "http://localhost:3000"

# 4) Start Ollama if it isn't already (in another window if you like)
ollama serve

# 5) Start the web app
npm run dev
```

Open http://localhost:3000 in your browser. If you see models in the dropdown, you're ready to chat.

## Prerequisites

- Node.js 18+ (recommended) — download from https://nodejs.org/
- Ollama (Windows/macOS/Linux) — install from https://ollama.ai/

Ensure your system has enough RAM/VRAM for the model sizes you choose.

## Step‑by‑Step Setup

### 1) Install dependencies

```powershell
npm install
```

### 2) Prepare Ollama (models)

Pull at least one small model so the app has something to talk to:

```powershell
ollama pull tinyllama
# alternatives (small → balanced):
# ollama pull llama3.2:1b-instruct
# ollama pull mistral
# ollama pull phi3
# You can pull any other model you want.
```

List installed models:

```powershell
ollama list
```

### 3) Enable CORS so the browser can call Ollama

Because the React dev server runs on http://localhost:3000 and Ollama runs on http://localhost:11434, the browser needs CORS allowed by Ollama:

```powershell
# Allow requests from the Vite dev server
$env:OLLAMA_ORIGINS = "http://localhost:3000"

# If you want to persist for future sessions (requires restart of Ollama afterward):
setx OLLAMA_ORIGINS "http://localhost:3000"
```

Then start (or restart) Ollama in a terminal that has the environment variable set:

```powershell
ollama serve
```

Notes:

- To allow multiple origins, separate them with commas, e.g. `"http://localhost:3000,http://127.0.0.1:3000"`.
- If using a different dev port, update the origin accordingly.

### 4) Run the web app

```powershell
npm run dev
```

Visit http://localhost:3000.

### 5) Verify connectivity

You can directly query Ollama’s tags endpoint to confirm it’s reachable and CORS‑enabled:

```powershell
Invoke-RestMethod -Uri "http://localhost:11434/api/tags" -Method GET
```

If this returns JSON with your models, the UI should list them as well.

## Usage

1. Select a model from the dropdown.
2. Type a prompt and press Enter or click Send.
3. The assistant’s reply will appear below your message.
4. Use “Clear Chat” to reset the conversation.

Tip: Replies are non‑streamed by default (the full message appears at once). Longer prompts may take a bit to return.

## Configuration

- Ollama base URL: The app assumes `http://localhost:11434`. If yours differs, update the fetch URLs in `src/App.jsx`.
- Dev server port: Change `server.port` in `vite.config.js` if 3000 is occupied.
- Models list: The dropdown is populated from `GET /api/tags`.

Future enhancement ideas (optional):

- Environment variable (e.g., `VITE_OLLAMA_BASE_URL`) to avoid editing code
- Streaming responses with server‑sent events (SSE)
- Prompt templates and system messages

## Troubleshooting

Common issues and fixes:

### “Could not connect to Ollama server”

- Confirm Ollama is running: `ollama serve`
- Check the endpoint: `Invoke-RestMethod -Uri "http://localhost:11434/api/tags"`
- Ensure CORS is set: `$env:OLLAMA_ORIGINS = "http://localhost:3000"` and restart Ollama

### No models appear in the dropdown

- Pull a model: `ollama pull tinyllama` (or any other you prefer)
- Verify: `ollama list`
- Restart the app and refresh the page

### CORS / “Failed to fetch” in the browser console

- Double‑check `OLLAMA_ORIGINS`
- Ensure you started Ollama in a terminal that inherited the env var
- If using a different port, update both `OLLAMA_ORIGINS` and the UI URL

### Port 3000 already in use

Edit `vite.config.js`:

```js
server: { port: 3001 }
```

Then update `OLLAMA_ORIGINS` to `http://localhost:3001` and restart Ollama.

## FAQ

**Does this require the internet?** No, everything runs locally once models are downloaded.

**Can I use larger models?** Yes, as your hardware allows. Expect slower responses and higher memory use.

**Does the app stream tokens?** Not yet. It requests full responses. You can add streaming later.

**Where do I change the default model?** The UI selects the first model returned by Ollama; you can change it from the dropdown.

## Project Structure

```
HW1/
├─ src/
│  ├─ App.jsx          # Main chat component
│  ├─ App.css          # Chat UI styles
│  ├─ main.jsx         # React entry
│  └─ index.css        # Global styles
├─ index.html          # HTML template
├─ package.json        # Scripts & deps
├─ vite.config.js      # Dev server config
└─ README.md           # This guide
```

## Build and Preview

Create a production build and preview locally:

```powershell
npm run build ; npm run preview
```

The static site is generated into `dist/`.

## Notes on Privacy & Security

- Your prompts and responses stay on your machine (local Ollama). No cloud calls are made by this UI.
- Be mindful of what you paste into prompts if your workstation is shared.

—

MIT License. Use freely for learning and personal projects.
