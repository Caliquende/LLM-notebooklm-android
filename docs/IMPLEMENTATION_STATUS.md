# Implementation Status

## Feature Matrix

| Area | Status | Evidence | Notes |
|---|---|---|---|
| Thread creation and lifecycle states | Complete | `ChatViewModel`, `ThreadEntity`, `ThreadDao` | ACTIVE/RESEARCHING/COMPLETED/FAILED transitions are implemented. |
| Unified app search contract | Complete | `SearchApi.kt`, `ChatViewModel.startResearch` | Single `SearchRequest` used from app to bridge. |
| Bridge provider routing | Complete | `bridge-server/server.py` `/search` | Routes across OpenAI, Gemini, Anthropic, Groq, OpenRouter. |
| Source deduplication and source-limit enforcement | Complete | `ResearchRepository.addSources`, `SourceSelectionTest` | Existing + in-batch duplicate filtering done before slot limiting. |
| Notebook creation and source handoff | Partial | `ChatViewModel`, `ResearchRepository.addSourcesToNotebook`, bridge endpoints | Works on success path; resiliency and retry orchestration can be strengthened. |
| Artifact generation request + taskId persistence | Partial | `ChatViewModel.requestArtifact`, `ArtifactDao.updateTaskInfo` | Task start is implemented, but full status polling lifecycle is incomplete. |
| Worker-based orchestration | Partial | `NotebookHandoffWorker.kt` | Worker exists but currently minimal relative to intended role. |
| Notebook auth management via bridge | Complete | `SettingsViewModel`, `/auth/status`, `/auth/login` | User can trigger login and check auth state. |
| Debug/release network posture separation | Complete | `app/src/debug/...network_security_config.xml`, main manifest | Cleartext network exception remains debug-scoped. |
| Automated quality/security checks | Partial | `.github/workflows/*.yml`, `qa-auditor-report.md` | CI and scans exist; broader automated contract/integration coverage remains limited. |

## Known Limitations

1. Artifact status reconciliation is not end-to-end complete.
2. Orchestration is still ViewModel-heavy instead of fully worker-driven.
3. Bridge depends on local CLI/browser automation environment health.
4. Provider output parsing depends on extracting JSON-like responses, which can drift.
5. Runtime bridge URL resolution currently uses blocking access in interceptor (`runBlocking`).
6. End-to-end test coverage is still narrow compared to system complexity.

## Tradeoffs Made

- **Local-first over backend centralization:** fewer external dependencies, but local setup burden.
- **Bridge boundary over direct integration:** cleaner mobile contracts, but additional runtime component.
- **Provider diversity over single-vendor simplicity:** better resilience/options, but higher adapter complexity.
- **Fast delivery path over full background orchestration:** working pipeline sooner, with acknowledged reliability debt.

## Priority Areas for Improvement

1. Implement robust artifact polling and terminal state updates.
2. Move long-running handoff/generation orchestration to WorkManager chains.
3. Add integration tests for bridge contract and provider routing edge cases.
4. Replace blocking bridge URL resolution strategy with cached/async-safe approach.
5. Add stronger observability around failures (structured logs + error classification).
