# M6 E-057175-001 FM Header Published Snapshot Mismatch

## Incident and scope

- [Incident 1542260](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1542260): ITN1004821, request to change FMS from Mikael to Ezzat.
- [Production nomination page](https://fm.sovops.adb.org/projects/E-057175-001/fm-team-member-nomination), inspected read-only on 2026-11-03.
- Project: Verification of Claims and Expenditures Project; M3 project ID `1982788`.
- No application source, production records, task responses or assignments were changed.

## Confirmed runtime findings

The production header displays **Mikael R. Andersson**, while the nomination table shows **Ezzat U. Oriakhail** as active Primary from 2026-10-30 and Mikael as active Alternate from that date.

Both header and table load the same successful `GET /api/core/fm-team?$filter=projectNumber eq E-057175-001 AND deleted ne true` response. Their two captured responses were identical. The discrepancy is persisted current-versus-published data, not merely an outdated DOM.

| Record | Current fields | Published snapshot |
| --- | --- | --- |
| Ezzat new Primary `d3f026ba-fc23-478d-81f4-a099ffd043f7` | active, alternate=false, start=2026-10-30, nominated=true | missing |
| Mikael new Alternate `a0255a5c-a6f9-43fa-a21b-85b631f8f8e8` | active, alternate=true, start=2026-10-30, nominated=true | missing |
| Mikael old Primary `cee4e7c9caf2bfb6fdc0f24584b40843` | inactive, alternate=false, end=2026-10-30 | active, alternate=false, no end date |
| Ezzat old Alternate `eb3754b6f3a27c951a16a187b3cadf7f` | inactive, alternate=true, end=2026-10-30 | active, alternate=true, no end date |

Ezzat reference user: `e0eae12d-d9cf-497e-8db2-9ab0daf29359`. Mikael reference user: `537f4e20-5975-4722-a0b0-f248c3ead9b8`.

The captured FM-team-nomination instance query for this project returned `[]`. Follow-up audit and Application Insights inspection confirms that the user submitted three times; publication PATCH requests failed with HTTP 400. The earlier uncertainty about whether submission was attempted is resolved by the evidence below.

## Header selection contract

`m6/src/app/core/services/project-api.service.ts`:

1. `getProjectDetail` loads project/reference data and local `core/fm-team` rows.
2. `pickFmStaffs` filters only `publish.status === 'status:active'`.
3. User lookup is based on `publish.user`.
4. The first row with falsy `publish.alternate` is selected as Primary. There is no latest-date sort or current-field/date check in this selection.
5. Its user supplies `projectFMStaffName` and `projectFMStaffEmail`.

`project-detail.component.ts` getter `projectFMStaff` renders those fields through `shared-user`. The nomination table instead maps current top-level fields via `FmTeamNominationMemberDisplayed.fromRaw`.

The comment in `pickFmStaffs` mentions a pre-applied `publish.nominated` filter, but the project-detail request only filters project number and deleted state. Describe the executable conditions, not that comment.

## Verification

- Opened the actual production page in an already authenticated browser session and captured a screenshot.
- Inspected captured HTTP responses without copying authentication material.
- Verified production `pickFmStaffs` in public `chunk-LUAIQCFI.js` matches the inspected local selection logic.
- Replayed actual production rows through the actual local TypeScript method using an isolated in-memory transpilation. Result: expected current Primary Ezzat; selected published Primary Mikael, record `cee4e7c9caf2bfb6fdc0f24584b40843`.
- Production `chunk-JN4YSSFG.js` contains both `publish-only` handling and the no-task `publish-fm-team-nomination-update` path. Their presence now is not proof that historical records have been reconciled.

## Submit Updates audit and HTTP failure

User clarification: Submit Updates was clicked and an audit trail exists. Direct production audit inspection confirms Akmal Nartayev (`f7ccf197-695b-4daa-a920-ee118b25be07`) set `/nominated=true` on both new records in three groups on 2026-10-30:

| Attempt | Nominated PATCH / audit time, UTC | Four follow-on publication PATCH requests, UTC |
| --- | --- | --- |
| 1 | 10:39:36 | 10:39:42 — all HTTP 400 |
| 2 | 10:39:50–51 | 10:39:57 — all HTTP 400 |
| 3 | 10:41:44 | 10:41:48 — all HTTP 400 |

The audit UI shows UTC+7 for this browser. Raw audit contains 12 records total; six are the repeated nominated operations. No `/publish` audit operations were present.

Application Insights `ain-sovops-m6-prd-sea`, app ID `77494a31-c672-493b-a005-bd1edaac63cb`, independently shows **six HTTP 200** record updates for the nominated step and **twelve HTTP 400** follow-on PATCH requests for the exact four assignment IDs. `success=True` in host telemetry means the Function invocation returned normally, not that the HTTP request succeeded; use `resultCode`.

First failing Ezzat Primary publication request: `2026-10-30T10:39:42.8577913Z`, operation ID `ddbf49be0cce5ce591efa7149f2cc448`, invocation ID `bb850352-38ea-47da-b7df-4f90f602f30b`.

## Submit Updates control flow

`nominateFMTeam()` first PATCHes `/nominated=true`, then calls `runSubmitUpdatesFlow`. Therefore the nominated audit proves the submit path was entered, not that the complete operation succeeded.

For this same-user Primary/Alternate swap:

- `buildSubmitUpdateInputs` diffs by user identity; neither Ezzat nor Mikael is new to the project.
- No nomination task/instance is present, and the resulting branch is `publish-only`.
- `publishSnapshotsDirectly` PATCHes `/publish` for both newly nominated rows and both retired rows.
- Only after those writes complete does the flow start `update-team-nomination` to reassign tasks.
- Failed publication propagates to `handlePostNominationWorkflowError`, which displays only `Failed to complete post-nomination workflow actions.`; the actual backend validation detail is not surfaced there.

The failing boundary is the four direct publication PATCHes, not a missing button click or an absent role-swap branch. Retrying without addressing the HTTP 400 has already repeated the partial nominated-only state.

## Release and isolated execution checks

- [Production build 440709](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=440709), source `ef9afa531186b9fd03dcec318f13db7ec8cc6faf`, finished 2026-10-30 07:59 UTC before the submissions. The overall run is partially succeeded, but production storage upload log66 ends with exit code 0 and `task result: Succeeded`.
- Its exact source already contains `publish-only` and the four-row direct-publication fix. Do not attribute this incident to a missing role-swap fix or assume an old browser bundle without separate evidence.
- Isolated in-memory execution of actual methods from that release using the seven production rows generated the expected four `/publish` patches and `update-team-nomination`, with Ezzat selected as the resulting published Primary. Side effects were captured in memory, not sent to production.
- A much older pre-`8bbc4a9a5` implementation returns `none` for this fixture, but that historical defect is not evidence of the October 30 execution.

## Remaining backend detail boundary

The captured Application Insights request/traces establish HTTP 400 but contain no response body or validation message. The generic core PATCH handler validates changed properties before persistence and returns HTTP 400 for invalid request shape or rule errors. A follow-up comparison against the freshly fetched `m6-reference/prd` branch establishes a concrete schema gap and reproduces the rejection as described below. The existence of `fm-team:publish` files in the working branch must not be mistaken for their presence on `prd` or in live cache.

Direct Cosmos AAD query was blocked by the account's public-IP firewall. Retrieving the function-specific master read key through Azure CLI was denied by RBAC. Do not bypass either restriction. Full live backend field metadata and the original HTTP 400 JSON body remain unavailable through these paths. No production PATCH was repeated for diagnosis.

## Production-branch schema gap and isolated validation

- Reopened the production page in an already authenticated session. Fresh Network responses again contain seven FM-team records and the same four current/published mismatches. No SSO challenge was needed for this session; no Submit Updates click or production mutation was performed.
- Fresh `git fetch --no-tags origin prd` in `m6-reference` resolves to `3d54400f0bea99dad854d6ea4e3c3b620ebc6a7a` (2026-10-05, release PR105534).
- That exact tree contains `fm-team:nominated` metadata/rules but **neither** `master/field/fm-team:publish.json` **nor** `rule/field/fm-team:publish.json`. There are no nested `fm-team:publish.*` definitions either.
- Both missing files were introduced by commit `c6eb5c1a065aecd561b952de1affbed69f6d1844` on 2026-10-08: `Update rule for publishing team member #1512302`. Their production-branch absence is a confirmed release-contract gap.
- Production frontend release `ef9afa531186b9fd03dcec318f13db7ec8cc6faf` calls `publishSnapshotsDirectly` through the generic validated core API. In contrast, existing published snapshots do not prove that this API ever accepted the field: other workflow paths can persist snapshots directly.
- The backend `prd` lockfile and installed validator both specify `@asiandevbank/common-api-ts` **0.0.20**. Its `ruleExecutor` loads all active master fields with prefix `fm-team:`. `validateField(['publish'], value, operation)` rejects a missing field before persistence.
- Isolated replay used the four snapshot objects generated from fresh production rows, field/entity/rule JSON read from the fetched `prd` Git tree, and exact extracted `validateField`/field-ID methods from 0.0.20. No validation-result stubs or network writes were used. All four return:

```json
{
  "code": "field",
  "detail": "Invalid property 'publish' for entity 'fm-team'.",
  "meta": { "fieldId": "fm-team:publish" }
}
```

- Adding only the existing object-type master field to a separate in-memory copy makes all four validations return `[]`; the `prd` fixture remains unchanged. This proves the missing-master-field rejection and removal of that rejection, not complete workflow success.
- The nomination section metadata/rules observed in Network expose only seven UI fields. They omit both `publish` and `nominated` by section membership, so their omission alone cannot prove either global field is absent.
- **Evidence boundary:** the original production HTTP 400 body and full live master/field cache remain unread. The demonstrated production-branch schema gap is the strongest identified cause and exactly reproduces the failure boundary; a live-only rule/cache divergence cannot be excluded without an authorized full metadata read or captured original error body.

Safe remediation is to release the two existing `fm-team:publish` definitions through the reference-data process, verify active live metadata and refresh the relevant rule-engine caches through the established process, then perform one approved Submit Updates retry and verify all four snapshots, header and task reassignment. Do not bypass validation or repair only the displayed name.


## Development fix status

The user's request to fix and open a PR into `dev` prompted a fresh `git fetch origin dev`. `m6-reference/origin/dev` at `9ffe8f71f3f41e6c04f66275e6cb148be4001519` already contains both complete definitions from `c6eb5c1`: active object-type `fm-team:publish` metadata and an active, visible, editable field rule with no additional validations. Four captured snapshot objects pass the actual object-type predicate and boolean rule checks. This is a contract smoke, not a live API write or full end-to-end workflow run.

There is no missing metadata implementation relative to `dev`; creating an empty or unrelated development PR would misrepresent the fix. The user subsequently explicitly approved promoting exactly these two files into `prd`, without merge, deployment or production retry.

## Approved production-target PR

- [PR109610](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/109610), active, non-draft, targets `prd` and links incident `1542260`. No auto-complete was enabled.
- Branch `fix/1542260-fm-team-publish-prd`, commit `98eb71363f71215bbc01b8bed3aa24caa64df990`, based on `3d54400`. Used isolated worktree `/tmp/m6-reference-1542260-prd`; the user's original feature branch was not switched or modified.
- Azure DevOps readback confirms exactly two added files, `master/field/fm-team:publish.json` and `rule/field/fm-team:publish.json`, totaling 17 lines. Both are byte-identical to the existing dev definitions.
- Full production-reference suite: `npm test -- --runInBand` in `.test`, **17 suites / 8,022 tests passed**. Staged whitespace check passed.
- Extended isolated smoke instantiates the actual 0.0.20 `RuleExecutor` class, initialization/context/evaluator methods and actual builtin/project factories, rather than supplying validation results. All four production-row payloads fail with missing-field errors on the base prd schema, pass after adding both final PR definitions, and reject a string-valued snapshot with a type error. Persistence/network adapters were not invoked.
- No source/build changes outside the two approved reference-data files; no new permanent tests or scaffolding. No merge, deployment, cache mutation, Submit Updates retry or production record repair was performed.

## Resolution boundary

The immediate cause is a failed publication step after successful nominated writes: all twelve publication PATCHes across three attempts returned HTTP 400. Resolve that backend rejection before asking the user to retry; then reconcile the full assignment set through the authorized flow or a separately approved, scoped repair. Do not merely replace the header name or silently switch every consumer to draft values. Recheck header and downstream task assignments after publication; persisted task assignment correctness was not investigated here.

## Related

- [[M6 FM Team Nomination Published Retry]]
- [[M6 Project Workflows]]
- [[M6 FM Team Status Timers]]
