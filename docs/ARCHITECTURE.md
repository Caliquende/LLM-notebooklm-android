# Architecture

## System Context

ResearchFlow is an orchestration system split across an Android client and a local bridge server.

```text
┌──────────────────────────────┐
│ Android App (Jetpack Compose)│
│ - Thread orchestration       │
│ - Local state persistence    │
│ - User-driven artifact calls │
└──────────────┬───────────────┘
               │ HTTP (Retrofit)
               ▼
┌──────────────────────────────┐
│ Bridge Server (FastAPI)      │
│ - API boundary for mobile    │
│ - Provider routing (/search) │
│ - NotebookLM CLI adaptation  │
└───────┬─────────────┬────────┘
        │             │
        ▼             ▼
┌──────────────┐   ┌──────────────────────┐
│ LLM Providers│   │ NotebookLM CLI       │
│ OpenAI etc.  │   │ + browser automation │
└──────────────┘   └──────────────────────┘
```

## Bridge Pattern and Anti-Corruption Layer

NotebookLM is not consumed directly by the Android app. The bridge server isolates mobile code from:
- CLI execution details
- browser-automation lifecycle
- inconsistent output formats
- auth/session handling concerns

This makes the bridge an anti-corruption layer: app-facing contracts stay stable even if NotebookLM command behavior changes.

## Provider Abstraction Architecture

Provider differences are hidden behind one app-level endpoint:
- App uses `SearchApi.search(SearchRequest)`.
- Bridge receives `/search` and routes to provider-specific adapter logic.
- Bridge normalizes each provider response to a shared schema:
  - `title`, `url`, `reason`, `type`

Current provider adapters in `bridge-server/server.py`:
- OpenAI (`responses` API)
- Gemini
- Anthropic
- Groq (OpenAI-compatible)
- OpenRouter (OpenAI-compatible)

## Data Flow

### Research request flow
1. User submits query from `ChatScreen`.
2. `ChatViewModel` creates/reuses a thread and sets status to `RESEARCHING`.
3. ViewModel calls unified `SearchApi`.
4. Bridge routes request to selected provider and returns normalized results.
5. Repository deduplicates and persists sources in Room.
6. If bridge is healthy, notebook creation/source handoff runs through bridge endpoints.
7. Thread status transitions to `COMPLETED` or `FAILED`.

### Artifact flow (current)
1. User selects artifact type.
2. App creates `ArtifactEntity` in `PENDING`.
3. Bridge starts generation and returns a `taskId`.
4. App persists `taskId` and marks artifact `GENERATING`.
5. Polling lifecycle is only partially implemented (see `IMPLEMENTATION_STATUS.md`).

## Local-First State Management

Room stores the operational state machine:
- `ThreadEntity`: lifecycle and notebook binding
- `MessageEntity`: user/system timeline
- `SourceEntity`: deduped sources + handoff status
- `ArtifactEntity`: artifact request state

DataStore and encrypted preferences store settings and API keys:
- bridge URL
- source limit
- selected provider/model
- BYOK provider keys (`EncryptedSharedPreferences`)

## Build-Time Environment Segregation

- Debug build allows local bridge cleartext for emulator/dev host.
- Release build excludes debug network security config and disables backup.
- This keeps local development practical while preserving stricter production posture.
