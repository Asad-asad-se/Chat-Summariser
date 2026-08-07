# Chat Summarizer

A lightweight, installable web app that uses AI to summarize long chat exports. Paste in chat text or upload a `.txt` export, choose how many recent messages to analyze, and get an instant breakdown of key topics and important messages.

## Features

- **Two Input Methods** — Paste chat text directly or upload a `.txt` chat export file.
- **Configurable Message Window** — Summarize the last N messages (default 250), a custom count, or the entire chat.
- **AI-Powered Summarization** — Sends the selected messages to the Anthropic API (Claude) and returns:
  - 3–5 main topics discussed
  - 5–8 important messages or key decisions
- **Clean Results UI** — Topics and key messages are rendered as numbered, styled cards.
- **Installable PWA** — Includes a web app manifest and service worker, so it can be installed to a device home screen and used like a native app.
- **Error Handling & Loading States** — Friendly error messages for invalid files or failed requests, plus a loading indicator while summarizing.

## How It Works

1. The user pastes chat text or uploads a `.txt` file, which is read via the File API.
2. A message-count selector trims the input to the last N lines (or keeps everything if "All" is selected).
3. On clicking **Summarize Chat Now!**, the app sends the trimmed text to the Anthropic Messages API with a prompt asking for a structured JSON summary (topics + important messages).
4. The JSON response is parsed and rendered into the results section as topic and message cards.
5. If the browser supports installation, a prompt lets the user install the app as a PWA; a registered service worker enables offline app-shell caching.

## Tech Stack
- **Frontend:** HTML, JavaScript (vanilla), Tailwind CSS
- **AI:** Anthropic Messages API (Claude)
- **PWA:** Web App Manifest + Service Worker

## Project Structure
```
Chat-Summariser/
├── index.html          # App UI and layout
├── app.js               # Core logic: file handling, API calls, rendering, PWA install
├── service-worker.js    # Service worker for offline/installable support
└── manifest.json         # PWA manifest (app name, icons, theme color)
```

## Getting Started

Since this is a static PWA, you can run it with any static file server:

```bash
# Using Python
python -m http.server 8000

# or using Node's http-server
npx http-server .
```

Then open `http://localhost:8000` in your browser.

> **Note:** The app calls the Anthropic API directly from the browser. For production use, route requests through a backend proxy so API credentials aren't exposed client-side.

## Usage

1. Paste your chat text or upload a `.txt` export.
2. Pick how many recent messages to include (default: last 250).
3. Click **Summarize Chat Now!**
4. View the generated topics and key messages.

## Author
Muhammad Asad Ullah
