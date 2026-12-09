# M6 Audit Trail Creation Timestamps

Related: [[M6 Architecture Overview]], [[M6 Operations and Testing]].

## Contract

- New organic audit trails carry `createdAt` in Unix seconds from the existing `nowInSeconds()` helper, equivalent to the requested `timeInSecond()` behavior.
- Frontend raw-record chronology uses `createdAt ?? _ts ?? 0`; timestamps are normalized into display rows before newest-first sorting. History reconstruction runs oldest-first with the same effective timestamp.
- Dialogs, Audit Trails report and CSV export share timestamp precedence. Legacy records without createdAt still use `_ts`; no historical data backfill.
- Stable-ID worker audit rewrites preserve existing createdAt or original legacy `_ts`.

## Implementation boundaries

- Functions `src/utils/cosmos.js` stamps only new idless audit records through shared upsert helpers, preserving explicit timestamps and ID-bearing imports/updates. Business records are unchanged.
- Functions `auditTrailReport.js` reads two disjoint indexed streams: non-null createdAt and missing/null createdAt ordered by `_ts`. Each stream resumes at its own cursor offset and reads at most `pageSize + 1` records. Merge only the current chunks and advance offsets for emitted records, not lookahead. The report freezes its `from` boundary for Load More and Download All. No page-index fallback remains; frontend/Functions report contracts must ship together.
- Worker changes remain in activity/service writers; deterministic workflow code is unchanged.
- Frontend processors reuse existing `AuditTrailProcessor.resolveTimestamp`, including reconstruction of previous values. Existing global date formatting is unchanged.

## Verification

- Before/after actual-source generic processor smoke: wrong `_ts` order and previous values reproduced, then mixed createdAt/legacy order and From/To reconstruction passed.
- Actual local Cosmos smoke verified new audit timestamps, mixed createdAt/null/missing/zero pagination and date filtering. Every smoke container was newly created for this task and removed afterward.
- Actual worker task audit writer persisted createdAt to a task-owned local Cosmos container, removed afterward.
- Actual audit dialog rendered three mixed-timestamp rows in correct date order with correct From/To values and no console errors. A throwaway actual-report-class smoke passed Load More and Download All cursor traversal with a fixed date boundary.
- Final suites: frontend 3,072 passed / 17 existing skips (focused audit 47); Functions 3,576 passed / 18 existing skips; worker 1,266 passed / 12 existing skips. Angular production and worker TypeScript builds passed. Scoped lint has no errors; existing build and lint advisories remain.

## Delivery

Changes are isolated in `.worktrees/m6-audit-created-at`, `.worktrees/m6-functions-audit-created-at` and `.worktrees/worker-audit-created-at`, branch `fix/audit-created-at`, based on origin/dev.

- [Frontend PR111855](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111855), source `b3bc497746fa0b8622b3b8fd07947eba4af71436`, 35 files.
- [Functions PR111856](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111856), source `2d75fbd5ea69791e96e93d571ef7d85284f2e889`, 4 files.
- [Worker PR111852](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/111852), source `1fb11bccf063b6fbc8e745fd27f8c136d8309580`, 6 files.

Remote readback verified all three Active, non-draft, targeting `refs/heads/dev`, with expected source commits and file scopes. Normal hooks passed. Independent reviews closed the prefix-fetch performance finding after bounded-cursor cutover. Frontend and Functions must deploy together; worker metadata is additive. No autocomplete, merge, deployment, backfill or production data mutation performed. Owned smoke scripts/services/browser tabs and local Cosmos containers were removed.

User requested README-free PRs. Follow-up commits remove only the audit timestamp sections from all three README.md files; code and tests are unchanged. Remote changed-file lists confirm no README.md remains in any PR. No behavior checks were rerun for this documentation-only scope correction.

## Production promotion

Isolated production branches contain only the audit patch, not a DEV merge. All PRs are README-free:

- [Frontend PR111860 → prd](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111860), source `3ed051331342fa3860dd7486b12d0921b2cb74aa`, 35 files, based on `4e877d8`. Conflict resolution preserves both existing PRD reassessment-confirmation `+1` row offsets using `resolveTimestamp(record) + 1` and excludes a DEV-only Final APFS test.
- [Functions PR111859 → prd](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111859), source `1852b4f0923b676122593894a28529ebdec7aefc`, 4 files, based on `ade3df8`. The reviewed patch applies cleanly; production-specific idless reassessment audit writes are covered by the shared persistence seam.
- [Worker PR111858 → main](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/111858), source `92a6c49a29b5bc294678a86235244e71eba300f4`, 2 files, based on `37a319a`. MAIN is the user's previously confirmed production target. Only existing disbursement/task writers change; absent DEV-only pre-closing, final-APFS and reassessment services are not introduced.

Candidate full suites: frontend 2,229 passed / 21 existing skips, Functions 3,108 passed / 18 existing skips, worker 1,037 passed / 7 existing skips. Angular production and worker TypeScript builds passed; scoped lint has zero errors with existing advisories. Normal hooks and independent production backport reviews passed.

Production-candidate runtime evidence: actual-source frontend mixed chronology/From-To and PRD confirmation-offset smoke passed; actual Functions handler/shared persistence against local Cosmos passed new timestamps, null/missing/zero cursor progression and date filtering with bounded per-query reads; compiled MAIN task-audit writer under `APP_ENVIRONMENT=prd` persisted its creation timestamp to local Cosmos. All owned smoke containers and the throwaway script were removed. No deployed PRD UI verification claimed.

Remote readback verified all three Active/non-draft, expected production targets, exact 35/4/2-file scopes without README, source commits, linked companions and no autocomplete. Frontend/Functions must deploy together because of the clean cursor contract change. No PR merge, deployment, backfill or production data mutation performed.

## Reassessment promotion integration — 2026-11-20

Existing frontend PR111833 now merges current prd in `08314f26215fabf2de4dbec38bd52d82fe1a06c1`, resolving the FMA processor overlap with the annual reassessment changes. Keep both granular partial-confirmation replay and production `resolveTimestamp(record) + 1` row offsets; do not restore obsolete full-object handling or raw Cosmos `_ts`. A combined createdAt-versus-rewritten-_ts regression failed before resolution and passes afterward. Final integrated frontend2,790pass/21existing skips, focused10pass, build/hooks and actual-component audit replay smoke pass. No target PR merge/deployment/backfill. Details: [[M6 Reassessment Sources and Frozen Action Tables 1554921 1556152]].

## Worker main attribution check — 2026-11-26

Freshly fetched main e8e9465e1 contains the production timestamp backport92a6c49a29b5bc294678a86235244e71eba300f4. Azure PR111858 is Completed, targets main and changes only disbursement.ts and workflow-service.ts. Therefore the production worker audit-timestamp feature is already on main even though the complete DEV commit161e91a7 has no ancestor or whole-patch equivalent there.

The specific final-apfs-declaration-service.ts linked in161e91a7 belongs to [1547307 — Final APFS confirmation during review](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1547307) and [1547385 — Deletion of Future APFS Monitoring line items based on Final APFS review declaration](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1547385). FMS confirms an agency's final APFS during review; after review completion, the system discontinues future submissions by deleting later monitoring rows for that agency. Both work items are Closed, which is not proof of production promotion.

The service's introduction is1dafd94e5122f99a913c23557a4f0977b3c0726f, titled "implement #1547307 #1547385 - final apfs confirmation during review". That original implementation is neither an ancestor nor a whole-patch equivalent on fetched main; final-apfs-declaration-service.ts and apfs-pre-closing-monitoring-service.ts are absent from main's tree. Its worker implementation has not been promoted there. The161e91a7 commit stamps audit writers across several DEV features; it did not introduce the Final APFS business feature. Do not confuse missing DEV-only service changes with a missing production audit-timestamp backport. No code change/cherry-pick/deployment; frontend/API production state and live environments were not checked.

Related [[M6 APFS AEFS Audited Core Deletion Feasibility]].

