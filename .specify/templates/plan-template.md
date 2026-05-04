# Implementation Plan: [FEATURE]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]
**Input**: Feature specification from `/specs/[###-feature-name]/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command. See `.specify/templates/plan-template.md` for the execution workflow.

## Summary

[Extract from feature spec: primary requirement + technical approach from research]

## Technical Context

<!--
  ACTION REQUIRED: Replace the content in this section with the technical details
  for the project. The structure here is presented in advisory capacity to guide
  the iteration process.
-->

**Language/Version**: [e.g., Python 3.11, Swift 5.9, Rust 1.75 or NEEDS CLARIFICATION]  
**Primary Dependencies**: [e.g., FastAPI, UIKit, LLVM or NEEDS CLARIFICATION]  
**Storage**: [if applicable, e.g., PostgreSQL, CoreData, files or N/A]  
**Testing**: [e.g., pytest, XCTest, cargo test or NEEDS CLARIFICATION]  
**Target Platform**: [e.g., Linux server, iOS 15+, WASM or NEEDS CLARIFICATION]
**Project Type**: [e.g., library/cli/web-service/mobile-app/compiler/desktop-app or NEEDS CLARIFICATION]  
**Performance Goals**: [domain-specific, e.g., 1000 req/s, 10k lines/sec, 60 fps or NEEDS CLARIFICATION]  
**Constraints**: [domain-specific, e.g., <200ms p95, <100MB memory, offline-capable or NEEDS CLARIFICATION]  
**Scale/Scope**: [domain-specific, e.g., 10k users, 1M LOC, 50 screens or NEEDS CLARIFICATION]

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

Verify compliance with `.specify/memory/constitution.md` (Church of Nekosan + Spec Kit Testing Constitution):

- **Stack**: Angular on Cloudflare Pages; .NET API in Docker on Cloud Run (scale to zero); FastEndpoints for application endpoints; Swashbuckle/OpenAPI/Swagger UI in development only; PostgreSQL on Neon (scale to zero, shared tables); Auth0; images on Docker Hub; Cloudflare in front of API for DDoS, rate limits, bot/traffic filtering, edge caching.
- **Tenancy / data**: Religion-scoped rows include `religion_id` or equivalent tenant boundary; cross-religion access denied by default; global/shared-table queries explicitly justified; strict migrations cover schema changes; no manual DB edits; destructive changes include rollback/mitigation; Cloud Run startup migrations are idempotent.
- **Auth / security**: Auth0 validates identity; server-side authorization checks authenticated user plus religion membership/role; frontend checks are UX-only; untrusted user content is validated/sanitized; sensitive events and moderation/admin actions are logged/auditable.
- **APIs**: Stateless; persistent state in Postgres only; collection endpoints include `limit` and `offset` with documented default/max; consistent response and error shapes; UTC timestamps; consistent IDs; breaking changes update contracts and migration notes.
- **Environments / ops**: Dev / Staging / Prod use separate Neon DBs, Cloud Run services, and secrets; local `docker-compose` includes PostgreSQL and MinIO if file storage is used; no committed or baked-in secrets; Serilog structured JSON logs, correlation IDs, health/readiness endpoints; Sentry error tracking/performance/trace context across frontend and backend; Neon uses low max connections, pooling, and short-lived DbContext instances.
- **File storage**: If file/blob storage is introduced, hosted environments use Cloudflare R2; local Docker Compose and local/CI tests use MinIO; PostgreSQL stores metadata/references, not large binary payloads.
- **Caching / edge**: API responses cached only when explicitly safe; authenticated/user-specific responses not edge-cached unless keyed and justified; static assets use hashed filenames where practical.
- **Quality / UX**: Functional style where appropriate; factories test-only without business rules; xUnit and .NET Testcontainers for backend tests; use xUnit Theories for data-varied tests; tests assume parallel execution and prior runs, using unique data/scoped resources/cleanup/idempotent setup; Angular unit tests use Jasmine/Karma; Angular component tests use Angular Testing Library; frontend browser tests use Playwright where appropriate; E2E tests use Cypress; Storybook supports visual regression testing; UI targets WCAG 2.1 AA where practical and key flows are keyboard-accessible.
- **PR gates / delivery**: Pull requests are focused vertical slices or justified horizontal cross-cutting changes; Sonar static analysis runs via GitHub Actions and passes on PRs; Codecov runs via GitHub Actions on PRs; relevant changed/added files meet 95% coverage; Repowise-generated repository documentation is regenerated (or confirmed unchanged) and committed with the PR so Repowise stays current.

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
├── contracts/           # Phase 1 output (/speckit-plan command)
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)
<!--
  ACTION REQUIRED: Replace the placeholder tree below with the concrete layout
  for this feature. Delete unused options and expand the chosen structure with
  real paths (e.g., apps/admin, packages/something). The delivered plan must
  not include Option labels.
-->

```text
# [REMOVE IF UNUSED] Option 1: Single project (DEFAULT)
src/
├── models/
├── services/
├── cli/
└── lib/

tests/
├── contract/
├── integration/
└── unit/

# [REMOVE IF UNUSED] Option 2: Web application (when "frontend" + "backend" detected)
backend/
├── src/
│   ├── models/
│   ├── services/
│   └── api/
└── tests/

frontend/
├── src/
│   ├── components/
│   ├── pages/
│   └── services/
└── tests/

# [REMOVE IF UNUSED] Option 3: Mobile + API (when "iOS/Android" detected)
api/
└── [same as backend above]

ios/ or android/
└── [platform-specific structure: feature modules, UI flows, platform tests]
```

**Structure Decision**: [Document the selected structure and reference the real
directories captured above]

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |
