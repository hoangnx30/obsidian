---
type: architecture
status: implemented-local-release-gated
created: 2026-11-25
updated: 2026-11-25
tags:
  - knowledge-base/project
  - m6/architecture
  - m6-container-app
  - migration
---

# M6 Container Apps Jobs and Internal Tools Migration Plan

## Goal and status

The user created `m6-container-app` as the NestJS replacement for `m6-functions`, confirmed separate Azure Container Apps Jobs and HTTP Container App resources, and requested every scheduled job/internal-dev capability before remaining APIs. Full implementation coverage now reconciles 32 commands and 160 business routes against pinned source, with native Nest config/logger/exceptions, complete local suites, selected SDK proofs and approved independent correction reviews. Release and every-operation external-parity gates remain open. No commit, PR, deployment, source trigger retirement or schedule activation has occurred.

The primary planning document is `m6-container-app/docs/migration/scheduled-jobs-and-internal-tools-plan.md` in the M6 workspace. It contains the complete source inventory, target folder structure, proposed PR dependencies, acceptance gates, and cutover/rollback procedure.

Related pages include [[M6 Functions NestJS Migration Architecture]], [[M6 Architecture Overview]], [[M6 APFS AEFS Scheduled Jobs]], [[M6 Operations and Testing]], and [[M6 Internal Dev Caller Authorization Helpers]].

## Source-backed scope

A read-only TypeScript AST parse of 102 Functions source files, including the verified `functionApp = app` registration alias for UCSR testing, reconciled the following against the saved plan:

| Item | Source inventory |
| --- | --- |
| Timer registrations | 32 in 22 files |
| Internal-dev JavaScript files | 19 |
| Internal-dev HTTP registrations | 25 in 18 files |
| Distinct Utils selector strings | 72, including one typo alias |
| Migration dispatcher operation keys | 25 |

These are source declarations, not proof of deployed or enabled resources. Nine M3 timers register only when `LOCAL` is false. Three daily reminder jobs have an additional feature gate enabled only for DEV and REG, not TST, FIX, or PRD. Two timer candidates remain commented out and must not be enabled by migration.

The planning baseline was an ESM Nest scaffold with Vitest and strict NodeNext TypeScript. Installed Nest packages were observed at `12.6.0`. The first implementation retains that project and uses Node 24 with an ES2024 compiler target.

## Implementation architecture

Keep one Nest project and one image with two execution roles:

- HTTP Container App for existing tool callers and later API migration.
- Finite Nest application-context entrypoint for Schedule and Manual Container Apps Jobs.

The resource split is user-confirmed. One project and one image are the implemented P01 choice, not a claim of platform-owner deployment approval. HTTP and jobs retain separate targets, configuration, identity/secrets, and rollout/rollback. HTTP deployment cannot update or execute the job. Each resource independently pins an image digest.

Use domain-oriented modules under `src/modules`, technical clients under `src/platform`, external adapters under `src/integrations`, and an explicit command allowlist. Keep controllers and command entrypoints thin. Do not create an `apps/libs` workspace, a generic job framework, or empty capability layers for this first scope.

Implemented `src/shared/constants`, `src/shared/utils`, and `src/shared/types` contain cross-module, framework-independent code. Choose `utils` rather than parallel `helpers` folders. Feature-only code and business services stay with their owner. Typed configuration lives in `platform/config`, correlation/logging in `platform/logging`, and HTTP/auth adapters in their platform homes. Shared has no reverse imports into runtime/domain modules. No generic SharedModule or empty scaffold is required.

The user rejected literal Function context migration and requested native injected logging/configuration plus app-wide exceptions. [[M6 Container App Native Runtime and Exceptions]] records the typed ConfigService boundary, structured AppLogger/AsyncLocalStorage, Redis/M3 API cleanup, RFC9457 error contract, provider-outage classification, retained-batch failures and the Nest shutdown-hook trap. These decisions supersede source-compatible logger/context facades.

No Service Bus consumer is needed merely to migrate `internal-dev/sync-pipeline.js`. Source proves it is an HTTP snapshot reconciliation endpoint, not a queue consumer. Jobs' existing outbound event publishing uses APIM through `eventService.js`. Preserve that contract without moving unrelated pubsub consumers. Temporal orchestration remains in `sovops-m6-default`; Nest remains a client.

This scoped implementation supersedes the earlier multi-application proposal for the current jobs/tools scope. It has been exercised locally, not deployed.

## Important constraints

- Do not run cron in every HTTP replica. Container Jobs use UTC five-field cron, unlike Functions' six-field source expressions. Verify deployed timezone and enable state before converting.
- `parallelism: 1` limits replicas within one execution. It does not guarantee non-overlap between executions or exactly-once side effects.
- Preserve IDs, partition keys, Redis keys, Temporal contracts, notification dedupe, `core:job` logs, multipart/gzip/download contracts, and per-environment restrictions.
- `internal-dev/keys.js` is a production frontend dependency. Angular `ApiKeyService` loads `/api/keys`, and API services wait for key discovery before calling remaining Functions. A controlled legacy key-discovery integration or coordinated auth cutover is required. Blanket ops-only authorization would break legitimate frontend callers.
- Anonymous source registrations and `jwt.decode` do not prove public production exposure. Verify APIM, ingress, and token-validation boundaries. Do not copy unverified-token trust or local bypasses into the new runtime.
- Migration filesystem outputs must become retrievable durable artifacts. Container-local paths alone are insufficient.
- Raw token helpers, full-snapshot sync apply, imports with reset, deletes, and workflow reset/cancellation need explicit authorization and reviewed scope.
- ARM job-start permission permits execution-template overrides and use of job secrets/identity. Do not grant it directly to browser users.
- A successful Temporal start is not proof that downstream Cosmos initialization or notifications completed.

## Delivery proposal

P01 establishes minimal runtime/deployment baseline. P02 migrates reference sync and a scoped cache pilot. P03 migrates M3 jobs. P04a through P04c migrate data tools, workflow operations, and migration/backfill tools. P05 handles deadlines/team/PAP. P06 handles PPR. P07 handles reminders and pre-closing. P08 handles annual jobs. P09 reconciles coverage and removes obsolete adapters only after all callers move.

Each slice requires logic/contract checks, actual compiled-container behavior on isolated data, failure/retry proof, and a comparable runtime/resource baseline. Interaction and authorization changes require operator review. Disable and drain the old trigger before enabling the new trigger. Never dual-execute state-changing jobs on production data. Rollback must reconcile side effects before re-enabling the old owner.

No PR IDs exist yet. Add actual PR links here and in the main plan when implementation creates them.

## Unverified prerequisites

Read-only Azure inspection discovered nonproduction Container Apps environments and DEV/REG/TST/FIX Function Apps. The inspected DEV M6 Container App is the existing Temporal worker, not an approved replacement HTTP/job target. A filtered read for timezone/regions-disable overrides returned no entries and does not certify effective scheduling. Approved targets, resource budgets, registry/service connections, APIM policy, identities/RBAC, network access, startup/peak memory, and production runtime parity remain unverified release gates.

## Historical P01 regions checkpoint

At the pilot checkpoint, `main.ts` served HTTP and `main.job.ts` allowed only `reference-sync:regions`. The current generated catalog contains the full scope instead. Both roles retain independent bootstraps and reuse feature-owned services. HTTP verifies Entra signatures and authorization; jobs do not require unrelated HTTP identity configuration.

Actual `linux/amd64` image execution against a fresh, isolated Cosmos vNext emulator and local MDM server passed eleven assertions. These cover non-root execution, expected documents/patches, manual-field preservation, repeat convergence, invalid-input-before-writes, upstream failure, missing REG failure/recovery, missing config, HTTP rejection, readiness outage, and HTTP SIGTERM. The final image ID is `sha256:cadc40f16d1c5e849f7d08c4e53fe309fc1580b300c0f2628445526f9d6ff311`.

Build, 81 unit tests, 20 HTTP e2e tests, six deployment-input tests, type-aware lint, and offline compilation of both Bicep targets passed. Independent correctness/security review passed. Three redundant comments were removed; no suppressions or unresolved comment constraints remain. The obsolete Mau deployer and its unused command were removed, eliminating the observed scaffold-only advisories. The subsequent full npm audit reported no known advisories at that point in time.

At that historical checkpoint, source Functions and callers were unchanged. Current internal E2E callers have operations-only opt-in targeting and authenticated artifact downloads, with default legacy behavior preserved. No source business trigger was retired. Generic `job.bicep` accepts the validated command allowlist, requires explicit budgets/settings and stays Manual with retry zero. Current verification, image, errors and remaining limits are in [[M6 Container App Native Runtime and Exceptions]] and the target runbook.

## Inherited retry defect

[Task 1562543](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1562543) tracks the inherited missing-region recovery defect. If region deactivation succeeds and its country patch fails, retry excludes that now-inactive region and may return zero while country data remains stale. A deterministic fault harness reproduced this in original Functions source and compiled Nest code. Evidence is in `output/m6-region-partial-retry-evidence.json`. No production occurrence is asserted.

Do not infer general retry safety from the successful missing-REG recovery case. Keep automatic retries/schedules disabled and approve a reconciliation policy before cutover. The migration deliberately does not rewrite the legacy business rule. Cosmos vNext does not enforce authentication or provide representative RU costs, so local execution cannot prove managed identity/RBAC or performance parity. See [[M6 Operations and Testing]] for broader verification boundaries.

## References

- `m6-functions/src/config/notifications.js`
- `m6-functions/src/functions/internal-dev/sync-pipeline.js:209-214`
- `m6-functions/src/functions/internal-dev/keys.js`
- `m6-functions/src/functions/internal-dev/utils.js`
- `m6-functions/src/functions/internal-dev/migration/migration.js:74-100`
- `m6-functions/src/services/eventService.js:187-210`
- [Azure Container Apps Jobs](https://learn.microsoft.com/en-us/azure/container-apps/jobs)
- [Nest standalone applications](https://docs.nestjs.com/standalone-applications.md)
