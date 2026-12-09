# M6 FA Setup Cold Start Duplicate Prevention Ticket 1539362

## Evidence and limits — 2026-10-29

Work item 1539362 describes DEV project E-056004-001: Complete Setup remains enabled and expected APFS/AEFS monitoring changes are not reflected. The user reports two concurrent FA setup workflow instances after a slow cold start. This session read the ticket and local source only; deployed DEV histories, duplicate records and runtime configuration were not inspected, and no runtime reproduction or code change was performed.

Local source has timestamp workflow IDs in the legacy API start paths and nomination child start. A retry can therefore receive a different Temporal identity. An existing Cosmos lookup cannot guarantee exclusion before the first start persists its instance. Cold start can widen this window; confirming the exact ticket trigger still requires the two execution histories and request timing.

## Recommended contract

- Enforce one active FA setup execution per project with a stable Temporal workflowId, for example E-056004-001:fa-reporting-auditing-setup, across API, nomination and other starts.
- Reject an active conflict and return a controlled already-running result, or explicitly attach the retry to the existing lifecycle. Never terminate the active workflow merely because another start arrives.
- ALLOW_DUPLICATE controls reuse after closure, not concurrent execution. A subsequent intentional setup lifecycle requires a distinct business instanceId; retry must not silently create a new lifecycle.
- Preserve activeTemporalId and execution lineage separately from the business ID. Task actions, timers, expiry and cancellation must resolve the correct lifecycle; Temporal Reset must remain usable without allowing historical tasks to affect a fresh lifecycle.
- Separate accepted start from waiting for instance creation: timeout does not prove Temporal start failed. Return/preserve execution identifiers and let the caller poll or resume. Disable repeated submission as a UX improvement, not the concurrency guarantee.
- Audit existing duplicates and their tasks/monitoring effects before cleanup. Stable IDs do not rename or eliminate legacy timestamp executions.

## Current local work

The working trees already contain uncommitted changes to FA identity handling. prepareFaStart/getFaWorkflowRoute currently gate the new stable-ID path with FA_IDENTITY_V2_ENABLED=true and route to a dedicated fa-identity-v2 queue. Legacy exports are separated locally. These are observed source changes, not verified deployed behavior or a completed fix. Existing PR/wiki history must not be treated as proof of deployment.

## Validation needed

Simultaneous starts while initial persistence is delayed; retry after accepted-start timeout; sequential legitimate lifecycles preserving history; old task isolation; Temporal Reset; nomination/API collision; legacy active-instance coexistence and safe worker rollout.

## Sources and related pages

- [Work item 1539362](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1539362/)
- [Temporal start policies](https://typescript.temporal.io/api/namespaces/common/interfaces/BaseWorkflowOptions)
- [[M6 FA Setup Stable Temporal Workflow ID]]
- [[M6 FA Setup Duplicate Instance Audit Script]]
- [[M6 Project Workflows]]

## Alternative requested: durable start reservation, unique lifecycle IDs

The user asks for an alternative because fixed Temporal IDs collide with the current business instance identity. Recommended alternative proposal: keep Temporal workflowId equal to business instanceId and make that ID unique per intentional lifecycle, while introducing a separate durable per-project+definition reservation before any Temporal start.

A reservation has a fixed key (same item ID and partition key for contenders), a lifecycle UUID, selected workflowId and state. Create it exclusively rather than upserting. All concurrent/retried callers resolve the persisted winner and start/observe the same workflow ID; losing candidates are discarded. Future intentional Reset/setup rotates the lifecycle only through a conditional ETag update after verifying the prior execution is closed. Within each lifecycle reject closed-ID reuse so a late retry cannot reopen that lifecycle. An old retry must carry its prior lifecycle/request identity and must not rotate the slot.

Cosmos creation or ETag compare-and-swap supplies mutual exclusion at the reservation, not a query followed by insert. Validate deployment write-region semantics before claiming a global guarantee. Cosmos and Temporal do not share a transaction: if start succeeds but its acknowledgement is lost, recovery retries the already persisted workflow ID; timeout, crash or lease expiration must not allocate a new UUID. A reconciler or next caller can finish a pending start. Do not release on HTTP timeout or a short Redis TTL. Existing legacy active instances must be reconciled before creating new reservations, and nomination/API/migration paths must all honor the same reservation protocol. Reserving only in a worker activity prevents duplicate business initialization but cannot prevent two Temporal executions from being started.

This preserves existing task routes based on instanceId == workflowId but adds a durable state/recovery mechanism and requires centralizing all starts. It is a design alternative, not an implementation or runtime-verified fix.

References: [Cosmos concurrency](https://learn.microsoft.com/azure/cosmos-db/nosql/database-transactions-optimistic-concurrency), [Cosmos item creation](https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-dotnet-create-item).

## Chosen implementation direction — 2026-10-29

The user requested a concrete plan for the Cosmos reservation alternative, covering API, nomination and Reset with workflowId = instanceId unique per lifecycle. See [[M6 FA Setup Cosmos Reservation Implementation Plan]]. Planning documents saved in repository tasks/plan.md and tasks/todo.md; implementation has not started. Earlier fixed-ID guidance is historical context, not the selected new-lifecycle contract.

## Implementation completed locally — 2026-10-29

See [[M6 FA Setup Cosmos Reservation Implementation]] for committed source, recovered race/authorization/replay findings, 15 real local infrastructure checks and the final local GO / production NO-GO distinction. New lifecycles use equal unique IDs; no deployment or live duplicate cleanup was performed.

## Superseded delivery — user correction 2026-10-29

Current source/delivery is [[M6 FA Setup Cosmos Reservation Standalone PRs]]. The user rejected inheritance from the earlier fixed-ID/split-identity approach. New PRs 109133/109134 are independent from dev; prior delivery PRs 109129/109130 abandoned. Any older split-identity compatibility statements above are historical and do not describe the current PRs.
