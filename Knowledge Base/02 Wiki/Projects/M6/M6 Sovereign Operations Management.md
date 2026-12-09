---
type: project
status: active
created: 2026-08-13
updated: 2026-08-13
project_status: active
tags:
  - knowledge-base/project
  - m6
  - adb
---

# M6 Sovereign Operations Management

M6 Sovereign Operations Management is a multi-project workspace for Asian Development Bank sovereign operations financial-management workflows. It combines a workflow-aware Angular frontend, Azure Functions integration layer, Temporal worker, NestJS document-generation service, and reference data.

## Project Map

| Page | Focus |
|---|---|
| [[Knowledge Base/02 Wiki/Projects/M6/M6 Architecture Overview]] | Runtime boundaries and ownership across the repo. |
| [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows]] | Project-detail workflow families, task semantics, and backend/Temporal entrypoints. |
| [[Knowledge Base/02 Wiki/Projects/M6/M6 Country and Reporting Flows]] | Country UI, UCSR, country assessment, and reporting lifecycle behavior. |
| [[Knowledge Base/02 Wiki/Projects/M6/M6 Operations and Testing]] | Local commands, validation strategy, and operational cautions. |

## Workspace Components

- `m6/` owns the Angular 21 frontend and workflow-aware project/country screens.
- `m6-functions/` owns Azure Functions endpoints, integrations, notifications, jobs, and workflow API entrypoints.
- `sovops-m6-default/` owns Temporal workflows, activities, and durable orchestration.
- `ops-fm-doc/` owns document generation.
- `m6-reference/` stores workflow definitions, field rules, section rules, and master/reference material.

## Working Heuristics

- Prefer existing domain services, workflow facades, strategies, utilities, and constants before adding new helpers.
- Treat workflow behavior as trail-sensitive: task ownership, preparer/reviewer resolution, returns, resubmissions, and `Not Started` states often depend on history rather than current status alone.
- Check the implementation path before changing workflow behavior because some areas are split between Functions and Temporal.
- Validate close to the changed code first, then run package-level build, lint, or coverage checks when the change crosses boundaries.

## Evidence

- Source: local repo OpenWiki, especially `openwiki/quickstart.md`.
- Source pages summarized in [[Knowledge Base/02 Wiki/Projects/M6/M6 OpenWiki Source Summary]].
- Raw source folder: `Knowledge Base/01 Sources/raw/M6 OpenWiki/`.

## Related

- [[Knowledge Base/02 Wiki/Projects/M6/M6 Architecture Overview]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Country and Reporting Flows]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Operations and Testing]]

