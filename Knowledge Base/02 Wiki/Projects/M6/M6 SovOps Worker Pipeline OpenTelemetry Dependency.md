---
type: note
status: active
created: 2026-08-17
updated: 2026-08-17
tags:
  - m6
  - pipeline
  - temporal
---

# M6 SovOps Worker Pipeline OpenTelemetry Dependency

Azure pipeline `sovops-m6-default` build `395660-20260817-01` failed in the shared `build image` task, not in unit tests. The pipeline source was `refs/heads/dev` at commit `715e390405acfbc6b55b0327713ec6a5cbfde8de`.

The `sovops-m6-default/pipeline.yml` pre-build step runs `npm install` and `npm run test`; that step succeeded. The later shared Docker build copies platform TypeScript files into the repo and runs `npm run build` inside `Dockerfile.ts`.

The TypeScript build failed because the injected platform code imports OpenTelemetry integration modules that are missing from the worker repo package manifest:

- `@opentelemetry/api`
- `@opentelemetry/sdk-trace-base`
- `@opentelemetry/core`
- `@opentelemetry/resources`
- `@temporalio/interceptors-opentelemetry/lib/worker`
- `@temporalio/interceptors-opentelemetry/lib/workflow`

Earlier package metadata included `@temporalio/interceptors-opentelemetry@^1.15.0`, whose lockfile pulled in the matching OpenTelemetry packages. Current `origin/dev` removed that dependency while the shared platform `main` checkout still expects it.

## Fix Direction

Restore `@temporalio/interceptors-opentelemetry` in `sovops-m6-default/package.json` dependencies and regenerate `package-lock.json`. Keep the `@temporalio/*` version aligned with the worker's existing `1.15.0` packages per [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows]] and Temporal worker rules.

After the dependency restore, validate with a Docker-context build or an equivalent compile that includes the injected `platform/**/*.ts`; plain unit tests are insufficient because they passed before the failing Docker step.

## Implemented Fix

The dependency should be pinned as exact `1.15.0`, not `^1.15.0`. In August 2026, the caret range attempts to resolve newer `@temporalio/interceptors-opentelemetry` versions with peer requirements for newer `@temporalio/common`, causing npm `ERESOLVE` against the worker's `1.15.0` Temporal stack.

Local validation after restoring the dependency:

- `npm run build` passed in `sovops-m6-default`.
- The exact imports from the Azure failure resolve from `node_modules`: `@opentelemetry/api`, `@opentelemetry/sdk-trace-base`, `@opentelemetry/core`, `@opentelemetry/resources`, `@temporalio/interceptors-opentelemetry/lib/worker`, and `@temporalio/interceptors-opentelemetry/lib/workflow`.
