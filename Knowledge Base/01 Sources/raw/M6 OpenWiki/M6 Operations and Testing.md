---
type: synthesis
status: active
created: 2026-08-13
updated: 2026-08-13
tags:
  - knowledge-base/project
  - m6/testing
---

# M6 Operations and Testing

M6 uses separate package-level commands for frontend, backend functions, Temporal worker, and document-generation service validation. Run commands from the relevant package directory.

## Package Commands

| Package | Common Commands |
|---|---|
| `m6/` | `npm start`, `npm run build`, `npm test`, `npm run test:headless`, `npm run test:ci`, `npm run lint` |
| `m6-functions/` | `npm start`, `npm test`, `npm run test:ci`, `npm run lint`, `npm run lint:fix` |
| `sovops-m6-default/` | `npm run dev`, `npm run dev:watch`, `npm run build`, `npm test`, `npm run test:ci`, `npm run test:coverage:temporal` |
| `ops-fm-doc/` | `npm run start:dev`, `npm run build`, `npm run test`, `npm run test:e2e`, `npm run test:cov` |

## Validation Strategy

1. Run targeted unit tests for the changed area.
2. Run the relevant package build or lint check.
3. Add workflow-specific coverage or integration tests when the change touches shared workflow, validation, orchestration, or service behavior.

## Operational Cautions

- Do not document or commit live secret values.
- `local.settings.json` is local-only for Azure Functions.
- Temporal workflow code must remain deterministic.
- Workflow behavior can depend on service ordering and message timing; tests should reflect actual runtime paths.
- Prefer package scripts and source evidence when README commands are outdated or generic.

## Evidence

- `openwiki/operations/testing.md`
- Repository `AGENTS.md`

## Related

- [[M6 Sovereign Operations Management]]
- [[M6 Architecture Overview]]
- [[M6 Project Workflows]]
