---
type: diagnosis
status: merged
created: 2026-08-13
updated: 2026-09-30
tags:
  - knowledge-base/project
  - m6/fm-reassessment
  - m6/bug
---

# M6 FM Reassessment Confirm Button State

Azure work item `1463574` reports that Confirm remains disabled after changing either Overall Entity FM Risk Rating or Project FM Risk Rating.
Azure work item `1459845` describes the same Dress Rehearsal FM Reassessment symptom for project `10014843-000` and user `NVF`.

## Root Cause

`ExpansionItemComponent.confirmDisabled()` depends on the server-backed `reassessmentConfirmed` input. `onRiskRatingChange()` only emits `riskRatingChange`; it does not mark the component locally dirty or override the confirmed state.

The parent persists the new rating and `confirmedReassessment.<field> = false`, then reloads all FM reassessment data. Therefore Confirm cannot enable immediately after the selection. It remains disabled until the PATCH completes and the reload supplies `reassessmentConfirmed = false`; a failed or stale reload leaves it disabled without user-visible error handling.

## Reproduction Evidence

A temporary focused Angular test used the actual component methods with current-year/edit permission enabled:

1. Start with `reassessmentConfirmed = true`.
2. Call `onRiskRatingChange('risk-rating:high')`.
3. Expect `confirmDisabled()` to be `false`.

The test failed deterministically with `Expected true to be false`, proving that a valid local change does not transition the button state.

The existing service test passes and confirms the backend payload sets `confirmedReassessment.preMitigationRiskRating = false`. This narrows the defect to the UI state gap before/after persistence rather than the PATCH payload.

## Ruled-Out Workflow Regression

Commit `24ed82ad` moved workflow completion from rating edit to explicit confirmation. The test environment bundle contains that behavior, and the corresponding frontend build was available before the work item was filed. Temporal completion on edit is therefore not the primary cause of this button-state defect.

## Recommended Fix Direction

Track a local dirty/unconfirmed state per expansion item (or optimistically update the parent page model) when `riskRatingChange` fires. Drive Confirm from that state immediately, then reconcile it with the PATCH result. Add visible error handling that restores or explains the state if persistence fails.

## Approved Implementation Specification

The approved scope is frontend-only and is recorded in `m6/SPEC.md`.

- `FmReassessmentService` owns the optimistic page-state update, persistence outcome, rollback, and reload.
- Changing either FMA-level rating immediately marks only that rating unconfirmed.
- Failed persistence restores the prior state and displays an error; an unsaved rating must not remain confirmable.
- Editing must never complete the workflow; explicit Confirm retains the existing completion behavior.
- Entity and Category FM Risk Rating controls, Core API contracts, backend code, workflow definitions, and Temporal behavior remain out of scope.
- Focused service-logic tests and the Angular production build are required before handoff.

## Implementation Outcome

`FmReassessmentService.updateFMAReassessment()` now updates the edited rating's page state synchronously and marks only that rating unconfirmed. This enables its Confirm action immediately while the Core API request is pending, without changing the existing PATCH contract or completing the workflow.

If persistence fails, the service restores the previous value and confirmation state for the affected rating and displays a danger alert. The rollback checks that the current value still matches the failed attempt, preventing a late failure from overwriting a newer user edit.

Implementation commits:

- `f95f57f8` — optimistic rating state and field-isolation tests.
- `cb69ce76` — failure rollback, concurrency guard, and danger alert.
- `fee18dac` — verification record and manual-test blocker.

Verification completed:

- Focused service spec: 5 tests passed.
- Full Angular headless suite: 1399 tests passed.
- Angular production build: passed with pre-existing budget/CommonJS warnings.
- `git diff --check`: passed.
- Manual browser verification remains blocked because the available test/dev project `10014859-000` has no seeded FM Reassessment ratings; shared environment data was not mutated to manufacture a case.

## Delivery

- Azure DevOps PR `97021` merged `fix/1463574-fm-reassessment-confirm-state` into `dev` as merge commit `971035c9`.
- The fix is present in `origin/main` via `52e4de2f` (`Merged PR 97055: Sync dev to main for Go-live`) and is an ancestor of the local `m6` checkout inspected on 2026-08-14.
- Before completion, commit `7f8e7b46` removed `SPEC.md`, `tasks/plan.md`, and `tasks/todo.md` from the PR. The final diff contains only `fm-reassessment.service.ts` and `fm-reassessment.service.spec.ts`.
- Unrelated APFS history and the local uncommitted `package.json` update were excluded. Work item `1463574` remained linked and Azure completed the merge successfully.

## Follow-Up Check for Work Item 1459845

On 2026-08-14, work item `1459845` was checked against the current local `m6` checkout. The merged service code still performs the optimistic page-state update in `FmReassessmentService.updateFMAReassessment()`: editing `overallControlRiskRating` or `preMitigationRiskRating` immediately updates the matching page-data rating and sets only that rating's `reassessmentConfirmed` flag to `false`. That is the state consumed by `ExpansionItemComponent.confirmDisabled()`, so the Confirm button should enable after changing either reported rating when the selected year is current and the user has project setup update access.

Validation status: git ancestry confirmed the fix merge `971035c9` is included in both local `HEAD` and `origin/main`. A focused Angular spec run was attempted twice, but Angular/esbuild crashed during the build phase with `fatal error: all goroutines are asleep - deadlock`, so no fresh local assertion result was produced in that environment.

## Unconfirmed Rating Usage

When a rating is changed, the UI writes the relevant `confirmedReassessment` field to false: FMA-level `overallControlRiskRating` or `preMitigationRiskRating`, agency-level `controlRiskRating`, or control-risk-level `riskRating`. This false value means the rating needs explicit user confirmation; it does not by itself complete or move the workflow.

Current consumers are limited to FM Reassessment page state and audit display. `FmReassessmentService.isDisplayedVerificationBanner` shows the page warning when any tracked confirmation flag is false. `ExpansionItemComponent.confirmDisabled()` enables Confirm only when the item is unconfirmed, the selected year is current, and the user can update project setup. The FM Reassessment audit-trail processors format confirmation changes as `Yes` or `No` under `Reassessment Confirmation`.

Backend initiation creates copied reassessment records with confirmation flags defaulted to true. Newly created control-risk reassessment records from the UI default their own `confirmedReassessment.riskRating` to false so the new rating also requires confirmation.

## Current Confirm Behavior Check

On 2026-08-17, the current local `m6` source shows that FM Reassessment Confirm is emitted by `ExpansionItemComponent` only when the item is not already confirmed. The button is disabled when `reassessmentConfirmed` is true, the selected reporting year is not the current year, or the user lacks `PROJECT_SETUP` update access.

The parent `FmReassessmentComponent` delegates each Confirm event to `FmReassessmentService`: Overall Entity and Project FM ratings call `confirmFMAReassessment`, Entity FM Risk Rating calls `confirmFMAAgencyReassessment`, and category FM Risk Rating calls `confirmFMAControlRiskReassessment`. Each service method patches the relevant Core record's `confirmedReassessment` flag to true, reloads page data, and then invokes `FmReassessmentLifecycleService.complete()`.

The lifecycle config for FM Reassessment uses workflow code `fm-reassessment`, normal stage `annual`, and complete action `confirm`. Completion is attempted only when there is an active annual setup task, the workflow is not completed or locked, and the current user is the task assignee. In that case the UI calls `updateTaskResponse(task.id, { action: "confirm", comments: "", inputs: {} }, true, { wait: true })` and waits for the task to report completed if the response is accepted.

On 2026-08-23, the worker-side FM Reassessment task-assignment mail template was added in `sovops-m6-default` as `fm-reassessment-task-assigned`. The subject renders as `FM Reassessment ${from.inputs.reportingYear}`, the body asks the assignee to update Project `${subject.code}` FM Reassessment for that year, and the button link resolves to `/projects/{projectNumber}/fm-reassessment?year={reportingYear}`. The `m6-reference` `prd` workflow definition already points annual `notify.mail.template` at this template and sends it to `from.inputs.fmTeamMemberId`.

This confirms the current contract: editing a rating marks it unconfirmed without completing the workflow; explicit Confirm persists the confirmed flag and attempts to complete the assigned annual FM Reassessment task.

## Confirm-Gated Display Planning

On 2026-08-18, Azure work item `1468441` clarified a related but distinct issue: FM Reassessment rating edits must not become the latest displayed system ratings until the user clicks Confirm. The affected labels are FM Risk Rating, Entity FM Risk Rating, Overall Entity FM Risk Rating, and Project FM Risk Rating.

The current local source writes unconfirmed edits into canonical rating fields (`control-risk.riskRating`, `agency.controlRiskRating`, `fma.overallControlRiskRating`, and `fma.preMitigationRiskRating`) while setting the matching `confirmedReassessment` flag to false. Because accordion/setup display values read those same canonical fields, the display naturally switches to the draft value before Confirm.

Production verification status on 2026-08-18: the production FM Reassessment page for project `10014858-000` and the loaded production Angular bundle were inspected. The production bundle points to the protected Core API host pattern used by the source. However, real production backing document payloads were not captured: direct Core API calls returned `401`, Chrome response bodies were not exposed through the available browser-control wrapper, and Chrome JavaScript execution through Apple Events was disabled. Any statement about missing previous-value fields is therefore grounded in source-code/local-emulator evidence until a sanitized production `fma`, `agency`, and `control-risk` sample is obtained.

The planning recommendation is now stronger than a UI-only fix: update the current data model using the existing M6 `publish` snapshot pattern. Root rating fields should hold the current draft/edit value, while `publish.<field>` holds the latest confirmed value. Edit actions continue writing root values and mark the rating unconfirmed; Confirm copies the root value into `publish.<field>`, marks the rating confirmed, and preserves the existing workflow completion behavior. Audit-history reconstruction is useful for one-time remediation, but it should not be the normal runtime display mechanism.

Existing affected records also need a remediation path. Confirmed records with missing `publish` can seed `publish.<field>` from the current root value. For records where `confirmedReassessment.<field> = false` and `publish.<field>` is missing, the current root value should be treated as the draft value, the previous confirmed value should be recovered into `publish.<field>` from audit history where possible, and unrecoverable records should be reported for manual correction. Open concerns: product/data approval is needed for the exact `publish` paths, production backing payload verification, and how to handle multiple control-risk rows for the same agency/category. The implementation plan is recorded in `tasks/plan.md` and `tasks/todo.md` for work item `1468441`.

The consumer audit must include all FMAP/action-plan creation paths that prefill risk rating from FM Reassessment `control-risk` rows. The current source pattern appears in both FM Reassessment creation and the shared APFS action-plan creation dialog, which is used by APFS Review, Management Letter Review, and APFS Submission Review Monitoring mitigation-action flows. Those source lookups should resolve confirmed risk rating from `control-risk.publish.riskRating` when available, while already-created FMAP/PAP action-plan records keep their own saved risk rating.

## Confirm-Gated Display Implementation for Work Item 1468441

On 2026-08-18, the implementation adopted the `publish` snapshot model for FM Reassessment confirmed risk ratings.

The frontend now treats root rating fields as draft/edit values and `publish.<field>` as the confirmed display value. `FmReassessmentService` projects accordion/header display ratings from `publish` when available while keeping edit controls bound to root values. Confirm actions now copy the root draft into the matching `publish` path and then set the corresponding `confirmedReassessment` flag to true before preserving the existing workflow completion path.

The confirmed snapshot paths are:

- `control-risk.publish.riskRating`
- `agency.publish.controlRiskRating`
- `fma.publish.overallControlRiskRating`
- `fma.publish.preMitigationRiskRating`

New FM Reassessment records created by `initiateFmReassessment` seed those `publish` values at creation time. Existing data is handled by the dedicated internal-dev backfill `backfillFmReassessmentPublish`: confirmed records seed missing `publish` from root values; unconfirmed records keep the root value as draft and recover the last confirmed value from audit history; unrecoverable fields are returned in the `unresolved` report and are not written.

The shared frontend helper `@shared/utils/reassessment-publish` is used by FM Reassessment, FM Reassessment creation, APFS action-plan creation, and Project Overview. This covers the APFS Review shared dialog and the Management Letter Review / APFS Submission Review Monitoring FMAP creation paths that reuse that dialog. Existing created FMAP/PAP records continue to show their own persisted risk rating.

Implementation commits:

- `m6` `a1546b0a` — publish confirmed risk ratings in FM Reassessment.
- `m6` `a470f2d7` — move the publish helper to `@shared/utils` and use published ratings in Project Overview.
- `m6-functions` `a6f6931` — add FM Reassessment publish backfill.
- `m6-functions` `c0d7a9f` — seed publish ratings on new FM Reassessment records.
- `m6-functions` `89e2367` — report unresolved publish backfill fields without writing them.

Verification completed:

- `m6`: `./node_modules/.bin/tsc --noEmit -p tsconfig.app.json` passed.
- `m6-functions`: `npm test -- --runInBand __test__/functions/internal-dev/backfillFmReassessmentPublish.test.js __test__/services/initiateFmReassessment.test.js` passed with 13 tests.
- The Angular Karma focused test and production build were attempted, but the local Angular builder aborted with exit code `134` before test/build diagnostics were emitted.

## Reference Metadata Follow-Up

After testing Confirm, Core API validation rejected the new `publish` patch with `Invalid property 'publish' for entity 'control-risk'` and `fieldId = control-risk:publish`. The fix requires `m6-reference` to deploy alongside `m6` and `m6-functions`.

The reference update adds `publish` as an object field and no-op rule field for all three reassessment entity types:

- `control-risk:publish`
- `agency:publish`
- `fma:publish`

The FM Reassessment audit processors were also updated to explicitly suppress internal `publish` snapshot details from audit display. Users should continue to see the meaningful rating changes and `Reassessment Confirmation`, not the backing snapshot object.

The rule field metadata must set `visible: true` as well as `editable: true`; Core API validation rejects a patch to an otherwise valid field when the field is not accessible, returning a `visible` error such as `'publish' is not accessible`.

PRs to `prd`:

- `m6` PR `97637`
- `m6-functions` PR `97638`
- `m6-reference` PR `97652`

## Migrated Header Rating Records

Some migrated FM Reassessment projects can have reassessment `control-risk` rows but no reassessment `fma` or `agency` rows. In that state, the page cannot show or confirm Overall Entity FM Risk Rating, Project FM Risk Rating, or Entity FM Risk Rating because the Confirm action has no target record.

The corrected frontend follow-up does **not** seed records during `FmReassessmentService.loadPageData()`. Missing header/entity records are lazy-created only when the user edits the related rating:

- `onUpdateFMAReassessment` / `updateFMAReassessment()` creates the missing current-year reassessment `fma` row if no target row exists. It clones the latest non-reassessment project `fma` record, stores the old values in `publish.overallControlRiskRating` and `publish.preMitigationRiskRating`, writes the user edit to the root draft field, and marks the edited confirmation flag false.
- `onUpdateFMAAgencyReassessment` / `upsertFMAAgencyReassessment()` creates the missing current-year reassessment `agency type=fma` row if no target row exists. It clones the latest matching non-reassessment agency record, stores the old value in `publish.controlRiskRating`, writes the user edit to root `controlRiskRating`, and marks `confirmedReassessment.controlRiskRating` false.
- Existing reassessment rows still use PATCH/update behavior. Edits do not complete the workflow; explicit Confirm remains the only path that copies draft values into `publish` and attempts workflow completion.

Follow-up on 2026-09-30 removed cross-field rating backfill during lazy `fma` creation. When the reassessment `fma` row is missing, editing Overall Entity FM Risk Rating now creates a row containing only `overallControlRiskRating`; it does not copy `preMitigationRiskRating` from the non-reassessment source into the new row, `publish`, or `confirmedReassessment`. The reverse behavior is symmetrical when Project FM Risk Rating is edited. `publish` may preserve the previous source value only for the field being edited, and the new confirmation object marks only that edited field false. Existing reassessment rows and agency/control-risk creation paths are unchanged.

Verification for this follow-up: the focused service suite passed 11 tests, the full Angular headless suite passed 2015 tests with 17 skipped, ESLint passed for the changed service/spec, and `git diff --check` passed.

Delivery: `m6` commit `ab66decc` on branch `fix/fm-reassessment-rating-backfill`; Azure DevOps PR [105125](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/105125) targets `dev`.

### Entity FM Risk Rating fallback audit

`upsertFMAAgencyReassessment` checks the loaded reassessment map by `agencyId`; when a row exists it PATCHes that row. Before the 2026-10-01 follow-up, the missing-row path queried `core/agency` for the newest non-reassessment source and copied its metadata plus `controlRiskRating` into the new reassessment record's published fallback.

The 2026-10-01 implementation removed that source fallback. When no reassessment agency row is found, `createAgencyReassessmentRecord` now performs no source `getCore` query and creates a minimal row containing only project number, agency id, `type = fma`, the user-entered draft rating, `createdFrom = fm-reassessment`, reporting year, an empty `publish` object, and `confirmedReassessment.controlRiskRating = false`. Existing reassessment rows continue to use PATCH. Commit `a368b91d`; Azure DevOps PR [105223](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/105223) targets `dev` as a follow-up to merged PR 105125.

The existing-row check has a reporting-year risk. With Show All Mitigation Actions enabled, `buildFmReassessmentFilter` omits `year`, so reassessment agency rows from every year are loaded. `arrayToObject(..., 'agencyId')` then collapses them by agency only, with the last returned row winning and no explicit sort. An older or different-year row can therefore be treated as the current selected-year row and PATCHed instead of creating the missing selected-year row. A safe fix should key or select existing agency reassessments by `agencyId + selectedYear`, independently of the Show All action-plan display setting.

PR to `prd`: `m6` PR `97820` (`e31a6688`).

Reference follow-up on 2026-08-19: Core API create validation also requires metadata for reassessment identity fields written to newly-created rows. `m6-reference` PR `97866` adds master/rule fields for `fma:created-from`, `fma:year`, `agency:created-from`, and `agency:year`, all visible/editable and non-required, to unblock lazy-created reassessment `fma` and `agency` records.

Migration follow-up on 2026-08-19: `m6-functions` PR `97870` adds internal-dev migration op `recreate-fm-reassessment-control-risk`. The Azure Function dispatcher remains thin; the migration implementation lives in `m6-functions/src/services/prd-migration/recreateFmReassessmentControlRisk.js`. It reads source rows directly from `core/fm-setup` where `type = fm-setup:fmap` and `properties.migrated = true`. Before recreating rows, it deletes existing `core/control-risk` records where `properties.migrated = true` and removes their Redis cache entries, making the operation rerunnable after a prior migrated-data load. It then rebuilds FM Reassessment `control-risk` rows, links each row by `actionPlanId`, copies source `properties`, seeds `publish.riskRating` from the FMAP risk rating, sets `confirmedReassessment.riskRating` true, and writes Cosmos, Redis cache, and audit rows. The op skips existing non-migrated `actionPlanId + year` rows, has no dry-run or overwrite mode, and leaves missing source values blank rather than applying default values. It infers years from `annualTargetYears`, `planCompletionDates`, `planCompletionDate`, or `timeFrame`, with an optional explicit `year` override for one reporting year.

Migration performance follow-up on 2026-08-30: the recreate op should avoid unbounded Cosmos pressure when many migrated FMAP records are present. Existing reassessment `control-risk` checks are grouped by project number batches using `ARRAY_CONTAINS(@projectNumbers, c.projectNumber)`, and migrated `control-risk` deletes use the shared `deleteManyRecords` helper instead of one concurrent delete promise per row. This keeps the operation rerunnable while reducing socket-timeout risk on large production data sets.

Dry-run follow-up on 2026-08-30: `recreate-fm-reassessment-control-risk` accepts `dryRun`. Dry run still scans migrated FMAP source rows and migrated `core:control-risk` rows, reports `plannedDeleteMigratedControlRiskCount`, and calculates replacement rows, but it does not delete Cosmos rows, evict Redis cache entries, upsert replacement `control-risk` records, or create audit rows. The internal e2e migration app exposes this as a default-checked Dry run checkbox and shows the run mode plus planned deletes in the result card.

## Reference Risk-Rating Editability Follow-Up

On 2026-08-19, `m6-reference` PR `97964` to `prd` linked Azure work item `1459845`. The PR updates `rule/field/fma:pre-mitigation-risk-rating.json` and `rule/field/fma:overall-control-risk-rating.json` so those FMA risk rating fields remain editable for active administration projects when `field('fma:created-from') === 'fm-reassessment'`. This keeps migrated or lazy-created FM Reassessment FMA rows editable after the reassessment metadata follow-up, allowing the user edit to mark the rating unconfirmed and re-enable Confirm.

Validation: `jq empty rule/field/fma:overall-control-risk-rating.json rule/field/fma:pre-mitigation-risk-rating.json`.

## Reporting Year Selection

On 2026-08-19, the current `FmReassessmentComponent` builds Reporting Year dropdown options from the project effectivity year through the project closing year. Missing dates fall back to the current calendar year. Future years are present in the dropdown but disabled.

The selected year is intended to initialize from the `year` query parameter when it parses as an integer; otherwise it uses the active FM Reassessment workflow reporting year. In the current implementation, a missing query parameter becomes `Number(null) === 0`, so the integer branch selects `0` and the later truthy guard skips the update. That leaves `FmReassessmentService.selectedYear` at its default current calendar year instead of using `activeReportingYear()`. Non-numeric query-parameter values still fall back to the active workflow reporting year. `FmReassessmentLifecycleService` chooses the newest unfinished workflow instance by reporting year, falling back to the newest instance when all are completed.

`FmReassessmentService.loadPageData()` applies the selected year to reassessment `control-risk`, `fma`, and `agency` queries. The FM setup/action-plan query always limits to active FMAP rows for the project; when Show All Mitigation Actions is off, it further filters to rows whose period-covered range contains the selected year or whose plan completion date falls within that year.

## Related

- [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Operations and Testing]]

## Evidence

- `m6/src/app/features/project/project-detail/fm-reassessment/components/expansion-item/expansion-item.component.ts`
- `m6/src/app/features/project/project-detail/fm-reassessment/fm-reassessment.service.ts`
- `m6/src/app/features/project/project-detail/fm-reassessment/fm-reassessment.service.spec.ts`
- Azure work item `1463574`
- Azure work item `1468441`
- Azure work item `1459845`
- `m6-reference` PR `97964`
- `m6/SPEC.md`

## Ticket 1535931 — new published-first control, 2026-10-31

[[M6 FM Reassessment Revamp Ticket 1535931]] refines the new UI separately from the historical accordion presentation above. The new selector defaults to the published ID, then shows the user's local selection without a second Published/Draft display. It enables Confirm only after the selected draft has persisted and no operation is in flight, avoiding stale-value publication. Successful Confirm updates `publish` and the confirmation flag, then disables; failures remain retryable. Shared service writes synchronize raw records before refresh and reject late project/year callbacks. The legacy component/template/CSS are preserved; the shared service fix also protects its persistence calls.

Verification: 52 focused control/service tests pass; production build and affected-path lint pass. Full suite has one failure in an untouched FM Team Nomination date-boundary assertion (expected 2026-10-30, actual 2026-10-31). Browser verifies actual single-control layout and read-only state, not shared DEV mutations.
