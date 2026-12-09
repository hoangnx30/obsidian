# M6 FA Setup Cosmos Reservation Implementation

## Outcome — 2026-10-29

Implemented locally for ticket 1539362 using the user's selected Cosmos reservation direction. New FA setup lifecycles keep **Temporal workflowId = Cosmos instanceId**, unique per intentional lifecycle. A fixed per-project/namespace/definition slot coordinates creation, rather than a fixed Temporal execution ID. This supersedes fixed-project-ID identity separation as the direction for NEW starts; legacy split-ID routing remains supported.

Both package branches: fix/fa-setup-cosmos-reservation. Functions commits: 0a8d517a (feature), 7a835913 (recovery logs), be57c300 (alias/shared-subject guards). Worker commits: ea1848d (nomination/writer fence), ed17763 (expanded infrastructure tests/protocol constant). No push, PR publication, deployment or production cleanup.

## Protocol

Proposed Cosmos container workflow/start-reservation, partition key /projectId, TTL disabled. Slot ID includes namespace and fa-reporting-auditing-setup; core project identity is authoritative. Exclusive create selects the unique lifecycle ID and canonical input/type/queue. ETag conditional replace serializes transitions; no query/upsert lock. Canonical input is allowlisted and bounded to 64 KiB. Incompatible assignments/due-date/mode reject rather than overwrite the winner.

Normal start ensures/resumes an existing generation, including closed lifecycle, without rotating it. API wait/non-wait/direct starts and nomination child use the same persisted identity. CamelCase faReportingAuditingSetup also canonicalizes to the FA protocol; raw Temporal, monitoring helper, V1 start, generic instance creation and unsafe developer restart routes cannot bypass it when enabled. Generic workflow CRUD cannot create reservation documents.

States: starting → running → closed; resetting(A, operation, B) → starting(B). Reset persists operation ID, expected old ID, replacement UUID/input and progress before termination/deletion. Retry resumes even when old instance A was removed and returns B after response loss. Operation ID plus source generation is checked BEFORE side effects: a paused Reset(A) cannot act on a newer Reset(B).

Cosmos and Temporal do not share a transaction. Uncertain create/start acknowledgements recover the persisted same ID; timeout never frees a reservation. A bounded one-minute reconciler resumes starting/resetting records and logs project/generation/operation/workflow/run identity. Non-recoverable/ambiguous cases fail closed rather than allocate another lifecycle.

## Worker safety and replay

Nomination reserves via an activity before startChild. Its command change is gated with fa-setup-cosmos-reservation-v1. A recorded resetting result skips FA creation and leaves the durable Reset reconciler responsible; throwing plain Error there would otherwise wedge workflow-task replay.

The pending-start bound is one day in both activity/API dispatch and immediately before nomination startChild after awaited lookups. The latter uses Temporal's deterministic virtual clock, matching existing workflow timestamp use; it also validates finite createdDate. Namespace closed-history retention must cover that window with operational margin. A persisted fresh activity result alone is insufficient because the parent can pause after it.

Initialization acquires a durable writer token, including adopted attempts run on the new worker; missing/stale reservations are rejected. Reset blocks while any writer remains. Tokens never expire automatically. Process death/lost release requires operator reconciliation after proving no old writer can continue. Old unaware workers do not acquire these fences, so cutover must drain/isolate their activities.

New managed starts reconcile partially persisted initial tasks/notifications using stable identities; the actual WorkflowService failure-retry test covers both managed FA and existing UCSR. New instances carry reservationManaged=true; unique lifecycle IDs can safely follow their current Temporal run after administrative history Reset. Existing activeTemporalId split-ID records preserve legacy pinned binding.

## Verification and ship decision

Local reviewed change: GO with feature off pending coordinated enablement. Production: NO-GO pending infrastructure/cutover/security baseline gates. All three ship personas reviewed independently and re-reviewed the introduced findings; no unresolved introduced Critical/High code blocker remains.

- Full Functions and worker suites passed; exact final counts maintained in workspace tasks/ship-report.md.
- Selected new backend services/auth/reconciler: 88.69% lines, 83.98% branches in the 21-test coverage run; later alias tests ran separately.
- 15 real localhost Cosmos/Temporal checks passed: two-client reservation, API/API, API/nomination, nomination/nomination, Reset/Reset, writer quiescence, lost real create/start/cleanup acknowledgements, stale start/receipt, Complete Setup monitoring child, administrative history Reset and replay.
- Actual baseline source a9b4b95d6ef52c8e8c02b7daf43d1af70b80421b generated a genuine old nomination history WITH an actual FA child; parent and child replay on new code, as do new histories. No exported production histories used.
- External business persistence/side-effect activities in integration are fixtures; actual engine logic has separate unit regression evidence. No deployed end-to-end guarantee claimed.
- Managed Reset verifies RS256 signature, trusted Entra issuer/JWKS, tenant, audience, expiry, identity and allowed role. Local Postman real-HTTP smoke and crypto unit tests reject forged/wrong-audience/issuer/tenant/expired/no-role tokens. Unknown key IDs cannot clear the positive JWKS cache.
- Clean committed worker source passes normal build/postbuild in an isolated export. Pre-existing untracked identity/legacy experiment files in the shared checkout remain untouched and outside release source. Changed-file lint has no errors; warnings and existing skipped tests remain reported.

## Enablement gates and rollback

Provision the container/indexes and both app permissions. Confirm one authoritative Cosmos write region, namespace/queue and retention. Configure AZURE_TENANT_ID + FA_SETUP_RESET_AUDIENCE and verify upstream start API token validation/origin access. Audit deployed active/pending/duplicate legacy executions, including accepted starts with no Cosmos instance. Pause affected writers and nomination spawning, drain/isolate old pollers/activities, adopt exact legacy bindings, then enable both applications together. Run disposable deployed DEV smoke and configure pending/writer/error alerts.

Dependency baseline audit: Functions 17 advisories (11 High); worker 23 (1 Critical + 11 High). No manifest/lockfile changes. Critical handlebars is under ts-jest CLI fixed-template generation without an established untrusted runtime path; runtime High reachability remains an owner triage gate.

Containment: pause external callers/nomination and set FA_SETUP_RESERVATIONS_PAUSED=true in both apps, preserve slots/receipts/tokens/histories, retain a compatible reservation-aware build and reconcile exact affected generation after quiescence. Do NOT disable ENABLED as a post-cutover return to unreserved starts. Target containment within five minutes with operator access; recovery time depends on writer safety and is unmeasured.

## Sources and related

- Repository runbook: /Users/hoangnguyen/work/adb/itd-sovops/m6-project/m6-functions/docs/fa-setup-reservation.md
- Versioned integration: /Users/hoangnguyen/work/adb/itd-sovops/m6-project/sovops-m6-default/scripts/test-fa-reservation.local.cjs
- Workspace plan/checklist/ship report: tasks/plan.md, tasks/todo.md, tasks/ship-report.md; full specialist reports alongside them.
- [[M6 FA Setup Cosmos Reservation Implementation Plan]]
- [[M6 FA Setup Cold Start Duplicate Prevention Ticket 1539362]]
- [[M6 FA Setup Stable Temporal Workflow ID]]
- [[M6 FA Setup Duplicate Instance Audit Script]]
- [[M6 Project Workflows]]

## Final committed verification

Functions be57c300: 2,964 tests passed across 249 suites; 18 existing skipped tests (1 skipped suite). Worker ed17763: 1,021 tests passed across 111 suites; 6 existing skipped tests (2 skipped suites). Clean final committed worker export passed normal npm run build/postbuild. Strengthened real local fixture passed all 15 checks. All pre-commit hooks passed. Local code/review GO; production enablement remains NO-GO for the documented operational/configuration/advisory gates.

## PR delivery — 2026-10-29

At the user's explicit request, both feature branches were pushed and active PRs created into dev:

- [Functions PR 109129](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/109129)
- [Worker PR 109130](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/109130)

Both reference work item 1539362 and link their companion PR. Functions PR includes related earlier FA identity foundation commits from its source branch, explicitly noted in its Markdown description. No merge, autocomplete or deployment. Earlier no-push statements describe the prior implementation phase; production enablement gates remain unchanged.

## Superseded delivery — user correction 2026-10-29

Current source/delivery is [[M6 FA Setup Cosmos Reservation Standalone PRs]]. The user rejected inheritance from the earlier fixed-ID/split-identity approach. New PRs 109133/109134 are independent from dev; prior delivery PRs 109129/109130 abandoned. Any older split-identity compatibility statements above are historical and do not describe the current PRs.
