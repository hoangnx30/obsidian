# M6 E-056223-001 Reassessment Confirm Race

## Incident and scope

- [Incident 1544580 / ITN1005861](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1544580/): Moderate selected but Overall Project FM Risk Rating not captured.
- [Production FM Reassessment](https://fm.sovops.adb.org/projects/E-056223-001/fm-reassessment), reporting year 2026, inspected read-only on 2026-11-05 after user login.
- Related: [[M6 FM Reassessment Confirm Button State]], [[M6 FM Reassessment Revamp Ticket 1535931]], [[M6 Project Workflows]]. This is the legacy production route, not the pending UI revamp.
- Initial diagnosis was read-only. The subsequent user request authorizes a code fix only; the user will repair existing data separately. See implementation below.

## Confirmed production state

The live accordion heading is **Project FM Risk Rating — No Data**, while its expanded dropdown displays **Moderate**. Confirm is disabled in this signed-in session.

Successful `GET /api/core/fma` for the project and `createdFrom=fm-reassessment` returns one record, ID `d7e39320-5ff7-4c02-92ee-e426e1fc68a6`, year 2026:

```json
{
  "overallControlRiskRating": "risk-rating:moderate",
  "preMitigationRiskRating": "risk-rating:moderate",
  "publish": {
    "overallControlRiskRating": "risk-rating:moderate"
  },
  "confirmedReassessment": {
    "overallControlRiskRating": true,
    "preMitigationRiskRating": true
  }
}
```

`publish.preMitigationRiskRating` is missing despite the true confirmation flag. This is persisted inconsistent state, not merely an unrefreshed browser. The agency's separately published control risk is Moderate. The captured reassessment workflow query returns `[]`; no Temporal failure is established.

## Exact audit evidence

Opening the existing Audit Trail dialog triggered a successful read of `audit/core-fma` for the exact record. Four audit records all name Katrina M. Fano's identity. Raw `_ts` chronology is UTC; the browser displays UTC+7 and may expand one operation into multiple rows.

| UTC, 2026-11-05 | Audit operation |
| --- | --- |
| 01:11:45 | Create reassessment FMA with Overall Entity Moderate, empty publish, and only overallControlRiskRating=false. Project rating absent. |
| 01:11:50 | Confirm Overall Entity: publish.overallControlRiskRating=Moderate, corresponding flag=true. |
| 01:12:16 | Set root preMitigationRiskRating=Moderate and preMitigationRiskRating confirmation=false. |
| 01:12:17 | Confirm Project: set confirmation=true, but replace publish with only overallControlRiskRating=Moderate; no project rating in the publication payload. |

Last confirmation audit ID: `38718bd0-e1f6-434e-88c2-4d8147985adb`. Edit audit ID: `5ce70d4d-6a1a-4705-8cad-5da1f187690b`.

This rules out a forgotten Confirm and a later recorded overwrite: the final confirmation itself persisted an incomplete publication object. The record carries copied migration properties, but was created by this user's current reassessment edit; do not attribute the missing project snapshot solely to migration.

## Deployed-code mechanism

Public production bundle `https://fm.sovops.adb.org/chunk-FVLEJGRR.js` contains the actual service implementation. Its relevant methods match the inspected local legacy service:

- `updateFMAReassessment` immediately changes `pageDataSignal` and marks the edited rating unconfirmed, enabling Confirm for an otherwise authorized current-year editor.
- It PATCHes root fields, then calls `loadPageData`; it does not synchronize `fmaSignal` before that reload.
- `loadPageDataWhenReady` updates `fmaSignal` only when its `forkJoin` of four Core reads completes.
- `confirmFMAReassessment` reads `fmaSignal()[0]`, not the optimistically edited page state, and generates `/publish = {...record.publish, [field]: record[field]}` plus confirmation=true.
- If Confirm occurs before reload completes, the raw snapshot can still lack the new project field. The computed publish key is undefined and disappears during JSON serialization. The confirmation flag nevertheless persists as true.
- Display uses only `publish.preMitigationRiskRating`; the dropdown uses root preMitigationRiskRating. Missing publish resolves to null/No Data. A true confirmation flag disables further Confirm even for an otherwise authorized editor.

Local source anchors:

- `m6/src/app/features/project/project-detail/fm-reassessment/fm-reassessment.service.ts`: root snapshot refresh 370–407, display projection 563–577, optimistic edit 979–1016, confirmation 1077–1100.
- `m6/src/app/features/project/project-detail/fm-reassessment/fm-reassessment.component.html`: header uses published page rating; dropdown uses rawRiskRating, lines 197–228.
- `m6/src/app/features/project/project-detail/fm-reassessment/components/expansion-item/expansion-item.component.ts`: confirmation gate 143–159.
- `m6/src/app/shared/utils/reassessment-publish.ts`: no default draft fallback, lines 1–10.

## Exercised verification

1. Live accessibility snapshot and screenshots show No Data versus Moderate; captured Core response proves missing published field with confirmation=true.
2. Actual local published-value helper, invoked with the captured production record, returns null while draft helper returns Moderate: exact symptom reproduced.
3. Extracted and executed five exact service methods from the downloaded production JavaScript in an isolated in-memory harness, with actual Operation model and deterministic persistence/reload boundaries. Initial record comes from the captured Create + Overall Entity confirmation audit.
4. Edit Moderate, complete its persistence, hold the subsequent reload, then Confirm: emitted confirmation operations are byte-for-byte JSON-equal to the final production audit; published Project rating remains null and confirmation=true.
5. Change only reload ordering, allowing the raw snapshot to refresh before Confirm: published Project rating becomes Moderate.
6. In-memory projection of a scoped publish repair also returns Moderate. No API writes were made.

The framework package dependencies were absent from the main checkout, so no Angular test/build was run. The isolated harness executes production JavaScript directly without Angular. Original user-session HAR/HTTP requests and per-read timings were not captured: historical race attribution is inferred from the exact audit match and demonstrated deployed-code interleaving, not a claim of directly observing that historical click/reload timing.

## Safe remediation direction

Permanent fix: serialize rating persistence and confirmation; keep Confirm disabled until the save succeeds and the corresponding raw snapshot is synchronized. Do not depend on a later multi-query reload to make Confirm safe. Apply equivalent protection to both FMA-level ratings sharing this record and preserve existing workflow completion only after successful confirmation. A pending/failed save must not become publishable.

Existing-data repair, separately authorized: reread the exact record, verify project/year/root Moderate/confirmation=true and expected concurrency state, merge preMitigationRiskRating=Moderate into its current publish object while preserving Overall Entity and all other keys, and use the audited update path. Re-read and verify both heading and snapshot. This is a proposed repair, not an executed one; avoid an unnecessary workflow completion call.

Do not replace published-value reads with an unconditional root fallback: that would expose unconfirmed drafts system-wide. Do not ask the user to keep clicking Confirm without fixing the race or reconciling the already-confirmed incomplete snapshot.

## Code-only fix — 2026-11-05

Implemented locally on `fix/1544580-reassessment-confirm-race`, isolated worktree `/tmp/m6-1544580-confirm-race`, based on freshly fetched `origin/dev` `205cb4e63`. Original APFS/AEFS working branch remains untouched. Six frontend implementation/test files changed; no commit, push or deployment.

- Shared FMA mutation-pending state disables both FMA-level selectors and Confirm buttons while either save/publication is pending. Service guards also reject overlapping mutations, including direct early Confirm.
- An acknowledged edit synchronizes the raw FMA snapshot immediately, before releasing the lock; publication no longer depends on completion of the four-query page reload. First-edit creation carries the actual returned record ID into that snapshot.
- In-flight reads are cancelled at mutation start; loader preparation does not start a replacement read while a mutation is pending.
- Confirm refuses an absent persisted rating, merges requested fields into one publication/confirmation pair, and synchronizes successful publication locally while preserving sibling published values.
- Failed edits retain rollback/error behavior; failed confirmation leaves published state unchanged, reports the error and releases the lock for retry. Old project/year callbacks cannot inject saved state or complete the new context's workflow.
- Published-only display and workflow completion only after successful explicit confirmation remain unchanged. No backfill, migration, fallback to unconfirmed root values or production record repair.

Verification:

- Before fix: focused suite21 cases,9 failing, including both missing-field publication races, early Confirm, first-created record, duplicate mutations and rejected publication.
- After fix: focused21/21 pass. Full frontend suite2,301 pass,17 existing skips. Changed-file ESLint passes.
- Production Angular build passes with initial/style budget and Moment/CommonJS warnings; no build configuration or dependency changes.
- Real Chromium localhost smoke bootstrapped the actual service and ExpansionItem controls, with only persistence/lifecycle boundaries held in memory. Both selectors/buttons lock during saves. Saving alone does not publish. Confirm publishes Moderate with reload deliberately held; Overall Entity confirmation preserves an unconfirmed sibling snapshot. Rejected edit rolls back; rejected Confirm preserves publication, remains retryable and succeeds on retry. No browser errors/warnings observed beyond Vite/debug and Angular development logs.
- In-memory mutation experiment removes only the final source's pending-Confirm guard: a second stale publication request appears and the probe detects it. Unmodified final methods reject that request.
- Temporary smoke entrypoint, TypeScript config, mutation script, static build and server were removed/stopped; isolated browser closed. Shared-environment/backend integration and deployment were not attempted.

Existing production data remains intentionally unchanged per the user's instruction.

## Development PR — 2026-11-05

- [PR110024](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/110024), active/non-draft, targets `dev` from `fix/1544580-reassessment-confirm-race`, linked to incident1544580. Auto-complete was not enabled.
- Commit `b7bc491a7e1f225fee95a14d253d121db14ebc0c`, based on dev `205cb4e63a7a12a8aa62d569ae6d7efa5cec400c`. Commit ESLint/Prettier hooks passed; branch pushed successfully.
- Azure DevOps readback confirms exactly the six reviewed implementation/test files, source/target commit identities, linked incident and successful mergeability status. PR description is Markdown and includes scope, root cause, exercised verification, warnings and shared-backend integration limit.
- No merge, deployment, production data repair or auto-complete operation. User retains responsibility for existing-data repair.

## Production-targeted PR — 2026-11-05

- [PR110025](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/110025), active/non-draft, targets `prd`, linked to incident1544580. Auto-complete not enabled.
- Isolated branch `fix/1544580-reassessment-confirm-race-prd` at `/tmp/m6-1544580-confirm-race-prd`, from freshly fetched prd `2148de897db1b8280c68ed2fde36bc01452f4a34`. Cherry-picked only DEV fix `b7bc491a7` as `a95941e0cbf4b0d639568a19322c2abf3e656c8c`; no conflicts or unrelated DEV merge.
- Azure DevOps readback confirms six implementation/test files, correct source/target identities, linked incident and successful mergeability.
- Fresh PRD-based verification: focused21/21; full2,148 pass with21 existing skips; production build and changed-file ESLint pass. Build reports initial/style budget and Moment/CommonJS warnings.
- Runtime smoke executes the actual PRD service methods with real Angular signals/RxJS and in-memory persistence. Pending Confirm is blocked; acknowledged Moderate publishes with reload held; sibling stays intact; rejected save rolls back; rejected Confirm preserves publication and succeeds on retry. No external writes. The throwaway probe was removed.
- This PRD verification did not repeat full-route browser/shared-backend integration; actual-control Chromium smoke is the earlier DEV verification described above.
- No merge, deployment, auto-complete, production data repair or backfill. Existing-data repair remains the user's responsibility.
