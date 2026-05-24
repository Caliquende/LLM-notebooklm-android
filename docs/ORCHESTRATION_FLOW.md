# Orchestration Flow

## Multi-Phase Pipeline

Current pipeline behavior is orchestrated in app + bridge layers.

```text
Query Intake
   │
   ▼
[1] Search
    - Route provider in bridge (/search)
    - Normalize result schema
   │
   ▼
[2] Summarize (message-level)
    - System message records search outcome
    - Source count and inserted count persisted
   │
   ▼
[3] Synthesize
    - Optional NotebookLM handoff
    - Optional artifact generation request
   │
   ▼
[4] Persist
    - Room entities updated (thread/message/source/artifact)
    - Thread status updated (COMPLETED/FAILED)
```

## Thread Lifecycle

```text
ACTIVE
  │ (startResearch)
  ▼
RESEARCHING
  ├─ success path ───────────────► COMPLETED
  └─ exception / terminal failure ► FAILED
```

Notes:
- New query can reuse an existing thread and append user message.
- Sources are deduplicated before insert.
- Source limit is enforced from DataStore.

## Provider Routing Logic

`POST /search` in bridge server performs runtime routing:
- `openai` → `_search_openai`
- `gemini` → `_search_gemini`
- `anthropic` → `_search_anthropic`
- `groq` → `_search_openai_compatible` (Groq base URL)
- `openrouter` → `_search_openai_compatible` (OpenRouter base URL)

If provider is unsupported, bridge returns `400`.
If API key is missing, bridge returns `401`.
Provider/API parse failures are mapped to `502`.

## Error Boundaries and Fallback Strategies

### Boundary A: App-level input and configuration
- Missing API key: block execution and surface settings banner.
- Invalid bridge URL: request continues with Retrofit base URL fallback behavior.

### Boundary B: Provider execution
- Provider-specific errors are translated into HTTP errors.
- ViewModel maps common classes of failures to user-facing messages (401/402/404/429 patterns).

### Boundary C: NotebookLM handoff
- Bridge health is checked.
- Handoff runs in a guarded `try/catch` so research completion does not hard-fail purely on NotebookLM add failure.

### Boundary D: Artifact generation
- Artifact row is created first for traceability.
- On generation request failure, artifact is marked `FAILED`.
- On success, `taskId` is persisted with `GENERATING` state.
- Continuous polling/terminal reconciliation is still partial.

## Worker vs ViewModel Orchestration

`NotebookHandoffWorker` exists but is currently a minimal implementation.
Most active orchestration currently happens in `ChatViewModel`.
This is a known architecture gap and documented in `IMPLEMENTATION_STATUS.md`.
