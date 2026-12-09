# M6 Incident 1540300 ML Section C Reprocessing

## Request and scope

2026-11-11: investigate only; do not change code, persisted records, workflows or audit data. Project E-056283-001. Reported monitoring `e96dc004-91a4-42e2-92ba-89f5e06681e0` initially used the same Management Letter as `d67a8bf8-4e1e-4ce5-be40-88102e37a75b`. User reports a replacement ML was submitted through additional documents and Audit Genie produced new results, but section C remained incorrect.

Ticket [1540300](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1540300) is the Management Letter Checklist incident. Its description concerns different IAs displaying the same C output. Two screenshots show Flood and River Erosion Management Agency of Assam and Assam Agroforestry Development Board with overlapping observations. A 2026-11-11 comment says the user completed her review and suggested ad hoc deletion of incorrect C records. This is not authorization to delete; the current user explicitly requests investigation only.

## Proven source behavior

Section C uses `core/apfs-ai-review-output`, not `core/apfs-ml-review` (A/B checklist). The ML page loads both containers by the route monitoring ID and displays all returned C rows; it does not select only the latest job.

`m6-functions/src/services/apfsService.js` matches cached `origin/prd` commit `6f12c7aec93d8c90147086eb4caa2338c417a657` for the investigated importer and callback files (`git diff --name-only origin/prd -- ...` returned no differences). This proves local-source provenance, not the deployed Function package version.

- `buildMLAiReviewOutputRecord`, lines 302–373: C row IDs are `{apfsMonitoringId}:management-letter-ai-review-output:{index+1}`.
- `storeMLAuditObservations`, lines 617–714: creates incoming records, queries existing rows for audit comparison, upserts incoming rows, writes audit and caches persisted IDs. It never removes old-only IDs from Cosmos or Redis.
- `importReviewChecklistFromAuditGenie`, lines 743–748: rejects empty/missing `checklistItems` before C import.
- Lines 814–835: checklist uses protected merge, then C is imported from `checklistResponse.auditObservations || []`.
- C replacements do not preserve old manual AI flags/completed/approved state. A/B checklist preservation when `aiGenerated[field] === false` is a separate behavior.
- `management-letter-review.service.ts:275–310` loads C by monitoring ID. The component/template renders returned output rows; no latest-job filtering or row deduplication.

## Executed read-only reproduction

Executed a disposable Node `-e` harness from Eval. It loaded the actual exported `importReviewChecklistFromAuditGenie` via a VM module wrapper. Cosmos upsert/query, Redis, audit and Temporal dependencies were replaced with in-memory boundaries; no live network or data writes occurred. In-memory persistence implemented real upsert semantics instead of replacing arrays.

Observed output:

|Scenario|Expected if reprocessing replaces C|Actual importer result|
|---|---|---|
|Old 3 observations → new 1|new-1|new-1, old-2, old-3|
|Old 2 → new empty observations|empty|old-1, old-2|
|Old 2 → new 2|new-1, new-2|new-1, new-2|

The first case also set the matching old row `completed:true` and `aiGenerated.auditObservations:false`; it was still overwritten. The second named monitoring retained its own rows unchanged. This disproves manual/completed protection as the cause for matching C IDs in this source and demonstrates stale-tail/empty-result retention.

## Confirmed production evidence

The user restored a dedicated production browser session. The investigation then read application-generated, scoped API responses and the actual Management Letter audit dialog, without reading browser credentials or issuing data mutations. This resolves the initial live-evidence blocker.

### File identity and jobs

- Comparison monitoring `d67a8bf8-4e1e-4ce5-be40-88102e37a75b` belongs to agency `18415_1817580` (Flood and River Erosion Management Agency of Assam). Job `46d566ec-4d2f-495f-a02f-5320cf8c9b6d` used `CRBIFRERMPA - FY2026 - ML.pdf`, MD5 `0EfIcnw73GFtbaQC5Q7mww==`, size 3,198,149 bytes. Its section C currently has five rows from that file.
- Target monitoring `e96dc004-91a4-42e2-92ba-89f5e06681e0` belongs to agency `21116_1817580` (Assam Agroforestry Development Board). Original job `91fd45d1-4437-43be-9e80-926d883beaa4` used the same ML filename, MD5 and size. Its section C audit contains five system Create events at `2026-10-28T11:56:56Z`.
- Replacement job `cc4b649f-96ad-4c09-b199-5f4b8460373c` used `ML - AADB_2025_26.pdf`, MD5 `OyWhskeh5mAKhn1JrSYPhw==`, size 491,402 bytes. Job status and ML processing status are completed; this is also the target's current active ML reference document.

### Persisted C state and audit

|Target positional IDs|Content generation|Evidence file|Importer createdDate / updatedDate (UTC)|
|---|---|---|---|
|`:management-letter-ai-review-output:1`|Replacement: “Delay in depositing Income Tax TDS deducted”|ML - AADB_2025_26.pdf|2026-10-29 12:01:14|
|`:management-letter-ai-review-output:2` through `:5`|Original observations retained|CRBIFRERMPA - FY2026 - ML.pdf|2026-10-28 11:56:56|

The target's scoped C audit has ten records. After the five original Create events, the only system Update is for positional row 1 at `2026-10-29T12:01:14Z`; its changes replace observation, recommendations, categorization and evidence with the AADB file. This proves the replacement result reached C persistence: it was not wholly skipped by callback/task/dedup gates.

Remaining reviewer changes occur on 2026-10-30. At `02:04:50Z`, the reviewer cleared row 3's `/auditObservations`; this left the row, recommendation and original-file evidence intact. Row 1 also has category/domain edits. All five current C rows are now `completed:true`, `approved:true`, with `completedAt` `2026-11-06T06:30:12Z`. These later review flags do not explain the earlier stale-tail retention, but they are a material cleanup risk.

The authenticated UI renders a mixed-generation C table: one replacement-file row and four old-file rows. Rows 2, 4 and 5 retain the same old observation values as the comparison monitoring. Row 3's value differs because it was manually cleared later.

**Confirmed incident conclusion:** reprocessing did overwrite the matching first row, but the importer did not remove old positions 2–5. This is the live stale-tail behavior reproduced by the in-memory importer probe. The evidence does not indicate automatic cross-monitoring record identity collision.

### Evidence limits and initial access attempts

The raw archived `ml.json` URLs for both target jobs were present, but unauthenticated APIM downloads returned 401. Their raw bodies were not retrieved. The conclusion above is grounded in accepted persisted output, exact file MD5s and system audit history rather than a claimed raw-payload inspection.

Before user sign-in, direct Cosmos reads were blocked by firewall, Function-key lookup was unauthorized, and existing script credentials were expired/401 with Azure CLI missing application consent. No credentials were printed, refreshed through browser storage, or persisted. No firewall, permissions or CLI account settings were changed. Dedicated browser use was read-only.

## Resolution boundary

The permanent fix is published in frontend [PR110653](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/110653) and backend [PR110744](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/110744), both targeting `dev` and linked to ticket1540300. Production data remains unchanged. For this incident, old-only target IDs are exactly positions2–5 under `e96dc004-91a4-42e2-92ba-89f5e06681e0`; these remain cleanup candidates, not authorization to delete. All are already approved/completed, so preserve an auditable snapshot and obtain separate authorization before an ad hoc correction. Do not touch the other IA or delete by project.

## BA confirmation and approved implementation

The initial proposal preserved user-edited fields and was paused for BA discussion. The user subsequently approved complete C replacement on successful ML re-upload, discarding manual C edits and requiring ML review again; the upload dialog must explain this. Valid empty results clear C, missing/invalid results do not; safe replacement and strict monitoring/ML scope were approved. The user explicitly excludes old-result ordering as impossible under the existing sequential UI workflow, so no additional callback mechanism is included. [[M6 Incident 1540300 BA Clarifications]] retains the historical26scenario matrix and records the final approved direction.

Source constraint verified after the proposal: `management-letter-review.service.ts:864–885` marks the edited output field's `aiGenerated` flag false, but `markManagementLetterReviewCompleted` in `sovops-m6-default/src/activities/apfs.ts:841–871` also marks every existing output AI flag false on completion. Therefore the current flag cannot reliably distinguish a manual edit from approval/completion. Field/subfield protection, stable observation identity, empty-result semantics and review-state changes need an explicit contract before implementation. This is a design constraint, not a different established cause for the original stale-tail incident.

Local implementation: C full-row upserts plus deletion of old-only rows use one Cosmos transactional batch in `/projectNumber`, with envelope/per-operation failure checks. Source queries include projectNumber and apfsMonitoringId. Existing audit history remains; updates/deletions use the canonical full source-container name. Redis C upserts/stale removal publish together through MULTI; monitoring-prefix HSCAN also recovers exact-scope cache-only obsolete rows after post-Cosmos audit/cache failure, retaining their deletion audit on retry. All ML A/B rows, including omitted rows, are reopened by clearing approved/completedAt and setting completed:false; existing manual fields/action plans remain preserved. Additional submission compares stable document.createdDate with pending request.createdAt, with new-ID fallback for local freshly saved rows until server timestamps reload. Retry derives ML inclusion from the latest exact-scope job's persisted input types, not every current ML. Initial ML import remains enabled.

Original dirty-workspace verification: real local Cosmos+Redis smoke proves5old→1new, transaction conflict preserving the complete old snapshot, post-Cosmos cache failure/retry recovery for replacement and validempty, missing result preservation, A/B reopening/manual retention, other IA isolation and canonical-container removal/update audit. An in-memory source mutation inverting old-only selection is detected by the smoke (4rows instead of1); production source files were not mutated. Twenty-one stateful importer regressions plus shared audit/existing importer tests total55passes;48focused Angular tests pass, including reload-before-submit and failed-job input selection. Browser smoke renders the actual upload dialog/template with field/network boundaries isolated: warning visible only for APFS ML, hidden for APFS statement/AEFS/disbursement; no browser errors. UI harness and temporary smoke scripts/config are removed. Final production build passes4.12MB with existing budget/CommonJS warnings; changed-file lint passes. Full frontend in that original workspace reports2,537passed/17skipped/TOTAL SUCCESS, but the process fails to exit and reaches the300second command deadline: that command is not a clean pass. Backend related run there has61passed suites/781passed tests/7skipped with1resetWorkflowTask timeout. Earlier full backend there has243passed suites/2failed/1skipped and2,977passed tests/4failed/18skipped:3fetch-m6-data cases against an already-dirty unrelated script and the resetWorkflowTask timeout. These original-workspace results are distinct from the clean isolated PR-branch results below. Independent reviews' four concrete findings are addressed by scoped cache/deletion-audit recovery, canonical audit container and durable submission/retry selection.

Storage boundary: Cosmos C replacement is atomic; audit, Redis and A/B are separate stores/containers, not a distributed transaction. Post-C audit/cache/checklist failures propagate rather than marking processing completed. SDK100operation/2MB limits abort an oversized replacement, never chunk/truncate into a partial C set.

Related: [[M6 Audit Genie Review Audit Trail]], [[M6 AEFS Reupload With Existing Review Records]], [[M6 APFS AEFS Deleted Document Visibility]].

## Dev publication

- Frontend: updated existing [PR110653](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/110653), source `fix/1540300-review-audit-subsections` into `dev`, new commit `411f6cd348f1bf897947ed1deb38b0955dba91f1`. Its14files include the original subsection audit labels plus deleted-document visibility, ML replacement warning and durable resubmission/retry selection.
- Backend: created [PR110744](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/110744), source `fix/1540300-ml-section-c-reprocessing` into `dev`, commit `7b80bedd3bdcdbc8e0890d4f3b9d47cb0df61c28`,7files. Both PRs link ticket1540300 and each other; frontend includes the audit and actual-dialog ML-warning screenshots with fixture/authentication limits stated.
- Exact isolated PR branches: frontend full suite2,327passed/17skipped, backend248suites passed/1skipped and3,071tests passed/18skipped; both commands exit cleanly. Frontend48focused and backend55focused tests also pass. Production frontend build passes with existing budget/CommonJS warnings. Normal commit hooks pass; no hooks or tests bypassed.
- Azure readback confirms both PRs active, non-draft, conflict-free, target `refs/heads/dev`, exact source commits above, ticket1540300 linked and autocomplete unset. Remote diff verifies exactly14frontend/7backend files; excludes Reassessment, environment, dependency/build configuration and unrelated fetch-script changes. Ticket remains Active; no merge, deployment, automatic work-item transition or production cleanup.
- Publication used isolated APFS-cloned worktrees, then removed both normally without force. Original dirty frontend/backend workspaces, branches and unrelated changes remain untouched.

## PRD pull-request authorization

The user now requests companion frontend/backend PRs into `prd`. Dev PR110653 and110744 are completed; their source branches were deleted after merge. No active PR into `prd` exists in either repository at scope check. The original dev-based commits include unrelated ancestry relative to `prd`, so publication must cherry-pick only frontend `9330d9e6b`/`411f6cd34` and backend `7b80bedd` onto fresh `origin/prd` branches in isolated worktrees. This authorizes PR creation, not merging, auto-complete, deployment, ticket transition or production-data cleanup.

## PRD publication

- Frontend [PR110791](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/110791): source `fix/1540300-review-audit-ml-prd` into `prd`, tip `c58db1e1f60f15f533c8d4720ee565ad6bc294c4`; includes cherry-picks `e5b16420b`/`c58db1e1f` of the two dev commits. Base `84e294fce5a091e73b78d5cbfa8d96f1937805e8`, exactly14files.
- Backend [PR110792](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/110792): source `fix/1540300-ml-section-c-prd` into `prd`, tip `c9cd7b1b147c589186bb5dc16ca1c04997c96145`; cherry-pick of `7b80bedd`. Base `e11293be3c0b787ff3decdb079b79209ee92d4d2`, exactly7files.
- Range-diff confirms unchanged patches with only cherry-pick provenance added. Remote diff and PR readback at2026-11-11T10:04:24Z confirm exact source commits/file sets, `refs/heads/prd`, active/non-draft/conflict-free and autocomplete unset. Both PRs link1540300 and each other. Frontend retains the earlier fixture-backed screenshots, explicitly not new authenticated production proof.
- PRD-branch validation: frontend2,216passed/21skipped with clean exit; production build passes4.11MB with existing bundle/CSS-budget and moment CommonJS warnings. Changed-file lint passes in both repositories. Backend focused importer/audit4suites/55tests pass.
- Backend full suite is NOT green:245suites pass/1fails/1skips;3,003tests pass/1fails/18skip. The sole failure is the5,000ms timeout at `src/utils/internal/resetWorkflowTask.test.js:631`, “keeps completed history if the replacement task does not initialize”. A separate untouched `origin/prd` baseline reproduces that same timeout. PR description records it; no unrelated test was changed, excluded or given a higher timeout.
- Ticket1540300 is now Resolved, with state-change timestamp2026-11-11T10:00:22.38Z, already present before the later ticket-link verification. This task did not transition/reopen it. Both dev PRs are completed; the PRD PRs remain separate review artifacts, not authorization to merge or clean incident data.
- All three isolated PRD/baseline worktrees removed normally without force; original dirty workspaces preserved. No merge, auto-complete, deployment or production-data cleanup executed. Deploy the frontend/backend companion changes together after review/approval.

## Local Section C export from supplied Audit Genie response

- User supplied the replacement ML response and requested a JSON file for their later manual database import, not a database write. Its MD5 `OyWhskeh5mAKhn1JrSYPhw==` and filename match the previously verified target ML.
- Created `output/apfs-section-c-e96dc004-91a4-42e2-92ba-89f5e06681e0.json` in the workspace: JSON array with one `core/apfs-ai-review-output` record, project partition `E-056283-001`, ID `e96dc004-91a4-42e2-92ba-89f5e06681e0:management-letter-ai-review-output:1`.
- Executed the actual pure `buildMLAiReviewOutputRecord` and dependencies read from current source, using local `m6-reference/master` lookup lists/values. No live master/DB lookup or storage/network-bound importer was invoked. The temporary mapper runs in Eval only; no implementation/test file added.
- All observation/recommendation/evidence/justification/comment payloads preserved. Aliases become `fmRiskDomain`, `auditObservations`, `auditRecommendations`, `currentRecurring`, `tag`. Timestamp fields are Unix seconds1794391940 (`2026-11-11T10:12:20Z`), with sortOrder0 and actual builder AI flags, including amount:true because its source object is nonempty despite value:"". No synthetic completed/approved/Cosmos system metadata.
- Reference lookup limitation: input `Internal controls and internal audit` does not match local master name `Internal Controls & Internal Audit`. Current `cleanAndLowercase` removes `&` but does not equate it with “and”; the builder therefore leaves `fmRiskDomain[0].value` as its original label. This is retained to honor current logic, not silently repaired or claimed production-verified. The second domain maps to `control-risk-category:funds-flow-and-treasury-management`; tag stays literal Other because current builder does not map tags to IDs.
- JSON round-trip, actual mapper equality, aliases, IDs/lookups, complete nested evidence/comment preservation, flags and timestamps validated. Zero database writes. Importing/upserting this array alone does not remove old C IDs2–5 or reopen A/B review/update Redis/audit; do not treat the export as authorization or execution of production cleanup.
