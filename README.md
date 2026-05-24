# ResearchFlow Android

Multi-phase research orchestration system with provider abstraction and bridge architecture.

```text
Android Client (Compose + Room)
        │
        ▼
Bridge Server (FastAPI, anti-corruption layer)
        ├──► Multi-provider search routing (OpenAI/Gemini/Anthropic/Groq/OpenRouter)
        └──► NotebookLM CLI orchestration (create notebook, add sources, generate artifacts)
```

Core technical value:
- orchestrating multi-step research workflows on mobile
- keeping provider differences behind one app contract
- isolating NotebookLM CLI/browser automation behind a stable bridge boundary

## Architecture Overview

### Bridge server pattern
The Android app does not call NotebookLM CLI directly. A local bridge server provides a stable HTTP contract and hides:
- CLI process execution
- auth/session checks
- output normalization
- provider-specific integration details

This is intentionally an anti-corruption layer: unstable or heterogeneous external behavior is adapted before it reaches app code.

### Provider abstraction layer
The app uses one search contract (`SearchApi.search`) regardless of provider. The bridge routes requests by provider and normalizes response shape to:
- `title`
- `url`
- `reason`
- `type`

Current provider adapters:
- OpenAI
- Gemini
- Anthropic
- Groq (OpenAI-compatible)
- OpenRouter (OpenAI-compatible)

### NotebookLM workflow integration
NotebookLM integration is treated as a workflow problem, not a direct API call:
1. Create notebook when needed
2. Add deduplicated sources
3. Trigger artifact generation and persist task identifiers

### Local-first data architecture
The app persists workflow state locally:
- Room: threads, messages, sources, artifacts
- DataStore: settings (bridge URL, source limit, provider/model)
- EncryptedSharedPreferences: provider API keys (BYOK)

## Technical Highlights

- Multi-step orchestration flow from query to persisted research state
- Unified SearchApi contract across five provider routes
- Bridge anti-corruption layer for NotebookLM CLI and provider differences
- Explicit thread lifecycle with status transitions (`ACTIVE`, `RESEARCHING`, `COMPLETED`, `FAILED`)
- Source deduplication and bounded source-limit enforcement before insert
- Build-time environment segregation (debug local-network allowances, release hardening)

## Implementation Details

### Tech stack
- Android: Kotlin, Jetpack Compose, Navigation Compose, Hilt
- Persistence: Room, DataStore, EncryptedSharedPreferences
- Networking: Retrofit, OkHttp, Moshi
- Background: WorkManager (present; partial orchestration role)
- Bridge: FastAPI + Uvicorn (Python)

### Key components and responsibilities
- `ChatViewModel`: query orchestration, thread transitions, search execution, notebook handoff trigger, artifact request trigger
- `ResearchRepository`: persistence boundary + bridge API access
- `SearchApi`: app-level unified search request contract
- `BridgeApi`: notebook/auth/artifact bridge contract
- `bridge-server/server.py`: provider routing + NotebookLM CLI adaptation

### Build variants and config
- Debug:
  - local cleartext config for emulator/host development (`10.0.2.2`)
- Release:
  - no debug network security config inheritance
  - backup/data extraction hardened in manifest

## Limitations and Tradeoffs

This repository intentionally documents constraints rather than hiding them.

- Artifact status lifecycle is only partially implemented (task start + persistence exist; full polling/reconciliation remains).
- Orchestration is currently centered in `ChatViewModel`; worker-based end-to-end orchestration is not fully realized yet.
- Bridge runtime is a local dependency; operational reliability depends on local environment and auth state.
- Provider outputs may vary; bridge currently relies on JSON extraction patterns that can require maintenance.
- Local-first architecture avoids mandatory cloud backend but introduces setup friction for some users.

For a structured status matrix, see [`docs/IMPLEMENTATION_STATUS.md`](./docs/IMPLEMENTATION_STATUS.md).

## Documentation Map

- Architecture: [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md)
- Orchestration workflow: [`docs/ORCHESTRATION_FLOW.md`](./docs/ORCHESTRATION_FLOW.md)
- Technical rationale: [`docs/ENGINEERING_DECISIONS.md`](./docs/ENGINEERING_DECISIONS.md)
- Implementation status: [`docs/IMPLEMENTATION_STATUS.md`](./docs/IMPLEMENTATION_STATUS.md)
- Bridge details: [`bridge-server/README.md`](./bridge-server/README.md)

## Setup

### Requirements
- Android Studio + JDK 17
- Android SDK 35
- Python 3.10+
- Local NotebookLM CLI environment configured on bridge host
- At least one provider API key

### Bridge server
```bash
cd bridge-server
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Set path to your local codex-notebooklm environment if needed
export CODEX_NOTEBOOKLM_DIR="/path/to/codex-notebooklm"

python server.py
```

Bridge defaults to `http://localhost:8080`.

### Android app
1. Open project in Android Studio.
2. Build and run `app` module.
3. Set bridge URL in Settings.
   - Emulator default: `http://10.0.2.2:8080`
4. Add provider API key(s) in Settings.
5. Start a query from Chat screen.

### Validation
```bash
./gradlew testDebugUnitTest lintDebug assembleDebug
python -m py_compile bridge-server/server.py
```

## Security Notes
- Do not hardcode provider keys.
- Keep bridge on trusted network/local machine.
- Debug network exceptions are intentionally scoped away from release builds.
