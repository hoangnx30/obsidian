# M6 FA Setup Cosmos Reservation Implementation Plan

## Decision — 2026-10-29

The user selected durable Cosmos reservation covering API start, nomination and business Reset, while retaining workflowId = instanceId unique per intentional setup lifecycle. This supersedes the fixed-project-ID strategy for NEW lifecycle creation; legacy separated-ID routing must remain compatible.

Planning deliverables: /Users/hoangnguyen/work/adb/itd-sovops/m6-project/tasks/plan.md and tasks/todo.md. Previous monitoring-audit plan/checklist are preserved in tasks/archive/ticket-1535924-monitoring-audit/. This turn only wrote planning/knowledge documents, not production code, tests, deployment or duplicate cleanup.

## Contract

Proposed workflow/start-reservation container, partition key /projectId, no TTL. Slot ID includes namespace and definition; canonical project ID is resolved before reservation. Exclusive create chooses persisted unique workflowId/instanceId and canonical input/type/queue. Conditional ETag updates serialize generation transitions. API and worker have independent implementations of the same protocol using their existing Cosmos clients.

Normal start ensures/resumes the current generation, never silently rotates a closed lifecycle. Authorized business replacement requires expected previous ID. REJECT_DUPLICATE prevents same-lifecycle reuse while Temporal retains its closed history. Keep durable Cosmos generation evidence and bound recovery validity to known retention. Unresolved pending starts are reconciled before rotation; timeout/not-found does not establish start failure.

Reset persists operation ID, expected A, UUID-B, replacement input and progress before termination/deletion. Verify old execution closure, complete existing scoped cleanup, then conditionally promote B. Retry resumes even after A instance deletion and returns B after response loss. Stale reset requests conflict rather than allocate another lifecycle. Termination does not roll back in-flight activity I/O: write fencing/quiescence is an explicit implementation/test gate.

## Ordered work and verification

1. Functions exclusive reservation service + real Cosmos create/CAS tests.
2. API wait/non-wait/direct starts + timeout/response compatibility.
3. Worker reservation activity/service + cross-package protocol fixtures.
4. Nomination reserved child + API collision and legacy replay.
5. Reset conditional claim before destructive work.
6. Reset resumable cleanup/replacement + old activity fencing/quiescence.
7. Bypass inventory, migration/restart handling and exact legacy adoption.
8. Bounded pending-operation reconciler and generation-safe logging.
9. Real local Temporal/disposable Cosmos failure matrix, replay, regression, coverage/lint/build.
10. Container provisioning/cutover runbook, old-worker isolation and rollback limitations.

Checkpoints after API, nomination and Reset slices. Test simultaneous starts with delayed persistence; lost Cosmos/Temporal acknowledgements; process death; delayed starters across replacement; concurrent Reset; partial cleanup; sequential unique lifecycles; stale task isolation; Complete Setup/monitoring child; expiry and administrative Temporal Reset.

## Rollout gates and limits

Verify Cosmos authoritative write-region semantics, namespace isolation, permissions and no TTL. Pause affected starts/reset/migration/nomination spawning for cutover, drain/isolate incompatible pollers, audit accepted Temporal executions without instances and adopt one unambiguous legacy lifecycle. Multiple active legacy workflows fail closed; cleanup is a separate operation. Do not rollback to writers bypassing reservations or workers incompatible with newly recorded histories.

Source baseline read this turn: Functions fix/fa-setup-stable-workflow-id, worker dev; untracked identity/legacy worker files exist and are left untouched. Deployed DEV topology/history and actual runtime races remain unverified. No API tests were executed during planning.

## Related

- [[M6 FA Setup Cold Start Duplicate Prevention Ticket 1539362]]
- [[M6 FA Setup Stable Temporal Workflow ID]]
- [[M6 FA Setup Duplicate Instance Audit Script]]
- [[M6 Project Workflows]]

## Implementation completed locally — 2026-10-29

See [[M6 FA Setup Cosmos Reservation Implementation]] for committed source, recovered race/authorization/replay findings, 15 real local infrastructure checks and the final local GO / production NO-GO distinction. New lifecycles use equal unique IDs; no deployment or live duplicate cleanup was performed.

## Superseded delivery — user correction 2026-10-29

Current source/delivery is [[M6 FA Setup Cosmos Reservation Standalone PRs]]. The user rejected inheritance from the earlier fixed-ID/split-identity approach. New PRs 109133/109134 are independent from dev; prior delivery PRs 109129/109130 abandoned. Any older split-identity compatibility statements above are historical and do not describe the current PRs.
