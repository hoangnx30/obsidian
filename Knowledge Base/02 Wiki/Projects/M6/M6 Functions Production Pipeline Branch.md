---
type: note
status: active
created: 2026-08-15
updated: 2026-08-15
tags:
  - knowledge-base/projects
  - m6
  - cicd
---

# M6 Functions Production Pipeline Branch

[[Knowledge Base/02 Wiki/Projects/M6/M6 Operations and Testing]] tracks the local validation side of `m6-functions`; this note records the production deployment branch gate.

## Decision

`m6-functions/pipelines.yml` should match `m6/pipeline.yml` for production deployment gating:

- The `prd` stage is only generated when `Build.SourceBranch` is `refs/heads/prd`.
- The `prd` stage depends on `reg`, matching the frontend pipeline structure.
- The `prd` condition uses `not(failed())` plus the existing manual `deploy_to_prd` parameter gate, so manual PRD deploys from the `prd` branch are allowed without targeting `main`.

## Context

Before the update, `m6-functions` generated its production stage from `refs/heads/main`, while the Angular `m6` pipeline used `refs/heads/prd`. The backend Functions production deployment should follow the same `prd` branch release convention as the frontend.
