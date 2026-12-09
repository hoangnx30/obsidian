# M6 Audit Genie Review Audit Trail

## Finding

Audit Genie completion events are consumed by `m6-functions/src/functions/pubsub/topic-fm-docs-processing.js`. The importer writes review results directly to Cosmos and Redis rather than calling the generic `/core/{container}` POST/PATCH handlers. Before 2026-09-11, those direct writes therefore bypassed the audit records normally created by the core handlers.

The affected result containers were:

- `core:apfs-review` for APFS Review.
- `core:apfs-ml-review` for the Management Letter checklist.
- `core:apfs-ai-review-output` for Management Letter observations/output.
- `core:aefs-review` for AEFS Review.

## Implemented contract

Direct Audit Genie upserts now call a shared audit helper after Cosmos persistence and before the event is considered complete. The helper writes to the corresponding `audit:core-*` container using user `system`:

- A previously unknown item ID produces a `Create` record containing its business fields.
- An existing item ID produces an `Update` record containing top-level JSON Patch operations for changed fields.
- An unchanged retry still produces an `Update` record with an empty change list, so a retry after a prior audit-write failure cannot silently finish without evidence that the Audit Genie result was processed.
- Cosmos internal fields and `id` are excluded from audit changes.

The pre-response checklist seeding activity may still create blank review rows directly. That is intentional for this scope: the returned Audit Genie result is the auditable event, and its import is recorded as an update when a seeded row already exists.

## Review UI

The shared APFS/AEFS page header already rendered the history button, but `aefs-review.component` did not subscribe to `auditTrailClick`. AEFS Review now opens the shared audit dialog scoped to the IDs of the currently loaded `aefs-review` rows. Generic field processors are registered for APFS Review, AEFS Review, Management Letter Review, and Management Letter Review Output so those audit containers can be transformed for display.

APFS Review now applies the same row-scoped dialog contract to `apfs-review`. Management Letter Review opens one combined dialog using per-container ID scopes: checklist row IDs query `apfs-ml-review`, while AI observation/output row IDs query `apfs-ai-review-output`. This prevents either audit query from broadening beyond the records loaded for the current review.

Review audit display is intentionally narrow. For APFS Review, AEFS Review, Management Letter Review, and Management Letter Review Output, the transformation layer emits only `Response`, `Comment`, and `Evidence`. Structural and source fields such as `question`, `sortOrder`, identifiers, and AI metadata are suppressed. Evidence values display only the unique `fileName` values found in the evidence payload, not page numbers, highlights, body text, or serialized JSON. Audit events containing only excluded fields produce no blank placeholder row.

Both stored response shapes are included: `response` and `textResponse` are presented under the common field label `Response`. Coded `response` values are batch-resolved through `master:value`, so IDs such as `apfs-review-response:unqualified` display as `Unqualified`; the same lookup supports AEFS and Management Letter response IDs. Plain `textResponse` values remain unchanged. A readable suffix-based fallback is used if the master lookup is unavailable.

During local development, changing the processor registration through Angular HMR does not necessarily rebuild the singleton `AuditTrailTransformationService` registry created by the app initializer. A tab that was already open can therefore continue rendering with the old generic processor until a full page reload. Browser verification on APFS Review reproduced the stale state (serialized Evidence JSON plus Question/Sort Order/Alias rows), then confirmed that a full reload loaded the narrowed processor: Evidence displayed only `49240-002_2024 APFS.pdf`, the excluded fields disappeared, and the result count dropped from 190 to 97 rows. A normal application bootstrap/deployment initializes the new registry directly; no production workaround is required.

## Subsection labels — 2026-11-11

APFS Review and AEFS Review now show `{subSection} Response` and `{subSection} Comment` in the audit field column, for example `C.2 Response` and `C.3 Comment`. Both `response` and `textResponse` use the Response suffix.

Each page's `openAuditTrailDialog` passes an `id` → `subSection` map from its loaded review rows as `lookupContext.reviewSubSections`. `GenericFieldAuditTrailProcessor` exposes a field-name formatting hook; `ReviewChecklistAuditTrailProcessor` uses the mapped subsection only for those three paths. No extra fetch, ID parsing, alias substitution, backend change or historical-audit rewrite is needed. Evidence, Risk Items, From/To history and Management Letter audit labels remain unchanged. A missing map/entry retains the existing unprefixed label.

Validation for this enhancement:

- A regression covering two question IDs, object-shaped Create changes, JSON Patch Update changes and previous values failed before implementation and passed afterward; all four review-processor tests passed.
- The initial full run found two component tests that asserted an exact forwarded dialog-config object and rejected the newly required lookup context. Those incidental wiring assertions were removed rather than re-pinned; the permanent processor behavior regression and actual-dialog browser smoke cover the feature.
- Final full Angular suite after removing the two obsolete wiring assertions: 2,515 passed, 17 skipped; command exited successfully.
- Production build passed with bundle-size/CommonJS warnings; final changed-file ESLint and Prettier checks passed.
- A disposable Angular browser smoke invoked the actual APFS and AEFS dialog-configuration methods, mounted the actual shared audit table with API fixture records and verified `C.2 Response`, `C.2 Comment`, `C.3 Response`, `C.3 Comment` for both families. The isolated Karma debug browser showed the AEFS rows with 1 spec/0 failures and no browser errors. This is fixture-backed UI evidence, not authenticated real-API transport evidence.
- Disposable smoke source, browser and watch service were removed/stopped after verification. The initial local implementation was not deployed.

### Development pull request

- Published [m6 PR 110653](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/110653) from `fix/1540300-review-audit-subsections` into `dev`; commit `9330d9e6bf30e84df69bffee768c3efa4b9326bc`.
- Ticket 1540300 (Incident: ITN1003530 M6 E-056283-001: Management Letter Checklist) is linked temporarily at user request. It is not marked resolved; automatic work-item transitions and PR autocomplete are disabled.
- Fresh Azure readback verifies Active, non-draft, mergeStatus `succeeded`, exact source commit, target `refs/heads/dev`, ticket link and seven changed audit files.
- The isolated branch was created from latest `origin/dev`, separate from the dirty Reassessment worktree. On that actual PR source, full tests passed: 2,303 success / 17 skipped; production build and changed-file ESLint passed, and normal commit hooks ran ESLint/Prettier. The different test count reflects the dev base, not the feature worktree.
- PR description includes the uploaded fixture-backed screenshot and verification limits. It excludes deleted-document fetch/filter changes, Reassessment changes and environment files. Original workspace changes/index were preserved; the temporary publishing worktree was removed.
- No merge or deployment.

## Validation

- Focused `m6-functions` Jest suites: 56 tests passed.
- Functions source ESLint passed for the changed production files.
- Angular app and spec TypeScript compilation passed.
- Angular ESLint passed for the changed TypeScript files.
- The local Karma/ChromeHeadless runner aborted during its build phase with exit 134 before executing the focused component spec; the same source and spec passed TypeScript compilation.
- Browser navigation reached the AEFS Review route, but the synthetic monitoring ID remained behind the page loading dialog, so the history click could not be verified against live local data.
- Browser verification confirmed that the APFS Review history button opens `Audit Trail - Audited Project Financial Statements Review`, and the Management Letter Review history button opens `Audit Trail - Management Letter Review` and begins loading its combined audit sources.
- Focused review-processor coverage verifies the three-field allow-list, evidence filename extraction/de-duplication, and suppression of empty rows for excluded-only changes.
- Authenticated local browser verification confirmed `textResponse` displayed as `Response` with value `W. Jacobs-Audit CJSC`, while `apfs-review-response:unqualified` displayed as `Unqualified` and Evidence remained filename-only.

Related: [[M6 Project Workflows]], [[M6 APFS Audit Genie Retry]], [[M6 AEFS Audit Genie Retry]], [[M6 APFS Deferment Workflow Audit Trail]].

## Pull requests

- Functions commit `30d4ef26`, PR [102348](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/102348) into `dev`: persist system-authored Audit Genie review audit records.
- Frontend commit `f7821696`, PR [102349](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/102349) into `dev`: review audit dialogs and narrowed display/mapping behavior.
- Both PRs were active and mergeable when created.
- Incident1540300 frontend [PR110653](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/110653) into `dev`: original commit `9330d9e6b` adds APFS/AEFS `{subSection} Response` / `{subSection} Comment`; commit `411f6cd34` extends the same PR with document visibility and APFS ML warning/resubmission handling.
- Companion backend [PR110744](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/110744), commit `7b80bedd`, into `dev`: full ML Section C replacement/review reopening with canonical-container deletion audit and post-Cosmos cache/audit recovery. Both PRs active/non-draft, autocomplete unset, linked to1540300; no merge/deployment/production cleanup. See [[M6 Incident 1540300 ML Section C Reprocessing]] for verification and scope.
