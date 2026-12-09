---
type: synthesis
status: active
created: 2026-08-13
updated: 2026-08-13
tags:
  - knowledge-base/project
  - m6/architecture
---

# M6 Architecture Overview

The M6 workspace is intentionally split into separate runtimes. Each package owns a distinct part of the platform, so architectural changes should start by identifying the runtime boundary affected.

## Runtime Boundaries

| Area | Responsibility | Key Anchors |
|---|---|---|
| `m6/` | Angular UI, project/country screens, workflow-aware frontend behavior. | `m6/src/app/app.routes.ts`, `m6/src/app/features/project/project-detail/` |
| `m6-functions/` | Azure Function APIs, jobs, notifications, integrations, workflow entrypoints, Temporal client-side paths. | `m6-functions/src/functions/workflow/`, `m6-functions/src/services/workflowService.js` |
| `sovops-m6-default/` | Durable Temporal workflows, deterministic workflow code, activities, worker bootstrap. | `sovops-m6-default/src/workflows/`, `sovops-m6-default/src/activities/` |
| `ops-fm-doc/` | NestJS document generation from templates. | `ops-fm-doc/src/documents/`, `ops-fm-doc/src/templates/` |
| `m6-reference/` | Workflow definitions, rule definitions, and reference material. | `m6-reference/workflow/definition/`, `m6-reference/rule/` |

## Frontend Shape

The frontend is a standalone Angular app with `core`, `shared`, `layout`, and lazy-loaded `features`. The highest-risk area is `m6/src/app/features/project/project-detail/`, where the UI reconstructs workflow state and maps pages to workflow codes.

The project-detail workflow design separates a low-level workflow helper, a feature-level facade, a shared base strategy, and concrete workflow strategies. This keeps workflow-specific validation and actions out of the generic shell.

## Integration and Orchestration

`m6-functions/` exposes workflow APIs and background jobs. It is also the client-side bridge into some Temporal V2 paths through `@temporalio/client`.

`sovops-m6-default/` owns durable orchestration. Workflow code under `src/workflows/` must stay deterministic, while side effects belong in activities under `src/activities/` or shared service modules.

## Architectural Cautions

- Do not assume similarly named workflow helpers are interchangeable.
- Workflow row mapping depends on task trails, current state, reassignment history, and resubmission history.
- Some workflow functionality is transitioning between Functions and Temporal, so source evidence matters more than naming.
- Reference folders may contain historical artifacts; use code and targeted docs to resolve conflicts.

## Evidence

- `openwiki/architecture/overview.md`
- `openwiki/quickstart.md`
- Raw source folder: `Knowledge Base/01 Sources/raw/M6 OpenWiki/`.

## Related

- [[Knowledge Base/02 Wiki/Projects/M6/M6 Sovereign Operations Management]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Operations and Testing]]

