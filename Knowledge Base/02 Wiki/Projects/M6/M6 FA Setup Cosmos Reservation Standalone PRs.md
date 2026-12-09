# M6 FA Setup Cosmos Reservation Standalone PRs

## User decision — 2026-10-29

The user rejected any dependency on the earlier fixed-project Temporal ID / split business-instance identity approach and requested independent PRs. The earlier inherited-branch delivery is superseded.

Current active PRs into dev:

- [Functions PR 109133](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/109133), feature commit 09ea60ee directly on origin/dev 9cf3b8b6.
- [Worker PR 109134](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/109134), standalone dev-based commits f054e99, cf4fb5e, 1f079ea.

Branch in both repositories: fix/fa-setup-cosmos-reservation-only. PRs 109129/109130 were abandoned with replacement links to prevent merging the rejected inherited branch. Other older PRs were not modified. No merge, autocomplete or deployment.

## Independence and contract

Git ancestry verified that Functions does not contain old foundation commits f7861bed/a10776fa/c90862b9/249cc8dc. prepareFaStart/faWorkflowIdentity are absent. Task-response, expiry, overdue-spawn and replay routing files match origin/dev byte-for-byte; generic Temporal signal/update/cancel signatures remain dev's versions.

With reservation disabled, API/direct FA starts retain dev timestamp IDs; no fixed project execution ID and no separate business ID is prepared. With reservation enabled, the Cosmos slot chooses a unique lifecycle ID before any start, and workflowId = instanceId. Both protocol implementations reject a slot whose IDs differ. Existing dev timestamp lifecycles adopt the same ID for both identities; no split-ID adoption support is carried forward.

The selected new design retains exclusive Cosmos creation/ETag transitions, API/nomination coordination, durable Reset intent and replacement recovery, writer fencing, expiry/replay guards, authentication and bypass protections. The slot key is fixed for coordination; the Temporal/business ID is unique for each intentional lifecycle.

## Verification and limits

- Functions final full suite: 2,946 passed; 18 existing skipped; 248 passing suites.
- Worker final full suite: 1,022 passed; 6 existing skipped; 111 passing suites.
- 15 real localhost Cosmos/Temporal checks passed on standalone source without the removed identity helper. Side-effect/business-persistence activities are fixtures; old/new histories generated locally, no production history exported.
- Clean committed worker normal build/postbuild and commit hooks pass. Pre-existing untracked identity experiment files are not release source.
- Flag-off timestamp compatibility and invalid unequal-ID reservation rejection have dedicated tests.
- Test-only correction: an existing reset-helper fake-timer test awaited rejection before advancing timers. The assertion now captures the failure, advances timers, then checks it; no production reset behavior change.
- Standalone specialist source reviews found no new production-code blocker. Review-time missing test import was corrected before final tests. The local dev ref was stale; origin/dev 9cf3b8b6 already included the FMA AI commits, so those are not unrelated PR changes.

Local review GO; production enablement remains NO-GO pending container/permissions/index/TTL, authoritative write topology, auth/namespace/queue/retention, deployed legacy audit, old-worker drain/coordinated flags, dependency baseline triage and deployed DEV smoke. Rollback/containment remains pause both writers, preserve slots/receipts/histories and reconcile only after quiescence; never fall back to unreserved starts after cutover.

## Sources and related

- Runbook: m6-functions/docs/fa-setup-reservation.md
- Workspace tasks/ship-report.md, tasks/todo.md; standalone specialist reports alongside them.
- [[M6 FA Setup Cosmos Reservation Implementation]] (previous delivery/history, superseded)
- [[M6 FA Setup Cosmos Reservation Implementation Plan]]
- [[M6 FA Setup Cold Start Duplicate Prevention Ticket 1539362]]
- [[M6 FA Setup Stable Temporal Workflow ID]] (rejected alternative, not a dependency)
