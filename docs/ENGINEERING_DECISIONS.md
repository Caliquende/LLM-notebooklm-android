# Engineering Decisions

## 1) Why a FastAPI bridge server (instead of direct mobile integration)

**Decision:** Use a local FastAPI bridge between Android and NotebookLM/provider operations.

**Rationale:**
- NotebookLM is integrated through CLI/browser automation, not a stable mobile-native API.
- Mobile client should not own CLI process orchestration.
- Bridge centralizes provider routing and response normalization.

**Consequence:**
- Adds one runtime component users must operate locally.
- In exchange, app-side contracts remain cleaner and easier to evolve.

## 2) Why Room database (local-first architecture)

**Decision:** Persist threads/messages/sources/artifacts in Room.

**Rationale:**
- Supports local-first workflow and state continuity.
- Enables explicit thread lifecycle tracking and incremental updates.
- Aligns with “no mandatory cloud backend” scope for current version.

**Consequence:**
- Local data portability is limited by current backup posture.
- Schema evolution discipline becomes important as workflow grows.

## 3) Why multiple LLM providers

**Decision:** Support multiple provider routes in bridge (`openai`, `gemini`, `anthropic`, `groq`, `openrouter`).

**Rationale:**
- Reduces single-provider operational risk.
- Enables user BYOK flexibility.
- Allows swapping provider/model combinations without app contract changes.

**Consequence:**
- Output quality/format variability requires defensive JSON extraction and normalization.
- More provider-specific failure paths to maintain.

## 4) Environment segregation (debug vs release)

**Decision:** Keep cleartext exceptions debug-only; harden release manifest.

**Rationale:**
- Development requires emulator-to-host access (`10.0.2.2`) in many setups.
- Release should avoid inheriting debug network exceptions.
- Sensitive backup behavior should be explicitly controlled.

**Consequence:**
- Dev UX remains practical.
- Production posture is stricter by default.

## 5) NotebookLM CLI + browser automation approach

**Decision:** Build NotebookLM integration around CLI calls from bridge server.

**Rationale:**
- Works within current external constraints where direct public API access is not available.
- Keeps automation complexity out of Android runtime.

**Consequence / Tradeoff:**
- Fragile against upstream UI/CLI changes.
- Operational dependency on local environment health and auth session state.
- Requires clear fallback behavior and explicit user-visible error paths.

## 6) Current orchestration placement

**Decision (current implementation state):** Main orchestration currently lives in `ChatViewModel`; worker path is present but partial.

**Rationale:**
- Fast path to deliver end-to-end behavior.

**Consequence:**
- Background reliability model is incomplete.
- Future hardening should shift long-running orchestration to WorkManager with explicit retries and status reconciliation.
