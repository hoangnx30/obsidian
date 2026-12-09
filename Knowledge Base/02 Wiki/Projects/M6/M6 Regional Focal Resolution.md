# M6 Regional Focal Resolution

Source review: 2026-11-16, current local workspace. Deployed behavior and any specific project's actual focal were not inspected. Related: [[M6 Architecture Overview]], [[M6 Project Workflows]], [[M6 FA Setup Reset Assignment]].

## Project Detail retrieval

- `m6/src/app/features/project/project-detail/project-detail.service.ts:213-248` deduplicates in-flight/loaded lookups by `projectNumber::projectId`, clears previous focal, retries one error, then uses null. Null is also marked loaded for that key.
- `m6/src/app/core/services/api.service.ts:474-506` calls `GET /api/project-info/{projectNumber}/regionalFocal?projectId={projectId}` and returns `regionalFocal` as an AAD/Entra user object ID. Function-key absence outside local function-host mode returns null without HTTP.
- `m6-functions/src/functions/getProjectInfo.js:38-44` prefers persisted `reference/project` focal fields. It invokes the live resolver only if `getPersistedProjectFocals` reports `synced: false`.
- `m6-functions/src/services/regionalFocalService.js:282-300` treats a truthy `focalSyncAt` as synced. There is no age/TTL check. A synced document with absent/null `regionalFocal` returns null rather than triggering live recomputation.
- `project-detail.service.ts:155-198` resolves the user ID against loaded reference users for display name, email and network ID. `regionalFocalUserId` is the object ID; `regionalFocal` is a network identifier, not the same value.

## Live selection rule

Implementation: `m6-functions/src/services/regionalFocalService.js:55-188`.

1. Query M3 `core/financing` by project ID; collect country strings, trim, remove blanks and duplicates.
2. Exactly one country other than `REG`: read M6 `reference/country` by country ID and use its `region`.
3. More than one country, or any `REG`: query M3 `core/org-responsibility` for `role:regional`, `primary: true`; use the first returned record's organization. Read M3 `reference/organization`, walking parents until `type: DEP`; use that department's `code` as the region ID.
4. Read M6 `reference/region` by region ID; return its `focal`.

No financing country, missing country/region mapping, missing primary regional organization, broken organization hierarchy or absent region focal raises an error. `alternate` is included only for `returnFullData: true`; it is not a fallback when `focal` is absent. The normal HTTP endpoint turns resolver exceptions into HTTP500, after which Project Detail retries once and falls back to null.

## Separate consumer paths

- `regionalFocalService.js:232-271` also exposes a Redis-backed report helper with separate Regional/Country Focal keys and 24-hour TTL; successful values only. This helper is not used by the Project Detail endpoint above.
- `sovops-m6-default/src/activities/project.ts:48-181` implements the same financing/region selection rule in the Temporal activity. `src/workflows/fm-team-nomination.ts:108` calls it directly; it does not use the Project Detail persisted-project shortcut.
- `sovops-m6-default/src/services/workflow-service.ts:2356-2369` dynamically resolves the `regional-focal` role through the activity, with nullish fallbacks to persisted workflow input. The activity normally returns a nonempty focal or throws; those nullish fallbacks do not catch an exception.

## Local FM Activity Setup override

`m6-functions/src/services/fmActivitySetupService.js:93-98` currently contains an unconditional effective override:

```js
const a = 3
if (a == 3) return 'db3f0ff1-ca80-4fef-acea-fc3651678162'
```

This function returns the hardcoded ID without persisted/live reads if invoked. However, no caller/import of this function/service was found under local `m6-functions/src`, including ignored files. It therefore must not be presented as the active Project Detail or FM Activity Setup authorization path. Actual frontend FM Activity Setup edit gating compares `ProjectDetailService.regionalFocalUserId()` with `api.currentUserId`, case-insensitively (`m6/src/app/features/project/project-detail/fm-activity-setup/fm-activity-setup.service.ts:88-105`), then applies activity rules. The hardcoded helper's deployment status is unknown; no source correction was requested or made.

## Verification

Ran the actual local JavaScript resolver and `getProjectInfo` handler in an in-memory Node VM with isolated Cosmos/M3/Redis/Azure registration boundaries. Observed correct single-country selection, duplicate/whitespace normalization, multi-country and `REG` organization traversal, full-data alternate exposure, missing-country and missing-focal errors, synced-null handling and endpoint live fallback only for unsynced data. A separate invocation of actual FM Activity Setup service returned the hardcoded ID for two different project IDs with zero persisted/live resolver calls. No external network or business-data writes, repository source edits, permanent tests or temporary files.

## Persisted cache refresh and freshness limits

- `m6-functions/src/functions/job/timerSyncM3Data.js:433-494` registers the focal timer only outside `LOCAL`, with cron `0 30 */12 * * *` (00:30 and 12:30 in the function app's configured timezone). However, `cacheService.js:1235-1256` skips projects already synced since the start of the current UTC day unless explicit project numbers or `forceRefresh` are supplied. Thus this is not a guaranteed 12-hour refresh.
- `cacheService.js:1209-1233` limits the sweep to reference projects whose project numbers exist in local `core/project`. The sweep computes focal fields in bulk and updates the reference project Redis mirror as well as Cosmos (`1406-1419`).
- `m3ProjectDataService.js:648-683,1340-1360,1432-1438` also recomputes focals on qualifying financing and primary regional-org events. Financing delete/soft-delete does not take the normal recomputation path; an org event whose new payload is no longer primary/regional does not meet its guard.
- Both bulk and event sync retain a previous focal on resolution failure. If only Country Focal succeeds, the shared timestamp may still be refreshed while Regional Focal stays absent or old (`cacheService.js:1373-1412`; `m3ProjectDataService.js:656-680`). Because the endpoint checks only that timestamp, it can return null/stale Regional Focal without trying live resolution.
- `updateReference.js:138-188` starts asynchronous reassignment and FYI workflows when the first patch operation changes `region.focal`; it does not directly recompute the persisted project focal fields. `sovops-m6-default/src/activities/region-focal.ts:95-150` scopes reassignment to matching non-completed, nondeleted `fm-team-nomination` tasks, not every workflow definition.

These refresh and reassignment observations are source-level findings, not a live timer/event/reassignment execution.

## DEV E-054172-002: Settings change versus project header

On 2026-11-16 the user reported changing CWRD's Regional Focal to Djamshid in DEV Settings while project `E-054172-002` APFS Monitoring still displayed Anne Michelle Mendoza. Those exact live values are user-reported, not independently read.

The Settings component submits one `set /focal` operation through `ApiService.updateReference` (`m6/src/app/features/setting/regional-table/regional-table.component.ts:432-463`; `core/services/api.service.ts:538-558`). The backend writes the region and audit, starts reassignment/FYI workflows and emits `reference/region/update`; it does not request project snapshot recomputation or Redis focal invalidation. `getReference.js:12-24` reads region directly from Cosmos, so newly fetched Settings data can be correct while Project Detail still consumes an old project focal snapshot.

Runtime proof: executed the actual `updateReference` handler followed by actual `getPersistedProjectFocals` and `getProjectInfo`, with isolated in-memory boundary fixtures. After setting `region.focal` to the new ID, the project-info handler still returned the old ID from the project document with `focalSyncAt`. This reproduces the reported failure pattern without changing DEV. It is not proof of the specific deployed project's stored fields.

Live verification attempts: both user-provided URLs redirected the managed browser to authentication; Chrome DevTools had only a blank tab and the relay extension was disconnected. Azure CLI authentication was available, but direct DEV Cosmos access was firewall-denied and Function App function-key lookup was RBAC-denied. No firewall/auth configuration was changed, no credentials printed, no business data or source code modified. The owned browser tab was closed.

Correction implemented locally on `fix/region-focal-project-cache`, not deployed: successful regional focal updates refresh affected project snapshots and Redis rather than relying on the daily-skipping sweep. Reloading the page alone cannot repair a stale backend snapshot. Task reassignment remains separate from header-cache freshness.

## Cache-refresh fix verification

`m6-functions` now invokes the existing bulk focal resolver after the region PATCH and audit write whenever any patch operation targets `/focal`. Region-scoped resolution includes reference-only projects and bypasses the same-day skip. Only `regionalFocal` is PATCHed; the shared full-sync `focalSyncAt`, Country Focal and unrelated fields remain untouched. The returned complete PATCH document refreshes the reference project Redis mirror; exact affected Regional Focal memo keys are invalidated.

The scoped refresh rereads the authoritative region focal after all project/mirror/invalidation writes. If another successful Settings save changed it during the refresh, it repeats those writes using the latest focal before returning. This handles overlapping successful Settings saves, not atomic rollback or pre-existing scheduler/pubsub writer races. Refresh failures propagate; the region may already be saved and the same focal PATCH can be resubmitted.

Verification so far: four original regression cases failed before implementation, then passed. Two review-driven cases for full-sync scheduling and older-refresh-finishes-last also failed before correction, then passed. Final focused suite: 77 tests across four suites. Local HTTP smoke used actual handlers, focal services, Cosmos PATCH utility, Redis mirror and exact-key invalidation utilities against isolated SDK/network boundaries: baseline Save200 left project-info=Anne, final candidate Save200 returned project-info=Djamshid and updated the mirror, preserving Country Focal/name. No external writes, deployment or automatic backfill.

Removed the obsolete regression expecting a deleted hardcoded local debug user. Kept real single/multi-country resolution tests; their mock lookup dispatch now validates country/region IDs without conditional assertions.

## Published DEV fix

- [m6-functions PR 111373](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111373), commit `523df7ff`, was subsequently merged into `dev` as `1f929bcc` at2026-11-16T10:07:14Z. No assistant-triggered merge or deployment.
- Full backend suite with matching `m6-reference origin/dev` at `79a6866`: 263 passed suites, 3,482 passed tests, 18 existing skips. Earlier isolated runs lacked sibling fixtures, then exposed a different local reference revision; a detached matching-dev fixture worktree resolved those environment mismatches without editing rules/tests to hide failures. The owned reference fixture worktree was removed afterward.
- Scoped ESLint, Prettier and JavaScript syntax checks passed; normal commit hooks passed. Correctness/security reviewers closed both demonstrated findings.
- Original user checkouts/branches were preserved. The implementation remains available in `.worktrees/m6-functions-region-focal-cache`; no live focal values were changed and stale DEV snapshots were not backfilled.

## DEV Save500 after rollout: wrong Cosmos partition key

The user reported that Settings Save failed without an error body. Read-only Azure Application Insights evidence confirms `updateReference` HTTP500 at2026-11-16T10:14:02Z, duration4063ms, operation`f9586f560aa309b6a00d0b767671c3fd`; exception Cosmos404, source `src/utils/cosmos.js:174`. Correlated trace confirms the new focal-sync path ran. Azure ARM metadata for DEV `reference/project` reports partition key `["/number"]`.

The initial refresh incorrectly called Cosmos PATCH with `item(project.id, project.id)`. Follow-up changes pass `project.number` as partition key while retaining `project.id` as item ID. The original fake storage and local HTTP fixture incorrectly modeled an `/id` partition, explaining why earlier tests did not catch deployed incompatibility. The permanent storage fake now enforces `/number`; its two targeted regression paths failed before the fix.

Refresh failures now return standard HTTP500 JSON `errors[].detail` plus `regionSaved:true`, describing the partial save rather than producing an empty unhandled exception. Logs include region ID, error name/code and invocation ID; raw downstream diagnostics are not sent to the caller. Existing frontend toast remains generic; this is an API error-body correction, not a new toast implementation.

Verification:77 focused tests pass; full backend3482 passed/18 existing skipped with reference-dev79a6866 fixtures; scoped lint/format/syntax pass. Actual-handler local HTTP smoke with the deployed `/number` schema returns Save200 and fresh project/Redis values. A separate injected downstream failure returns structured500 and does not expose the private fixture diagnostic. These are isolated local runs, not a post-fix DEV Save. Browser relay remains disconnected and DevTools has no authenticated DEV page; no assistant-triggered DEV writes or deployment.

Follow-up [m6-functions PR111378](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111378) was published with commit`79ce92a8`, then README additions were removed in`f53202f9` at the user's request. The PR subsequently merged as`cffd8df9` at2026-11-16T10:27:36Z. No assistant-triggered merge, deployment or live focal writes.

## Persistent Save500 and clustered Redis invalidation

The next user-provided body had `regionSaved:true`. DEV telemetry at2026-11-16T10:35:22Z, operation`61e6c7eb859b7c6446f4d99b00be47d4`, records `Error` without a code or original message. Uncorrelated worker traces show connection to the reference Redis client immediately before failure. No raw CROSSSLOT message was retained, so the exact live exception cannot be asserted from that log alone.

ARM database metadata confirms Azure Managed Redis `EnterpriseCluster` on port10000. The initial focal invalidation called shared `deleteKeys`, which queues arbitrary project keys in `MULTI/EXEC`. [Microsoft clustering-policy documentation](https://learn.microsoft.com/en-us/azure/redis/choose-clustering-policy#multikey-commands-and-crossslot-behavior) distinguishes allowed cross-slot UNLINK from transaction restrictions. Executing the actual existing utility against an isolated real Redis cluster reproduced `Error`, no code, `CROSSSLOT Keys in request don't hash to the same slot`.

The scoped correction uses one direct UNLINK per project key, concurrently within the existing200-project chunk; it does not change the general shared delete utility or suppress Redis failures. The Settings failure logger now retains `error.message` server-side without returning it to the client. Regression storage now models cross-slot transaction rejection rather than mocking the delete utility to always succeed. Two existing Save/memoization cases failed before correction; focused77 tests pass after it.

Runtime proof: a real Redis cluster smoke executed actual `invalidateCachedRegionalFocals`, removed both targeted Regional Focal entries and preserved Country Focal and other-region keys. This proves the clustered invalidation fix locally, not the original exception text or a post-deployment DEV Save. The owned Docker probe was stopped/removed. No README changes or live DEV mutations.

Published active [m6-functions PR111383](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111383) into dev, commit`9874b215`, branch`fix/region-focal-cluster-invalidation`. Final backend263 suites/3482 tests pass,18 existing skips; scoped quality checks and normal hooks pass. Linked from merged PR111378, thread636445. No README changes. Owned Docker probe and reference fixture worktree removed; no post-fix DEV Save or rollout was performed.

## Repeated Regional Focal update mail investigation

User reported many Regional Focal update mails during Settings changes. `m6-functions/src/functions/updateReference.js:139-189` starts FYI delivery before the region PATCH (and therefore before later cache refresh). It always creates assigned/unassigned targets and does not compare oldFocal with newFocal. `services/temporalService.js:233-253` uses a Date.now-suffixed workflow ID unless the caller supplies one; this caller does not. Repeated Save/retry requests therefore create new mail batches even for an unchanged focal.

DEV telemetry confirms7 distinct CWRD FYI workflow starts between10:13:22Z and10:55:11Z on2026-11-16. Correlated request results:5 HTTP500 and2 HTTP200. These are starts, not confirmed mailbox deliveries. Isolated invocation of the actual update handler twice with old/new focal both the same user produced2 FYI starts and4 template-bearing targets for that user; no external workflow/mail was started.

The worker `send-fyi-notifications.ts:72-95` sends once per template-bearing target, with a maximum3 activity-attempt retry policy (`46-50`). `activities/region-focal.ts:137-150` only upserts matching task assignments and does not loop over project mails. Current evidence attributes repeated batches to HTTP starts; mail delivery retries or DEV debug-address routing have not been verified as amplifiers.

Suggested correction, not implemented in this investigation: only notify a real focal change after the region write succeeds; cache-only retries must not notify again, and use an appropriate revision-scoped idempotency identity for delivery. Keep reassignment, cache refresh and mail completion semantics separate. The user requested investigation only; no mail logic, mail settings or live data was changed.

## Settings save progress and completion

Implemented on frontend branch `fix/settings-save-indicator`, isolated from the backend cache/mail work. `SettingComponent` provides a page-scoped `SettingSaveService`; all Regional Focals, Country Focals, Sectors and Assessment Module mutations share its request lifecycle. Header feedback transitions from idle to “Saving changes…” and then “Changes saved” or “Save not completed”. A pending counter prevents early completion during overlapping saves; a failed request (including HTTP500 with regionSaved:true) cannot turn the batch green. Empty/cancelled requests do not claim success.

The Settings body uses native inert and aria-busy during saving; the status remains outside that inert subtree in BaseHeader's existing projected action area, with a polite live region. A page-scoped header wrap rule keeps feedback within320/768/1440px viewports. No global BaseHeader change, API contract change, backend mail modification or README edit. Three pre-existing should-create-only child specs were removed rather than expanding wiring-only assertions; six new service regressions cover meaningful state, concurrency, partial failure/retry, cancellation, empty completion and synchronous failure.

Browser proof used the actual SettingComponent, children, service and theme with an isolated local API fixture. Exercised Regional Focal save, Country Focal failure/retry, Sector update, Assessment creation/field edit, blocked tab interaction while pending, success/error status and narrow-screen header fit. No runtime JS errors observed. Temporary entry/tsconfig and the owned preview server were removed/stopped. This is not authenticated DEV post-deployment proof, and no live Save or mail was sent.

Published frontend [PR111387](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111387) into dev, commit `7e568b9c4`, active/non-draft. Final frontend: 3001 passing tests, 17 existing skips; production build, scoped ESLint, Prettier and normal commit hooks pass. Build retains budget/CommonJS warnings. Four local-browser screenshots (saving, saved, partial-save error, 320px) uploaded as PR attachments and linked in the Markdown description. No merge, deployment, README modifications or backend mail correction.

## Decision: Regional Focal changes are update-only

The user superseded the earlier deduplication proposal: changing Regional Focal must not create FYI/in-app notifications or send mail. On backend branch `fix/region-focal-update-only`, removed the Settings handler's entire startSendFyiNotificationsWorkflow call, its unused import and notification-only regionName variable. Region persistence, audit, reassignRegionFocal scheduling, project snapshot/cache refresh and reference-update SignalR synchronization remain unchanged.

Removed three obsolete positive mail-trigger/fallback tests. Existing actual-handler/cache tests now exercise the real FYI starter up to an isolated Temporal boundary and require no notification workflow on successful Save, failed region write, cache-refresh failure or same-focal recovery. RED: three consumer-visible no-notification assertions failed against dev; GREEN: 56 focused tests pass including daily-notification coverage, which remains enabled for unrelated use cases.

An isolated HTTP PATCH/GET smoke exercises the actual handler, focal/cache services, Cosmos patch helpers, Redis invalidation/mirroring and project-info handler: Save200, region/project/mirror focal=djamshid, Regional Focal memo invalidated, Country Focal retained, one audit record, one reassignment workflow start, zero notification batches. External infrastructure is faked; no live data, workflow or email was written. Worker/generic delivery code remains intact for other consumers and already-started executions. The cutover does not cancel existing workflow runs or remove historical notifications.

Published backend [PR111393](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111393) into dev, commit `6c041f14`, active/non-draft, based on merged cache PR111383 (`4a1583f`). Scope: three files,14 insertions/153 deletions. Final263 suites/3479 tests pass,18 existing skips;56 focused pass; scoped ESLint, Prettier, Node syntax and normal related-test commit hooks pass. Full suite used isolated matching reference-dev fixtures (`79a6866`), removed after verification. No README edit, merge, deployment, live Save, notification cleanup or workflow cancellation.

## Settings indicator PRD backport

On 2026-11-18, the user requested the frontend “fix(settings): show save progress and completion” PR into prd. Source PR111387 is now merged into dev as `ec8fe55e3`; its source commit is `7e568b9c4413b99d3f227eb77357eefe14f69908`. Created isolated branch `fix/settings-save-indicator-prd` from `origin/prd` at `4e877d8c0` and applied only that source commit without conflicts. Do not promote dev wholesale or include backend cache/notification PRs. The existing production-targeted reassessment release PR111833 is unrelated and remains unchanged.

Backport compilation and six save-lifecycle regressions pass on the prd baseline. Production build reports budget/CommonJS warnings. Fresh full-suite and actual-component browser verification are tracked for this target rather than reusing the dev counts or presenting earlier local screenshots as deployed PRD evidence.

Published frontend [PR111851](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111851), “fix(settings): show save progress and completion”, branch `fix/settings-save-indicator-prd` into `prd`, commit `601f196c0`. Exact source-PR scope:12 files,+245/-159, no conflicts or unrelated/backend/README changes. Six focused lifecycle regressions and final prd full suite pass:2226 tests,21 skips. Production build, scoped ESLint/Prettier and normal hooks pass; build retains budget/CommonJS warnings. Fresh local-browser smoke exercises all4 tabs, success/failure/retry, pending interaction blocking and320/768/1440px; no JS runtime errors. External APIs and existing dialogs were stubbed, not deployed PRD. Four fresh screenshots attached/linked in PR. Temporary preview sources/tsconfig/server/output removed. PR active/non-draft; no merge/deployment/live writes.

## Remaining Regional Focal backend PRD backport

The user requested all remaining changes from this Regional Focal thread to have prd PRs. Inventory confirms frontend111851 already exists. Backend source PRs111373 (snapshot/cache refresh),111378 (/number partition and safe partial-save response),111383 (cluster-safe invalidation) and111393 (no FYI/mail) are merged into dev but have no prd PR. Existing reassessment backend release111831 touches unrelated files and does not include these changes.

Created `fix/region-focal-settings-prd` from backend prd `ade3df8c`, applying only523df7ff,79ce92a8,9874b215,6c041f14. The README-only f53202f9 is unnecessary because README changes were excluded; documentation conflicts were resolved by retaining prd README byte-for-byte. All code merged without conflict; the automatic test merge needed whitespace formatting. Scope is seven source/test files, not a wholesale dev promotion. Existing shared reference fixtures were reused read-only, not removed.

On the prd baseline:113 focused tests pass; full249 suites/3085 tests pass with18 existing skips. Scoped ESLint/formatting and source syntax checks pass after formatting the merged test. Isolated actual-handler/services/Cosmos-patch/Redis HTTP smoke proves200 Save, safe500 with regionSaved:true,200 same-focal retry, project-info/mirror refresh, preserved Country Focal/full-sync timestamp, three reassignment starts and zero FYI batches. External SDK boundaries are fake; no live writes/mail or deployed-PRD proof.

Published combined backend [PR111857](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111857) into prd, branch `fix/region-focal-settings-prd`, commit `005b620f`, active/non-draft. Seven files,+457/-164 after formatting/normal hooks; no README change. Source PRs111373/111378/111383/111393 are all covered; frontend111851 already exists and was not duplicated. Final113 focused /3085 full tests pass,18 skips; source quality/syntax and normal related-test hooks pass. Isolated HTTP success/partial-failure/retry proof recorded above. No merge, deployment, backfill, live data change, mail or cancellation of pre-existing runs. This completes missing PR coverage for this Regional Focal thread only, not unrelated workspace releases.

## Notification trigger check before restoration — 2026-11-24

Current local `updateReference.js:138-175` starts Regional Focal reassignment, writes region/audit and refreshes focal caches; it has no FYI notification starter. Repository search found the two exact titles only in worker templates and tests, not an active title-specific producer. The retained generic `sendFyiNotifications` workflow still persists/pushes provided targets and sends template-bearing targets with a resolvable email. Existing executions are not cancelled by removal of the Settings starter.

Fresh Azure DevOps reads confirm [DEV PR111393](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111393) completed on2026-11-16T15:35:53Z, merge`63557bda`, and [PRD PR111857](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111857) completed on2026-11-18T10:18:15Z, merge`640b4366`. These supersede the earlier active-PR status snapshots above; merge is not proof of deployed runtime.

Executed the actual local Settings handler in a Node VM with isolated storage/cache/Temporal boundaries for a focal change followed by a same-focal Save: two reassignment starts, region/audit/cache effects on each request, zero `sendFyiNotifications` starts. No external writes or mail. Historical trigger: Settings region `/focal` Save targeted the new focal with “New Regional Focal Assignment” and the old focal with “Regional Focal Updated”; the earlier implementation did not require old/new IDs to differ or the subsequent persistence/cache work to succeed. No deployed environment or mailbox was inspected in this check.

## Decision: restore assigned/unassigned notifications — 2026-11-24

The user superseded the earlier update-only decision: the Regional Focal notification logic is correct and its removal should be reverted. Restored only the production handler import, region-name fallback and original two-target `startSendFyiNotificationsWorkflow` call from before PR111393. Reassignment, cache refresh, `/number` partitions, cluster-safe invalidation, audit and SignalR remain unchanged. The original pre-PATCH timing, timestamp-based batch identity and lack of old/new equality check are deliberately retained; no deduplication was requested.

Restoration is on local backend branch `fix/restore-regional-focal-notifications`, not deployed. The existing handler/cache regression now requires assigned mail to the new focal and unassigned mail to the old focal; removed obsolete no-FYI assertions. A notification-start failure still permits region/cache persistence. RED failed because no batch existed; GREEN passed32 focused tests. ESLint, Prettier and JS syntax pass for both restoration files.

Actual local handler plus actual generic notification starter exercised through localhost HTTP PATCH:200, one reassignment start, one FYI batch with the two expected recipients/templates, and region/audit/cache effects retained. Cosmos/cache/Temporal boundaries are isolated; no external notifications/mail, deployment or live writes. The full suite initially exposed an unrelated UCSR definition-copy test pinned to the old object shape without `category:FYA`; removed that wording/configuration test and its two unused filesystem imports instead of repinning it. Existing formatting drift and a skipped-test lint warning in that test file were not restyled or suppressed.

Final verification:275 backend suites /3724 tests pass,18 existing skips. Restoration commit`91104270` contains only handler/cache-test changes; separate commit`70416fa3` removes the obsolete UCSR copy test. Normal related-test, ESLint and Prettier commit hooks passed. Backend package has no build script; `node --check` passed for the restored handler. Branch remains local, with no push, PR or deployment.

Published [m6-functions PR112678](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112678), `revert(settings): restore regional focal notifications`, from`fix/restore-regional-focal-notifications` into`dev`. Azure creation response confirms Active/non-draft and correct source/target; branch pushed with commits70416fa3/91104270. Markdown description includes before/after evidence and original same-focal/retry send semantics. No merge, autocomplete or deployment.

## Notification restoration PRD backport — 2026-11-24

User requested a PR into`prd`. Created isolated branch`fix/restore-regional-focal-notifications-prd` from fresh`origin/prd` at`cd3010b`, applying only restoration commit`91104270` without conflicts. Excluded unrelated DEV UCSR cleanup70416fa3 and all other dev changes. Scope: handler and existing cache/recipient tests only; no README/worker/templates/configuration changes.

Fresh prd verification:31 focused tests pass; both files pass ESLint/Prettier and handler syntax. Actual prd starter plus actual baseline/candidate handlers through localhost HTTP PATCH:baseline200/zero FYI batches, candidate200/one FYI batch with assigned/new and unassigned/old targets; both preserve region/audit/cache effects. External boundaries isolated; no real mail, live data write or deployment.

Published [m6-functions PR112682](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/112682), `revert(settings): restore regional focal notifications (prd)`, source`fix/restore-regional-focal-notifications-prd`→`prd`, commit`bae8339`. Azure confirms Active/non-draft and expected source/target. Exactly2 files,+55/-4, excluding unrelated UCSR cleanup. Fresh full prd suite:250 suites/3113 tests pass,18 existing skips; normal commit hooks pass. DEV PR112678 remains the corresponding development PR. No merge, autocomplete, deployment or real mail.
