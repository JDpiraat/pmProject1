# Project plan (detailed)

Purpose
- Provide a single source of truth and an execution roadmap for the Project Management MVP. Each Part below contains checklists, tests, and success criteria to guide incremental work.

Goals
- Deliver a Dockerized Next.js frontend + FastAPI backend MVP with a persistent Kanban and an AI chat able to create/edit/move cards.
- Ensure reproducible local development, meaningful integration tests, and a clear path for incremental enhancements.

Scope & constraints
- Hardcoded auth (user/password) for the MVP.
- Single Kanban board per user.
- Local deployment only (Docker).
- OpenRouter is used for AI (model: openai/gpt-oss-120b); OPENROUTER_API_KEY is read from .env.
- No production-grade scaling, external auth providers, or hosted deployments in this MVP.

Acceptance criteria (high level)
- App runs in Docker and serves frontend at / and API at /api/*.
- Kanban persists to SQLite and survives container restarts.
- AI chat can return structured outputs that produce deterministic board updates when requested.
- Integration tests validate core end-to-end flows; unit tests cover important modules where sensible.

Working agreements
- Keep changes small and incremental; run tests locally before committing.
- Add an owner and set todo status to in_progress in the session DB before starting a Part.
- Live OpenRouter tests are optional and should be skipped when OPENROUTER_API_KEY is missing.
- Include the required commit trailer when creating commits (see repo rules).

How to use this document
- Treat Parts 2..10 as sequential milestones. Update docs and the session todos table as work progresses.
- Prefer integration tests for end-to-end validation; guard AI-dependent tests on OPENROUTER_API_KEY.
- When uncertain about scope or design, ask the user (use ask_user tool).

## Part 1: Plan (current)

Checklist
- [x] Review root AGENTS.md and existing documentation.
- [x] Enrich this plan with detailed steps, tests, and success criteria.
- [x] Create frontend/AGENTS.md that documents the existing frontend code.
- [x] Get user approval before starting Part 2.

Tests
- None for this step.

Success criteria
- Plan is detailed, actionable, and approved by the user.
- frontend/AGENTS.md accurately reflects current frontend architecture.

## Part 2: Scaffolding (Docker + FastAPI + scripts)

Purpose
- Provide a minimal reproducible container that serves the frontend and exposes a health and example API endpoint.

Deliverables
- Dockerfile, optional docker-compose, cross-platform scripts in scripts/, minimal FastAPI app with /health and /api/example, README notes.

Approach
- Minimal FastAPI app in backend/ with a health checker and static file serving from frontend/build or ./static.
- Use uv as the package manager in the container; keep the image small and debuggable.
- Provide start/stop scripts for macOS, Linux (shell scripts), and Windows (PowerShell).

Implementation notes
- Ensure the container exposes port 8000 and respects --env-file for secrets.
- Disable pagers and verbose logs to simplify CI usage.
- Add a simple readiness probe (/health) used by tests.

Tests
- Unit test for /health handler.
- Integration test: build image, run container (detached), verify /health and /api/example respond.

Success criteria
- Container starts with a single command and serves both HTML at / and JSON at the API endpoint.
- Start/stop scripts work on supported platforms or are clearly documented when skipping.

Risks & mitigations
- Platform script differences: keep scripts minimal and well-documented; validate on at least one platform.

## Part 3: Add in Frontend (static build served by backend)

Purpose
- Integrate the existing Next.js frontend as a static build served by the backend to reflect production behavior.

Deliverables
- Frontend static build setup, backend static file routing, integration test that checks UI renders key elements.

Approach
- Configure Next.js to export a static build (npm run build -> out/) and copy build artifacts into backend/static during Docker build.
- Verify that Kanban UI elements exist (board container, columns) using Playwright in CI.

Tests
- Frontend unit tests unchanged.
- Integration test that requests / and asserts known DOM selectors exist.

Success criteria
- The app loads the Kanban UI at / via the backend and tests pass.

Implementation notes
- Keep build steps documented in README; add a script to produce build artifacts for Docker.

## Part 4: Fake user sign-in experience

Purpose
- Provide a simple gated experience where unauthenticated users see a login screen and authenticated users see their Kanban.

Deliverables
- Login UI, hardcoded credentials (user/password), logout flow, session handling (in-memory or cookie), tests for flows.

Approach
- Implement client-side login that stores a short-lived session token; backend enforces "signed-in user" on API calls.
- Keep session storage ephemeral (in-memory) for MVP.

Tests
- Unit tests for login form and client validation.
- Integration tests for end-to-end login -> view Kanban -> logout.

Success criteria
- Login and logout flows are reliable and tested.

Security note
- Clearly document in README that credentials are hardcoded and not secure; plan for later replacement.

## Part 5: Database modeling

Purpose
- Define a simple, normalized SQLite schema to persist users, boards, columns, cards, and ordering information.

Deliverables
- JSON schema proposal in docs/, migration notes, and rationale.

Approach
- Keep the schema minimal: users(id, username, password_hash), boards(id, user_id), columns(id, board_id, title, position), cards(id, column_id, title, body, position).
- Use simple integer primary keys and order fields for stable ordering.

Tests
- Unit test that validates the JSON schema structure and a small migration sanity check.

Success criteria
- Schema is reviewed and approved; a migration path is documented.

## Part 6: Backend API (persistent Kanban)

Purpose
- Implement CRUD endpoints that persist Kanban state to SQLite and scope data to the signed-in user.

Deliverables
- Endpoints for boards, columns, cards, ordering updates, input validation, and error handling.

Approach
- Keep handlers thin: validate input, perform DB operations, return clear error codes.
- Centralize DB setup on startup; create DB if missing.

Tests
- Unit tests for each handler and service layer (mock DB where useful).
- Integration tests that run against a real SQLite DB file.

Success criteria
- API persisting data across restarts and passing tests.

Operational notes
- Include DB path config and ensure file permissions are documented for Docker volume mounting.

## Part 7: Frontend + Backend integration

Purpose
- Replace in-memory state with API calls and add UX improvements (optimistic UI, error handling).

Deliverables
- API-backed frontend data layer, updated drag-and-drop handling using server ids, and Playwright E2E tests.

Approach
- Map backend numeric ids to prefixed client ids for drag-and-drop stability; strip prefix before API calls.
- Use optimistic updates for common flows (move card) and reconcile with server responses.

Tests
- Update unit tests for API-driven components.
- End-to-end Playwright tests that exercise create, move, edit, and delete flows.

Success criteria
- Kanban persists across reloads and UX is stable under typical operations.

Performance note
- Keep payloads minimal; only send changed cards/columns where possible.

## Part 8: AI connectivity (OpenRouter)

Purpose
- Add a backend client to talk to OpenRouter and provide a /api/chat endpoint used by the frontend.

Deliverables
- Minimal OpenRouter client, /api/chat route, environment-based API key loading, and guarded live tests.

Approach
- Read OPENROUTER_API_KEY from .env; keep the base URL hardcoded per current plan.
- Implement timeouts and clear error handling for network failures.

Tests
- Unit tests: 500 when API key missing; error paths.
- Integration tests: optional live call guarded by presence of OPENROUTER_API_KEY.

Success criteria
- Reliable connectivity and clear test guards for live calls.

Operational notes
- Document how to set OPENROUTER_API_KEY and how to skip live tests.

## Part 9: AI structured outputs for Kanban updates

Purpose
- Define and validate a Structured Output schema so the AI can propose deterministic board updates.

Deliverables
- JSON Schema for model outputs, server-side validator, and an application layer that applies validated updates.

Approach
- Keep schema strict and minimal (e.g., list of operations: create_card, update_card, move_card) and fail loudly on unexpected shapes.
- Always preview structured changes in logs and only apply validated diffs.

Tests
- Unit tests for schema validation and state application logic.
- Integration tests for the transform path (mock model responses).

Success criteria
- AI-driven updates are predictable, validated, and testable.

## Part 10: AI chat sidebar UI

Purpose
- Provide a usable chat UI that shows conversation history and allows the user to accept AI-suggested board updates.

Deliverables
- Sidebar chat component, conversation history persistence (session), UI controls to apply/reject updates, and tests.

Approach
- Show model responses with an explicit "Apply suggested changes" control; do not auto-apply.
- Keep the UI responsive and align to the project's color scheme.

Tests
- Unit tests for UI components.
- Integration tests for the flow: ask -> get structured suggestion -> apply -> verify board updated.

Success criteria
- Clear UX with an explicit apply step; chat-driven updates reflect correctly in the Kanban.


Appendix: Delivery workflow
- For each Part, create a todo in the session DB with an owner and set status to in_progress before starting.
- Run unit tests and integration tests locally; update the plan with notes after major changes.
- Keep PRs small and target one Part per PR where feasible.
