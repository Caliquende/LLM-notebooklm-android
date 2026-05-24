# Bridge Pattern Implementation

This service is the bridge (anti-corruption layer) between the Android client and external systems:
- LLM providers with different APIs
- NotebookLM CLI + browser automation workflow

It exposes a stable HTTP contract so mobile code does not depend on CLI process details or provider-specific response formats.

## Role in the Architecture

```text
Android App
   │ (Retrofit)
   ▼
Bridge Server (FastAPI)
   ├── Provider adapters (/search)
   └── NotebookLM orchestration endpoints
```

### Why this exists
- NotebookLM is integrated through CLI/browser automation, not a simple mobile-native API.
- Provider APIs differ in protocol and output shape.
- The bridge keeps app contracts stable while adapting external variability.

## API Contract

### Health and auth
- `GET /health`
  - Bridge status and best-effort auth signal
- `GET /auth/status`
  - NotebookLM authentication status
- `POST /auth/login`
  - Starts NotebookLM login flow on bridge host

### Notebook operations
- `POST /notebook/create`
  - Creates notebook
  - Request: `{ "title": "..." }`
  - Response: `{ "notebookId": "...", "title": "..." }`

- `POST /notebook/{id}/sources`
  - Adds source URLs to notebook
  - Request: `{ "urls": [{"url":"...","title":"...","type":"web|youtube|..."}] }`
  - Response: `{ "addedCount": n, "skippedCount": m, "skippedUrls": [...] }`

- `POST /notebook/{id}/artifacts`
  - Starts artifact generation
  - Request: `{ "artifactType": "audio|report|quiz|..." }`
  - Response: `{ "taskId": "...", "artifactType": "...", "status": "..." }`

- `GET /notebook/{id}/artifacts/{taskId}/status`
  - Polls artifact generation state

### Provider search
- `POST /search`
  - Request: `{ "query": "...", "provider": "...", "model": "...", "apiKey": "...", "maxResults": 15 }`
  - Response: `{ "query": "...", "results": [{"title":"...","url":"...","reason":"...","type":"..."}] }`

## Provider Routing Logic

Routing in `server.py`:
- `openai` → OpenAI responses API path
- `gemini` → Gemini generateContent path
- `anthropic` → Claude messages path
- `groq` → OpenAI-compatible adapter
- `openrouter` → OpenAI-compatible adapter

All adapters normalize output to the same result schema used by Android.

## Error Behavior

- Missing API key on `/search` → `401`
- Unsupported provider → `400`
- Provider/API parse failures → `502`
- Notebook CLI failures/timeouts → `500`/`504`
- Source add is partial-tolerant (returns skipped URLs)

## Runtime and Setup

```bash
cd bridge-server
pip install -r requirements.txt

# Optional: set codex-notebooklm location
export CODEX_NOTEBOOKLM_DIR="/path/to/codex-notebooklm"

python server.py
```

Default address: `http://localhost:8080`

Android emulator should use host alias: `http://10.0.2.2:8080`

## Operational Constraints

- This service depends on a functioning local NotebookLM CLI environment.
- Auth/session validity on the bridge host affects notebook operations.
- Provider response formats can drift and may require parser maintenance.
- Running this over untrusted networks is not recommended.
