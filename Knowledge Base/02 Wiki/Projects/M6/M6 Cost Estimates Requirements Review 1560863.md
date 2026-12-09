# M6 Cost Estimates Requirements Review 1560863

Initial review 2026-11-24. Updated 2026-11-25 after Gladys's answer, comment 20346422 version 6. Requirements assessment only; no application changes, PR, deployment, or runtime verification. The latest assessment below supersedes resolved questions in the initial review.

Related: [[M6 Project Workflows]], [[M6 Regional Focal Resolution]], [[M6 Architecture Overview]].

## Sources reviewed

- Parent [1560863](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1560863), description, all 12 acceptance scenarios, and its comment.
- [1561236](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1561236), revision 4: access, task generation, due date, statuses, document metadata and workflow section.
- [1561242](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1561242), revision 8: breadcrumb menu.
- [1561294](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1561294), revision 8: upload/link and submit.
- [1561295](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1561295), revision 6: RF review and submission sidebar.
- [1561316](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1561316), revision 3: return with mandatory comment, editing and resubmission.
- [1561312](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1561312), revision 6: approve with optional comment.
- [1561319](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1561319), revision 3: subsequent upload and versioning.
- All seven child comments: assignment notices, no substantive clarifications.
- All three embedded screenshots inspected: header Return/Approve, submission sidebar/comments, and document table/version.

## Confirmed requirements

Loan/Grant projects only. Assigned primary/alternate FMS uploads files or enters URLs, classifies them into five detailed cost-estimate categories or Others, and submits to the Regional Focal. Page sections are Reference Documents and Links, and Workflow and Submission. Task name is Cost Estimates without a subtask. Due date is the M3 Fact Finding Mission End planned completion date. Review supports return/approve, comments, notifications and audit history. Further uploads are allowed after completion. Parent scenario 12 explicitly keeps Returned status during edits until resubmission; scenario 8 includes direct review-page opening as a review-start trigger, not only notification clicks.

## FMA reuse and limits

`m6/src/app/features/project/project-detail/financial-management-assessment/fma-review-progress/fma-review-progress.component.ts` has the exact proposed workflow table columns: Task Flow, Preparer, Reviewer, Submission Status, Created Date, Last Modified Date. Its template supplies the right-side details/comments panel.

Reuse the presentation pattern, not the full FMA behavior unchanged. FMA includes explicit Accept Review, Decline and Reassign actions; its Approve button is gated by QA Review In-Progress. Its strategy validates assessment fields, risk ratings, verification and uploaded FMA report, and prevents submission in Administration/Active or after approval locks. Cost Estimates instead routes directly to RF review and states locking only at project closure.

Sources: `services/fma-workflow.strategy.ts`, FMA review-progress template, and `m6-reference/workflow/definition/financial-management-assessment.json`.

Current activation is incomplete in inspected source: `project-navigation.config.ts` comments out Cost Estimates; `fm-activity-setup/fm-activity-rules.ts` sets `costEstimates.workflowCode` to null and disables it with an unavailable message; Functions `src/services/fmActivitySetupService.js` maps `costEstimates` to an empty workflow-code list. Full delivery is therefore not merely a page/layout change. No deployed-environment parity claim.

## Initial questions before BA response

1. **Submission unit:** tasks describe submitting uploaded documents together and one Cost Estimates task, but 1561236/1561319 and the parent describe workflow confirmation/versioning per document type. Decide batch approval versus independent type approval. Existing table/sidebar lacks document type, version and submitted-file membership, making independent type reviews ambiguous.
2. **Version lifecycle:** clarify whether return/reupload preserves a version; whether approval increments the next draft; how v3+ works; whether multiple files under one type share a version; and how Others groups unrelated documents. Preserve approved records rather than overwriting them; this is a recommendation, not an agreed rule.
3. **Submitted/approved evidence:** page unlocked until closure must not silently mean submitted files remain replaceable while under review. Parent permits deletion before submission and child permits editing after return. Specify upload/delete/type-change permissions by state. SharePoint editing and arbitrary external URLs also need a defined relationship to approved evidence; a database version label alone does not freeze file contents.
4. **Review-start event:** parent scenario 8 supports notification or direct page opening. All entry points must resolve the same submitted review and persist a reviewer-authorized, one-time transition. Reopening or viewing history must not restart it. Do not inherit FMA's explicit acceptance requirement without a product decision.
5. **Notification contradictions:** parent scenarios 10/11 say FYA for approval/return; child 1561312/1561316 say FYI; 1561295 describes FYA on return. Suggested rule: FYA for returned work requiring action, FYI for completed approval. This remains unapproved.
6. **Assignment/eligibility/lifecycle:** confirm current activity-setup/nomination integration, both primary/alternate visibility, reviewer resolution when RF changes or is absent, existing-project task creation, and exact closure status. Avoid copying FMA's approval-date lock into a close-only feature. Parent scenario 7 requires completed task status, while child 1561312 also describes assignment back to FMS; distinguish completed history ownership from a new actionable task.
7. **Submission validation and dates:** required document categories, minimum evidence, file-versus-URL exclusivity, multiple files per category, missing due-date policy, and URL last-modified metadata are unspecified. Do not invent these from the FMA form.

## Written requirements supersede outdated mockups

The user explicitly confirmed that the mockups are outdated. Follow the written requirements for Submitted for Review / Review in Progress status labels, the six document types, Return/Approve actions, page sections, and the breadcrumb list in 1561242. Screenshot differences and differences from current navigation are not BA blockers; the earlier suggestion to ask whether current breadcrumbs should be preserved is superseded.

## Recommended boundary

A visual mockup can follow FMA's documents/table/sidebar layout and demonstrate preparer, submitted/reviewing, returned and completed states. Functional implementation needs the submission/version/permission decisions above before the UI can represent approval truthfully. No implementation was requested or started in this review.

## BA clarification comment published

At the user's request, posted Markdown comment **20344177** on [story 1560863](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1560863) on 2026-11-24. Azure returned the saved text and rendered headings. Eight numbered question groups cover submission scope, versions, document permissions, review start/actions, notifications, assignment/lifecycle/closure, validation/metadata, and mockup/navigation alignment. Questions 1–3 are explicitly prioritized; proposals are marked unapproved and BA is asked to answer by number/update acceptance criteria. Latest pre-post discussion contained only the original assignment comment, not BA answers. No application changes.

## Workflow trigger clarification

Re-fetched the parent and tasks 1561236/1561294 to answer the trigger question. Parent scenarios 1–3 require task generation and a workflow record when the RF's primary/alternate FMS assignment is saved, initially Not Started. Task 1561294 separates document Save (preparation/In Progress) from Submit for Review → Continue (Submitted for Review and RF notification); parent business rules call this initiation of the document review workflow. Distinguish lifecycle creation at assignment from routing into RF review at explicit confirmed submission. The tickets do not specify the Temporal API/execution boundary or exact existing nomination/application hook. Parent scenario 4 compresses upload/save/submit into one sentence, but the detailed child gives separate actions; do not treat upload Save alone as automatic submission. Parent scenario 8 then starts actual RF review when the assigned RF opens the submitted review. No additional Azure comment posted for this follow-up.

## Clarification comment revised after user feedback

Updated existing Azure comment **20344177** to **version 4**, preserving the user's intervening greeting/BA mention edits from version 3. Removed screenshot/navigation question group 8 and the speculative sidebar-column suggestion; converted group 4 from UI confirmation questions into requirement-based review behavior and trigger notes. Remaining open questions concern business rules, not outdated mockup differences. Azure returned saved version 4 with the requirement note intact.

## Gladys response assessed on 2026-11-25

Source is [story 1560863](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1560863), comment **20346422 version 6**, last modified **2026-11-25T06:34:53.293Z**. The linked upload task 1561294 still contains only its original assignment comment. Re-fetched all eight descriptions and all eight discussions. Written requirements and the latest BA clarification take precedence over outdated screenshots. Task 1561242 revision 9 now asks only to include Cost Estimates.

### Confirmed decisions

- One workflow reviews a submitted batch across document types. At least one document or link is sufficient. All five types are not mandatory.
- Version counters are per document type. A first submission of two types and a later submission of the other three can each have version 1. Subsequent approved cycles continue as versions 2, 3, and onward. Returned replacements retain their version.
- One document per document type in a submission. Further files for the same type are subsequent versions. Others displays a blank version.
- New uploads after completion create a new workflow record while preserving completed history.
- FMS can upload, delete, replace, or change type in In Progress or Returned. Submitted for Review and Review in Progress prohibit those edits. Approved documents cannot be edited/deleted through this lifecycle and can only be superseded.
- SharePoint content may change after approval. Changes appear through Document Last Updated. Approval versioning is workflow-based, not an immutable content snapshot.
- Returned notifications are FYA. Approved notifications are FYI. Both primary and alternate receive notifications. The primary is the task assignee. The alternate accesses All Tasks and can edit where permitted.
- Task creation follows existing FM Activity Setup and team confirmation. Assignment changes transfer active tasks to updated FMS/RF. PCST must assign a missing RF. Existing eligible Loan/Grant projects are included.
- Lock on M3 ADB Milestones > 11 Loan Closed > Actual Completion Date.
- One Cost Estimates row in My Tasks/All Tasks reflects the latest state across multiple workflow records. RF remains the final assignee after approval, but FMS can see the completed task in My Tasks.
- Each record uses an uploaded file or a URL, not both. For external URLs, Gladys proposes the upload date as Document Last Updated.

### Follow-up questions before comment 20356007

1. **Partial approval wording contradicts whole-batch approval.** Gladys answers Yes to approving one type and returning another, but later explicitly says approval is for all uploaded documents and return comments identify individual files. Recommended interpretation is one Approve/Return outcome for the whole batch, without per-file approval states. Confirm that interpretation rather than reopening independent-workflow design.
2. **Membership of a later batch needs an explicit example.** After A v1 and B v1 are approved, upload only A v2. Does the next workflow contain A v2 only, or also the unchanged approved B v1? The answer specifies new workflows and per-type version counters but not whether old approved documents are carried into later reviews. This affects submitted evidence membership and historical attribution. A defensible default is to review only new draft files and leave prior approved versions historical/read-only; it is not yet a BA decision.
3. **Missing prerequisite behavior is still unspecified.** Saying the due milestone should always exist and PCST should assign an RF does not define what happens if actual data lacks either value. Treat this as an exception policy, not a reason to invent a date or reviewer. Draft access versus blocked submission needs a clear error policy before delivery.

### Accepted risk and implementation notes

Mutable SharePoint/external-link content is a consciously accepted limitation in the BA answer. Do not demand immutable snapshots as an unrequested feature. State that an Approved label records the review decision, not a guarantee of unchanged bytes.

One visible task with multiple workflow records is a confirmed requirement, not an open BA question. Preserve old workflow histories instead of overwriting them when projecting the latest state. Initial Not Started upload and post-Completed new-draft transitions need to remain reachable despite the stated edit-state gate.

Some old descriptions remain stale, including FYI return wording in 1561316 and final FMS assignment in 1561312. Consolidate the BA decisions into acceptance criteria for implementation and QA. No follow-up Azure comment was posted during this reassessment.

## Focused follow-up published on 2026-11-25

At the user's request, posted comment **20355585 version 1** on story1560863 and mentioned Gladys Bautista through the verified Azure identity. Three numbered questions address whole-batch approval versus partial wording, new-batch membership using A v2/B v1, and missing-RF/milestone-date behavior. Proposed interpretations are explicitly unconfirmed. Previously resolved rules and accepted SharePoint limitations are not reopened. A separate list-comments readback confirms the saved text, all three headings and Gladys's parsed mention. No application changes.

## Follow-up answer assessed on 2026-11-25

Read Gladys's [story1560863](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1560863) comment **20356007 version 1**, modified **2026-11-25T07:12:43.090Z**. The complete discussion contains five comments; no continuation token. This answer supersedes the partial-approval, batch-membership and missing-date questions above.

- **Whole-batch decision confirmed:** one Approve or Return outcome for the entire submitted batch, with no separate approval status per file.
- **New batch membership confirmed as Option A:** after A v1/B v1 approval, a later upload of A v2 enters a new review by itself. B v1 remains associated with the earlier completed workflow.
- **Missing due date confirmed:** keep the task without a due date and show a warning. Gladys's comment20356007 explicitly says `M6 keep the task without a due date and show a warning`. This warning is required behavior, unlike optional explanatory UI copy. Its exact wording/layout is not prescribed. Do not invent a due date or block the task solely on the missing milestone.
- **RF resolution clarified:** first check the primary regional department in M3 to identify the RF. A region without an assigned RF in FM Module Admin has no RF. Advise M3 to update the primary regional department where needed.

The answer explains RF resolution/data correction but does not explicitly confirm the yes/no behavior for draft saving or Submit for Review while no RF can be resolved. Conservative implementation recommendation, not an approved BA rule: retain draft capability, prevent an unroutable submission, and show which regional department/RF assignment needs correction. This does not reopen the settled batch/version design.

No new Azure comment or application changes. Remaining uncertainty is limited to missing-RF action gating; immutable external-file content remains an accepted limitation.

## Final missing-RF question published

At the user's request, posted **comment20356074 version1** on story1560863 with a Gladys mention. The sole question asks whether unresolved RF should allow draft saving within permitted states but block Submit for Review, identify missing M3 regional department/FM Module Admin RF assignment, and preserve the draft/Returned state without a substitute reviewer. All are stated as proposals awaiting confirmation. A separate Azure readback verifies the saved question and parsed Gladys mention. No application changes.

## Final BA confirmation on 2026-11-25

Read Gladys's **comment20357212 version1**, created/modified **2026-11-25T08:30:11.083Z**, directly from the story discussion. It quotes the complete proposal in20356074 and answers: **"Yes, agreeing with the proposed behavior for this."**

Missing-RF behavior is now a confirmed requirement, not an implementation assumption:

- Permit draft uploads/saves within otherwise editable workflow states.
- Block Submit for Review while RF cannot be resolved.
- Identify the missing M3 primary regional department or FM Module Admin regional RF assignment in the message.
- Preserve the current draft/Returned state. Do not mark Submitted for Review or assign a substitute reviewer.

All clarification questions raised in this assessment are answered. This closes the earlier missing-RF uncertainty without changing any other confirmed rule. The accepted limitation remains that SharePoint/external-link content can change after approval. No new Azure comment or application changes.

## Implementation plan proposed

At the user's request, prepared workspace `tasks/1560863/plan.md` and `tasks/1560863/todo.md`, without overwriting another task's FA setup plan. The plan proposes reuse of the definition-driven workflow engine, existing agency-document/SharePoint storage and feature strategy conventions. It separates project/task identity, per-batch membership and per-type versions. Nine verified units cover contract, assignment, draft upload, submit, RF review, later cycles, latest-task projection, assignment/date/closure sync and existing-project migration support. All seven child tasks are mapped in the checklist.

Current-source evidence identifies three main integration risks: task list currently projects per workflow instance, the shared reference-documents component is FMA/FA-specific rather than generic, and existing nomination dispatch is deployed Temporal code requiring replay-safe changes. Missing RF/date and latest BA decisions are explicit acceptance criteria. Four proposed per-repo PR labels P1/reference, P2/worker, P3/Functions and P4/frontend are planning labels, not created PRs. Release activation/backfill must wait for all runtime dependencies. Plan review only; no implementation, tests/build/runtime results, PRs or deployment.

## Plan diagrams added

Updated `tasks/1560863/plan.md` with three Mermaid flowcharts: review lifecycle including missing-RF submission block and Return/resubmit, one visible task versus historical batches and per-type versions, and proposed P1–P4 implementation dependencies with integration/review/activation gates. Replaced the duplicate flow bullet list and PR dependency table where the diagram now carries the same information. Real Mermaid11.12.0 parser with a DOM environment successfully parsed all three saved code blocks. Syntax is checked; no browser layout/render or application-runtime claim. Parser dependencies were installed only in the isolated tool environment, not in application packages. No scope or BA-rule changes.

## Initial storage mapping, superseded by ref-doc recommendation below

User asked which containers hold the feature data. Verified FMA persists document metadata in `core/agency-doc` partitioned by projectNumber, worker persists instances/tasks/notifications under the workflow database, definition loads from workflow/definition, and sidebar comments derive from instance.from.comments plus task.trail[].comments. Core writes derive audit container `audit/core-agency-doc`; worker's `audit/workflow-task` writer is gated by environment configuration.

Updated the implementation plan's ownership table with explicit database/container names and file-storage distinction. Proposed Cost Estimates uses these existing containers with a new scoped document type/cycle/version fields, not new Cost Estimates/version/comment/task-summary containers. SharePoint stores binary files. The single visible task is a latest-cycle projection, not destruction/reuse of historical physical task records. Storage additions remain a proposal, not an implemented migration.

## Storage recommendation revised to ref-doc

User questioned ref-doc versus agency-doc. Current-source comparison favors **core/ref-doc** because Cost Estimates belongs to project + review batch, not an agency assessment. Shared RefDocService already persists projectNumber/type/itemId and RefDocComponent supports document-type allowlists, folder mapping and edit/delete predicates. Existing PAP supporting documents use ref-doc.itemId for their owning record; propose the Cost Estimates workflow instance ID as itemId and type=cost-estimates. Keep authoritative submitted membership in workflow/instance. Add server-managed version metadata; do not add a duplicate document.workflowInstanceId field.

Evidence: `m6/src/app/shared/components/ref-doc/ref-doc.service.ts:12-28,44-55,86-100`; `ref-doc.component.ts:45-57`; `m6-reference/master/entity/agency-doc.json` names the entity Agency Document; FMA saveAgencyDoc persists agencyIds and project agency-responsibility consumers read FMA/FA agency-doc selections. Ref-doc is already used by FM readiness and PAP evidence, not only APFS. The Written category Detailed Cost Estimates by Executing and Implementing Agency describes document presentation, not a requirement to associate agencyIds with the document record.

This revises the earlier FMA-based agency-doc proposal. Both containers can technically store records; no confirmed historic ADR declares exclusive ownership. Current git log shows maintenance/agency/audit changes but does not establish an original architectural mandate. This is an engineering recommendation pending plan approval, not a BA database decision.

Neither container supplies Cost Estimates versioning or permission guards automatically. Shared RefDocData.type currently excludes cost-estimates, addRefDoc explicitly selects payload fields, the UI lacks a version column, ref-doc agency-id has required metadata with create enforcement disabled, and the audit renderer has FM-readiness/PAP-specific behavior. Plan must scope any rule/UI/type/audit changes, avoid fake agency/monitoring/date data, and enforce primary/alternate/RF guards at the backend despite generic ref-doc permissions. Audit metadata moves to audit/core-ref-doc; binary files stay on SharePoint. Plan/checklist updated; no production records, application code or migrations changed.

## Concrete initial trigger corrected

The earlier phrase saved/confirmed assignment was too broad. Current UI's Required applicability dialog explicitly says it saves configuration without starting a workflow/task; FmActivityWorkflowService.apply returns immediately for required=true. The actual existing post-nomination hook is RF's **Nominate → Continue** on FM Team Member and Activity Confirmation: the service sends action=complete to the nomination task with primary/alternate IDs, then the worker waits for lastInstance.completed and dispatches required activity children.

Sources: `fm-activity-setup/fm-applicability-dialog.component.html:12-13`, `fm-activity-workflow.service.ts:167-170`, `fm-team-nomination/fm-team-nomination.service.ts:633-674,2211-2292`, worker `fm-team-nomination.ts:174-217,230-250`. Cost Estimates is not yet registered in that child dispatch. This is the precise proposed integration point for T2, not a claim that Cost Estimates already starts today. Existing completed nominations with no Cost Estimates lifecycle require the planned controlled T9 path; do not silently convert applicability toggle or every Submit Updates into a new workflow start. Updated plan diagram/checklist and retained ref-doc storage.

## Frontend bootstrap added for already-nominated projects

The user accepts the nomination-completion trigger for new projects and requests automatic frontend initialization for projects that already have FMS assigned. Revised engineering plan keeps both entrypoints. Opening Project Detail after the correct project context is ready calls a server-owned `ensureCostEstimatesWorkflow(projectNumber)` operation, not a direct generic start. This is a proposed implementation contract, not a new BA answer or existing runtime behavior.

The server authorizes the caller and resolves canonical Loan/Grant eligibility, published active primary FMS, applicability and closure. Draft records or `nominated=true` alone are insufficient. Current `fm-team-nomination.service.ts:1196-1201` documents that nomination flags can precede a successful publish. Explicit Not Required must not be overwritten; legacy missing applicability and the exact bootstrap stage/status matrix must be pinned in T1 before activation. Applicability editor permissions are not lifecycle eligibility, so its Processing-only approval rule must not silently exclude valid Administration projects.

Bootstrap means no previous Cost Estimates lifecycle, including Completed/Cancelled/failed records. The current nomination helper at `:682-734` checks only active instances and starts even after lookup failure, so copying it would create unintended cycles. Both frontend and nomination producers need the same stable initial identity and duplicate policy with durable instance protection. Concurrent tabs, timeouts/202, projection delay and failed reads must not turn into timestamp-based restarts. Later cycles remain tied to intentional new uploads. Missing RF permits draft creation but blocks Submit; a missing due date leaves the task undated.

Frontend initialization covers only visited projects. Controlled backfill through the same ensure contract remains the coverage path for eligible projects nobody opens, with dry-run/report and separate cloud approval. Updated `tasks/1560863/plan.md` and checklist T1/T2/T9 plus flow/rollout diagrams. All three Mermaid blocks parsed successfully; no application implementation, runtime behavior test, Azure comment or cloud backfill was performed. Storage remains [[M6 Cost Estimates Requirements Review 1560863|core/ref-doc with batch itemId]].

## Implemented and verified locally, 2026-11-26

This section supersedes the planning-only implementation status above. The user-approved feature is implemented in isolated `m6`, `m6-functions`, `sovops-m6-default` and `m6-reference` worktrees under `.worktrees/cost-estimates-1560863/`. No commit, PR, deployment or cloud backfill was created. The accepted plan, implementation contract, checklist and detailed evidence are in the repository's `tasks/1560863/`.

Storage is **core/ref-doc**, with `type=cost-estimates` and `itemId=cycle instance ID`. Workflow instances freeze submitted document membership; the worker owns per-type versions and serialized whole-batch commands. Approved metadata/history stay unchanged; approved external file content remains mutable as explicitly accepted by BA. Files use the existing SharePoint path, not an agency container or a new document store. Audit uses audit/core-ref-doc and existing workflow task/trail primitives.

Both initial producers are implemented. New projects start after actual **Nominate → Continue** completion. Existing eligible projects initialize automatically when Project Detail has the correct context, through an authorized server-owned ensure. Required configuration alone does not create a lifecycle. Published active FMS is authoritative; draft-only assignments are not. Explicit Not Required wins; absent configuration defaults Required only for eligible Loan/Grant. Supported pairs are Processing/{Processing, Submitted for Approval, Approved} and Administration/{Signed, Active}. Any retained lifecycle, including terminal/deleted history, prevents an automatic restart. Later cycles require intentional new evidence after approval.

Stable initial identity, deterministic successor identity, serialized commands and persisted operation/effect receipts protect concurrent clients and retries. The actual vnext Cosmos emulator rejected nested patch predicates with500; the implemented physical fence uses live pending ownership, fresh root `_etag` and SDK IfMatch/root conditions. Real recovery produced one document/audit/receipt/task effect for the interrupted operation. Update/Delete audit payloads preserve existing JSON Patch semantics, including removal of optional filename fields.

Changing Cost Estimates to Not Required uses the existing FM activity setup interaction. Cancellation requires current RF authorization, a stored false setting, a reason and an open nonterminal lifecycle. Pending cancellation is recoverable after reload even when the project-approval milestone locks normal applicability editing; retry does not rewrite configuration or evidence. Loan Closed Actual Completion Date still prohibits writes. No separate cancellation button was added to the Cost Estimates page.

Real local browser/API/Temporal/Cosmos proofs cover PDF bytes and URL evidence, explicit Submit, Return with mandatory comments, alternate edits/resubmission, whole-batch approval, a version2 successor containing only new evidence, read-only history, assignment/RF/date/closure, missing RF/date, pending initialization/cancellation and concurrent saves/submits. The actual compiled nomination completed and created its first Cost Estimates lifecycle; SDK replay of its96-event recorded local history passed. Two real frontend tabs independently received202 while the worker was stopped, displayed pending without fabricated records, then converged on one initial instance/task after restart and reload.

All four affected package full suites passed; frontend production/development and worker builds passed. Three independent final reviewers found no unresolved issue. A separate verifier compared original and modified frontend sources on one stable dataset over five alternating trials per side. Task phase counts stayed5 requests and isolated shared ref-doc reads stayed3, with no measured failures. This is not a latency or population-scaling claim. Real UI task/filter/history links selected the current cycle before ownership. The actual UI downloaded XLSX through unchanged local `ops-fm-doc`; native ExcelJS checked every cell against the real filtered UI payload.

The verifier found a blank-project GET404 during initial shared-facade context. The central service now activates the context before skipping the empty read, retaining stale-read invalidation. A regression failed before and passed after; final full UI/build and independent real navigation passed. `dueDate` typing now matches existing Unix-seconds-or-null wire data without a runtime conversion.

Activation requires coordinated reference definition/metadata, explicit cache warm/invalidation and API/worker readiness. The operator rejected the shared-private-key/worker-to-Functions design; that route, configuration and reverse dependency are removed. A healthy partial/empty metadata hash did not automatically discover newly seeded metadata. The existing frontend FM environment gate was preserved. Isolated Cosmos proof must disable endpoint discovery: the emulator's advertised shared8081 endpoint otherwise defeats a custom8181 transport. No write to shared services was performed.

Full Functions lint is not green, but file/rule/message comparison found no introduced diagnostic against the original working-tree baseline. Live Microsoft SSO, gateway/APIM authentication, SharePoint/Graph permissions/delivery, external email/SignalR delivery and old deployed nomination/team-update history replay remain release checks. Local Graph and identity resources are explicit external fixtures, never fake Cost Estimates state. Unvisited projects still need separately approved opt-in backfill. Related context is [[M6 FM Team Nomination Published Retry]], [[M6 Temporal Patching Mechanics]] and [[M6 Cosmos Nested Patch Paths]].

## Published dev PRs, 2026-11-26

The user requested dev PRs. All four are active/non-draft, cross-linked and associated with story1560863; actual remote readback confirms successful merge previews and auto-complete off. This supersedes the earlier no-commit/no-PR status, not the deployment limits.

| Repository | Dev PR | Final verified head |
| --- | --- | --- |
| m6-reference | [113060](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/113060) | `05a7288c` |
| sovops-m6-default | [113061](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/113061) | `face25c8` |
| m6-functions | [113062](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/113062) | `3708dd89` |
| m6 | [113063](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113063) | `c43b5efe` |

New dev changes required isolated frontend/API/worker rebases before first push. These retained upstream APFS/AEFS audit context, pre-closing behavior, monitoring-reference guards, notification create-only persistence/read state and CE durable fences. Post-rebase/final audit-fix full suites passed with frontend3,129, Functions3,941 and worker1,442 tests; frontend production and worker TypeScript builds passed. The unchanged reference feature harness has8,209 passing tests. No force-push was used.

Current-dev real API/UI smoke discovered [Task1563165](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1563165). Audit records with URI-escaped document IDs existed in Cosmos but lookup changed their identity by decoding the filter twice. ApiService now URI-encodes the raw filter once; Functions parses the already-decoded HttpRequest query directly. Stored IDs remain unchanged. Three regression cases failed before; all14 audit cases pass afterward. The actual endpoint changed from0 to4 matching events and the actual UI displayed the current evidence URL and Version2, plus retained earlier events. The failing-test commit precedes the fix; both affected PRs link the task.

The actual compiled current-dev notification helper also preserved seen=true and one physical record on retry. Runtime setup used only owned restored fixtures; the driver-only environment was brought up to date and audit reads went through the actual Functions handler. Fresh audit screenshot attempts hit the browser capture timeout, so the frontend PR includes the inspected earlier historical-batch screenshot with an explicit caption, not a claimed fresh audit image.

The final check-mode read reported no PR CI statuses or policy evaluations. Merge preview success is not CI-green/reviewer approval. No PR was merged, auto-completed or deployed; no production backfill or application cloud-data mutation occurred. Owned smoke services/containers were stopped. Detailed evidence remains in repository `tasks/1560863/runtime-contract.md` and `output/cost-estimates-1560863-dev-{prs,runtime-proof}.json`; existing live-provider and deployed-history release gates remain open.

## Operator correction: no worker-to-Functions calls

The operator forbids Temporal worker → m6-functions calls and requests removal of every feature README change across the four dev PRs. Functions remains the browser-facing Temporal client. Worker activities must use their own Cosmos and permitted M3/reference services, never a reverse call or an API/browser authorization snapshot.

The correction removes the private internal endpoint/key and reads current published actors, applicability, closure, due date and focal authority directly in the worker. Producers keep stable identity and duplicate rejection. Nomination ensure can return pending until projection readiness; team sync reports pending after durable Temporal acceptance, releasing its activity slot before the consumer activity runs. API-originated sync retains completion/pending semantics. Completed/deleted history is not restarted.

Independent review exposed canonical focal-fallback discrepancies around deleted country/region references, missing organization identities/records and cyclic hierarchies. Six behavioral regressions failed before live-reference filters, explicit missing-data errors and normalized visited identities were corrected. Transport failures remain errors. Final native Functions3,940 and worker1,498 tests and worker build pass, with final independent correctness approval.

Actual owned project99986-013 ran through real Cosmos/M3/Temporal with no Functions listener, URL or key and zero attempted reverse HTTP calls. One activity slot handled duplicate producers and accepted-pending sync without deadlock. Persisted actors/date changed; stale actors were denied; review/approval, successor version2, closure denial and applicability cancellation retained history/evidence. Actual public Functions→Temporal requests on99986-012 passed401/404/200/403, actor-spoof rejection and one-lifecycle persistence.

All four PR README blobs now match dev byte-for-byte. PR descriptions and [correction1563393](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1563393) associations are verified on the heads above. Root `tasks/1560863/runtime-contract.md` and `output/cost-estimates-1560863-boundary-{proof,api-proof,prs,archive}.json` retain evidence and1,961 records/five real histories before owned-resource shutdown. No merge/deploy/backfill or live-provider certification. The earlier browser screenshot remains explicitly historical.

## What syncProjects synchronizes

`m6-functions/src/services/costEstimatesService.js:227` defines a Cost Estimates-only bulk helper, not a general project-data sync or a workflow bootstrap. It deduplicates nonempty project numbers, selects projects with an incomplete CE instance and calls `syncProject` sequentially. The single-project helper rechecks the latest lifecycle, skips absent/deleted/terminal history and sends trusted `sync-context` through Temporal `costEstimatesCommand`.

The worker rereads live authority and updates only `fmTeamMemberId`, `fmTeamMemberAlternateIds`, `regionalFocalId` and `dueDate` in the instance/current task. During Submitted for Review or Review in Progress, recipient is the current RF; otherwise it is the current primary FMS. Completed task/batch history and evidence/version membership are not rewritten. No new lifecycle is created.

The two bulk callers are in `cacheService.js:1229,1516`, after region-specific focal refresh and ordinary focal-cache chunk persistence. Existing `updateReference.js:220` invokes the former after Regional Focal settings changes; existing `timerSyncM3Data.js:53` registers the focal cache job. This adds a CE synchronization hook, not a new cron. Direction is Functions → Temporal → worker → Cosmos, never the forbidden reverse callback. Other one-project hooks use `syncProject` directly.

Unlike the worker-side nomination producer's accepted-pending result, Functions `syncProject` waits for the update result. A pending timeout becomes503 for its caller; bulk synchronization stops and propagates that failure. Source inspection and retained real sync proof establish this explanation; no new tests, runtime or product edits were performed.

## Host preview left running

The operator requested a live local preview. `http://localhost:4283/projects/99986-014/cost-estimation?proofActor=primary` opens an editable batch2/version2 with Completed batch1 history. `http://localhost:4283/projects/99986-015/cost-estimation?proofActor=regionalFocal` opens the real Review in Progress task with Return/Approve controls. Browser Save, Submit and RF-open were exercised against actual local Functions/Temporal/Cosmos and persisted reads confirmed the states.

All listeners are loopback. Persistent services are `ce-preview-ui`, `ce-preview-api`, `ce-preview-worker`, `ce-preview-boundaries`, `ce-preview-cosmos`, `ce-preview-redis`, `ce-preview-temporal`; Temporal UI is `http://localhost:8243`. They are intentionally left running for user review. New preview business records were created through the real workflow, without importing archived stale run IDs. Auth/directory/M3/Graph data are explicit local fixtures. Actual app Material icon fonts are restored in isolated preview HTML only. No cloud deployment or application-data writes. Details and evidence remain in `tasks/1560863/runtime-contract.md` and `output/cost-estimates-1560863-preview-proof.json`.

## UI correction request and resolved Figma access blocker

The operator has not tested business acceptance and reports four UI problems: date typography, button variants, missing status badges and workflow sidebar layout. Visual references are Figma file `uWdDPjSseMiSylRXae2jY8`, nodes `34085:519319` and `34101:564844`. Existing runtime proof does not mean these designs are accepted.

Figma MCP was initially unavailable and browser MCP required login. The subsequent authorized MCP session read both requested frames, screenshots and detailed child contexts. Unchanged page/sidebar captures remain under `output/cost-estimates-1560863-ui-before-*.png`. The original access blocker is resolved; local corrections follow.

## Figma UI correction verified locally

The frontend correction reuses common M6 buttons, badge mapping, typography/date helpers and the existing project-workflow sidebar wrapper. Workflow date cells use13px/18px caption typography and date-only values; document dates use14px/20px. CE header Last updated no longer exposes Unix seconds. New Document / Link is an outline button with add icon; action/dialog buttons use32px sizing. Status badges now render in the workflow table and sidebar.

The panel matches the requested432px width and20px padding. Actual RF controls remain permission-driven; comments retain real authors, count and text. Completed batch history stays read-only and current version2 editing returns through View Current Batch. Narrow tables scroll inside the available page width. Native development build and47 existing affected tests pass; desktop/RF/history/dialog/close/414px browser checks are recorded in `output/cost-estimates-1560863-figma-ui-proof.json`.

Re-read [task1561295 revision6](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1561295). Written fields/actions govern behavior; no independent Post comment or reviewer-reassignment feature was added from illustrative mockups. Generic workflow writes remain blocked for CE, and comments through existing Submit/Return/Approve commands are unchanged.

The corrected preview remains at localhost4283 under persistent `ce-preview-ui-figma-final`. API, worker, README and existing PR heads are unchanged; UI changes are local and uncommitted. This is verified presentation behavior, not business acceptance, live-provider certification or whole-screen pixel identity with Figma's sample data.

## Additional dialog and notification designs

All nine additional Figma nodes were read through MCP. The operator excluded the agency dropdown `34080:516492`; no document-agency relation was added. The other eight nodes now use existing M6 dialog, field, button, and notification components.

Add Document / Link uses the800px dialog. Submit, Approve, and Return use512px dialogs with40px common footer buttons. Submit has no comment field. Approve comments stay optional. Return comments stay required, including whitespace rejection. All six document types and Others remain available. This supersedes the earlier dialog-button sizing only.

CE notification rendering now selects the sender avatar for Task Assigned, the document icon for Submitted, and the cancel icon for Returned. The definition currently supplies a generic `draft` icon for every event, so CE presentation must select these variants before that fallback. Returned notifications omit the generic status badge to match the requested design. Stored notification fields and workflow status badges are unchanged.

The shared notification popup has a close button and responsive width. Existing categories, Unread, Mark all as read, and handlers remain. Native browser checks cover all eight requested designs and414px overlays. Final development build and91 affected tests pass. Evidence is `output/cost-estimates-1560863-nine-ui-proof.json` with screenshots beside it.

Actual local Submit and Return commands changed99986-014 batch2 to Returned and editable. Its Completed batch1 history remains. Project99986-015 stays Review in Progress. The persistent UI service is now `ce-preview-ui-figma-complete` on localhost4283. API source, worker source, README, and PR heads are unchanged. This correction remains local and uncommitted. Identity, M3, and Graph are local fixtures; this is not business acceptance or whole-screen pixel identity with Figma's sample text and actors.


## Document list actions and labels

The operator removed the Edit icon and requested direct deletion without confirmation. The frontend now passes the selected document directly to the existing guarded delete command. Confirmation markup and temporary selection state are removed. Errors and pending results still use existing handling.

Document Link now displays a filename, not the URL. Stored names take precedence; the existing shared filename resolver handles URL and SharePoint names. URLs without a recoverable name show `Document`. Destination URLs and stored metadata are unchanged.

Development build and 57 focused tests pass. Browser proof created and directly deleted an owned temporary Others document, confirmed no dialog, reloaded the persisted result, and checked read-only approved history. The original version2 document remains. Evidence is `output/cost-estimates-1560863-document-actions-proof.json`. The preview, README-free scope, provider limitations, and uncommitted status remain unchanged.


## Cost Estimates branches on the host

The four ordinary host directories now check out `feat/cost-estimates-1560863-ui`, `feat/cost-estimates-1560863-api`, `feat/cost-estimates-1560863-worker`, and `feat/cost-estimates-1560863-reference` respectively. Existing API untracked files were preserved. Branches and PR heads did not advance.

The old Cost Estimates worktree directory had already been deleted. Recovered the latest UI changes from retained dev-server source maps and exact session snapshots. All20 frontend paths remain uncommitted on the host, including filename-only links, direct Delete, and no Edit icon. The application environment file was not replaced by the local proof environment.

The recovered preview bootstrap and external fixture receiver now run from `output/cost-estimates-1560863-preview-driver/tools/cost-estimates-proof` against host source. Persistent services `ce-preview-ui-host-verified` and `ce-preview-boundaries-host` retain ports4283 and7184. Existing API, worker, emulators, and business records were preserved.

Host build,100 combined frontend tests, both fixture self-checks, and actual browser checks pass. Evidence is `output/cost-estimates-1560863-host-checkout-proof.json`. No commit, push, README change, live-provider verification, or deployment was performed.


## Real project initialization on localhost4200

The operator's authenticated project `E-043197-013` exposed a persisted financing-code mismatch. Its `ln` value displayed as Loan but failed the Angular, Functions and worker eligibility lists. Those existing lists now accept M3 codes `ln` and `grnt`; no assignment, authorization or lifecycle rule changed.

The actual4200 dev server was restarted because it still served the previous predicate. Its development build also required restoring the existing commented `m3.webAppUrl`. The local M3 API host was preserved. Persistent service `ce-local4200-real-project` now serves the corrected app.

Opening the project as ANB automatically called ensure and created Not Started batch1. Reload preserved one instance and the same Temporal run, without another ensure request. Workflow `E-043197-013:cost-estimates:initial` runs in local `m6-default`, queue `default`. Actual browser and Temporal checks establish initialization, not only unit tests. Focused regressions pass6 frontend,55 Functions and75 worker tests.

Bernard Kera (`UBK`) is the preparer and has an enabled New Document / Link button. Akmal Nartayev (`ANB`) is the reviewer and cannot edit documents in Not Started. The missing Fact Finding Mission End date is a warning, not an initialization blocker. SignalR3000 is unavailable. Submit, Return and Approve were not exercised on this project. No assignment, README or PR change was made.

See [[M6 Cost Estimates Administration Active Trigger]] and `tasks/1560863/runtime-contract.md`. Older output-based preview artifacts have been removed externally; this real-project run does not depend on them.


## Upload radio alignment and task name correction

Requirements [1561236](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1561236), [1561294](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1561294) and1561295 specify `Task Flow - Cost Estimates`, without a Batch1 suffix. The suffix came from the Angular template and is now removed. Internal cycles, instance IDs, document versioning and history are unchanged.

The upload dialog's relatively positioned Material radio indicator had extra top/left offsets. Removing those existing offsets centers the indicator with Upload Document and Enter URL. Figma node `34080:516385` confirms the intended alignment. No global radio styles or form behavior changed.

The development build and real localhost4200 browser checks pass. Both source selections stay aligned, switching modes works, Cancel closes without saving, and the renamed task still opens the same workflow details. The pre-existing document and In Progress state were preserved. No business command or README change was made.


## Workflow sidebar entry and Return overlay behavior

The operator requested consistency with other features. Entering Cost Estimates now leaves Submission Details closed, including URLs with instanceId. The URL still selects the record and preserves the required review-on-entry behavior. Task Flow explicitly opens the sidebar.

Quick Navigation overlap was reproduced without changing business data. Its plain boolean was a nonreactive dependency of a computed. After manual reopening, the computed could say closed while the Material drawer remained open. The hidden-width CSS also lost to the global drawer width rule. Converted that state and its consumers to signals using the existing m6-content-body convention. Disabled navigation is explicitly hidden without unmounting its drawer. No z-index increase was used.

The regression failed before the fix with `Expected true to be false`. The corrected combined navigation/strategy suites pass12 tests, and the development build passes. Actual local UBK resubmission, ANB review entry and ANB Return verified the requested dialog-success path. A transition observer found no visible Quick Navigation overlap while the workflow drawer stayed open.

Project E-043197-013 ends Returned with its two document IDs and version1 values unchanged. The existing business comment remains; the check adds an explicitly labeled Local UI verification comment. Reload keeps the drawer closed. Backend, worker, authorization, assignment and README are unchanged. Broader shared-layout visual regression and Approve remain unverified. See `tasks/1560863/runtime-contract.md`.


## Test document versions on localhost4200

The current read-only check of E-043197-013 shows Returned, with Expenditure Category version1 and Financier version1. No approval or version2 creation was performed for this guide.

1. Open the project as `?user=UBK` and submit the existing documents for review.
2. Open or reload the project as `?user=ANB`, then approve the submission. Confirm Completed.
3. Return to UBK and reload. Choose New Document / Link and the same Expenditure Category document type.
4. Save a document or a real existing file URL. The next workflow cycle starts automatically. The new Expenditure Category document should show version2 immediately after Save, before that cycle is approved.
5. Open the older Completed workflow row to inspect its read-only version1 documents. The new cycle contains its newly saved documents, not automatic copies of earlier evidence.

Use Enter URL to test metadata versioning without uploading another SharePoint file. Upload Document from the local frontend still creates a file on its configured SharePoint site. Reload between role transitions because local SignalR3000 is not running.

Expected rules from `sovops-m6-default/src/services/cost-estimates-service.ts:216–219`: a new version is the highest approved version of that document type plus1. Updating or deleting/readding an unapproved Returned document does not advance past that candidate version. A document type with no approved history starts at1. Others has no version. Names, SharePoint versions and the workflow cycle number do not determine the document version.

The completed-cycle save path is `m6-functions/src/services/costEstimatesService.js:195–205`. This is a source-grounded manual test procedure, not a claim that the version2 path was exercised on this project.


## Remove unrequested approved-batch helper text

Removed the explanatory paragraph beginning `This approved batch is read-only` and its template condition. Workflow locking, next-cycle creation and document versions are unchanged. The development build passes. A fresh authenticated local view of E-043197-013 is Completed, with the completed current instance selected and no notice rendered. No business command was sent.


## All document versions remain visible across Cost Estimates workflows

The latest fresh read of E-043197-013 confirms both the initial workflow and its successor are Completed. Three documents remain stored: Expenditure Category version1 and Financier version1 belong to the initial instance; Expenditure Category version2 belongs to the successor. No old document was deleted.

Before the fix, the frontend bound the table to documentRows(selectedId) and filtered by workflow instance or submitted membership. It now calls documentRows() and displays all retained project documents from the API, regardless of selected workflow or status. Each row retains its stored ID, version and file link. Row actions require the document to belong to the editable, unfinished current instance; displaying an older approved row never makes it editable or deletable.

The former workflow-only visibility was an implementation choice, not the confirmed scope of BA Option A. Comment20356007 answers which documents a later workflow reviews and explicitly excludes whether older files remain visible on the page. The separate display policy is now settled by comment20368726 below.

**Confirmed by BA and implemented.** Gladys's comment20368726 version2, modified2026-11-27T06:30:43.297Z, answers clarification20367837 with **Display 2** for all three questions. Show A v1, B v1 and A v2 during draft/Returned, after Completed and when an older workflow is selected. All versions are accessible through their links in Reference Documents and Links. Do not replace v1 with v2 or narrow this table to a selected review snapshot. This supersedes the earlier latest-per-type proposal. The review membership still contains only new drafts, and approved records remain read-only. No API, worker, storage or review-command change is needed.

**Initial local verification.** Before the fix, the browser showed only Category v2 despite three persisted records; the focused regression failed with `Expected $.length = 1 to equal 3`. After the fix, all25 Cost Estimates logic tests and the development build pass. Actual localhost4200 reviewer and preparer views display Category v1, Financier v1 and Category v2 with their distinct stored links. The historical initial route also displays all three while preserving its two-document review membership and the successor's separate v2-only membership. Completed and historical rows have no delete action. An isolated check of the actual compiled permission method covers current draft ownership, older approved ownership, completion, missing permission and missing current instance without mutating application state. Independent correctness and integrity reviews both pass. No business writes, new document uploads or workflow commands were performed. Subsequent publication details follow.


## Existing frontend PR update on 2026-11-27

Pushed commit `d2dddaf74c12f02146bde0b5b40a5b909393ab95` to the existing [m6 PR113063](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113063), source `feat/cost-estimates-1560863-ui`, target `dev`. The25-file UI update includes Figma alignment, filename-only links, dialog/sidebar/Quick Navigation fixes and BA-confirmed Display 2. No new PR was created. The localhost environment, `.audit` artifacts and local `cost-estimates.utils.ts`/spec financing-code changes remain outside this commit. Companion API/worker financing-code patches were not published by this frontend-only request.

Verified the exact commit in a clean detached worktree without local-only edits: **25 tests passed** (24 Cost Estimates plus1 ContentBody Quick Navigation regression) and development build passed. Removed the temporary verification worktree. This is distinct from the earlier25 Cost Estimates-only tests in the local tree, which included an excluded financing-code case. Updated the PR Markdown description and linked the current real-project screenshot to story1560863 and the PR.

At the initial UI publication, Azure confirmed the exact source head and Active/non-draft state but reported mergeStatus2 conflicts against dev `5e9f21e343f96d190622d7b43f158a2467bea39c`. Active review threads and Azure Pipeline lists for the PR/source refs were empty; no CI-success claim was made. The conflict was resolved in the subsequent merge described below.


## Dev conflict resolution on 2026-11-27

Merged dev `5e9f21e343f96d190622d7b43f158a2467bea39c` into the feature through normal merge commit `d9574a50b03b1cf74cc07ee7ab36adf1e87bd186`, with d2dddaf as first parent. The only content conflict was `project-notification.component.css`. Preserved upstream's shared action layout and header-contained unread dot, retained Cost Estimates-specific typography, and removed the duplicate legacy action override and obsolete dot offsets. Auto-merged notification template and service preserve dev's empty/whitespace destination guard and its regressions. Display 2 and approved-document ownership rules remain unchanged.

Resolved and tested in a detached worktree with the normal staged-file hook, then fast-forwarded the host branch without stashing or overwriting local edits. **Full suite3136 passed /17 skipped**, production build and scoped notification ESLint pass. Production bundle/CSS budget and CommonJS warnings remain. Actual localhost smoke shows all document versions1/1/2 read-only after completion; four Cost Estimates notification cards render with unread dots inside the upstream header layout. No notification was marked read and no workflow/document business command was sent.

Pushed the merge commit to the existing PR113063. Azure readback confirms source d9574a50b, target dev5e9f21e3 and **mergeStatus3, successful merge preview with no conflicts**. PR remains Active/non-draft and has updated full-suite evidence. The PR Pipeline query returned empty, not CI-green. Local environment and financing-code utility edits remain outside the merge; temporary worktree/hook link were removed. No rebase, force-push, PR completion or deployment was performed.


## Isolated production promotion prepared on 2026-12-01

The four dev PRs113060–113063 are now Completed. The user requests production PRs, not deployment. Frontend/API/reference branches `release/cost-estimates-1560863-prd` start at their current `origin/prd` and apply only the merged dev PR's first-parent feature delta. Worker production is **main**, per the prior operator correction in [[m6-worker-production-target]] and pipeline trigger. Its fresh `release/cost-estimates-1560863-main` starts at main726d2288; discarded prd-based b75b3ed is never pushed or merely retargeted. Host checkouts/local files are preserved. No whole-dev merge, README/platform/package change, production mutation, backfill or worker-to-Functions call is introduced.

Production lacks the dev FM Activity Setup module/core write route. The frontend checks published FM team data, then the existing Cost API view's canonical eligibility before ensure. That API already checks stored Not Required, project state, closure and active primary. A failed canonical read never authorizes initialization; no unsupported generic setup GET or missing-container fallback is used. The available production code preserves stored applicability and RF-authorized cancellation, but does **not** supply the absent applicability editor.

**Activation is blocked by [1565623](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1565623).** Verify actual container access, matching definition/document-type master data, upstream production JWT verification, and the complete authorized Required/Not Required write/cancellation/recovery surface before enabling production. Source inspection does not establish deployed Cosmos container availability. This is a release dependency, not a claim that the full Not Required interaction is ready.

Production compatibility fixes preserve SharePoint fail-on-conflict behavior and existing three-argument callers, actual CoreProject finance fields and production nomination identity policies. Persisted M3 `ln`/`grnt` values are recognized consistently. The main-based worker reuses existing actor interpolation, createNotificationOnce/read-state protection and task audits; it does not duplicate discarded-prd adapters. Independent exact-base API, committed frontend/reference and actual-main worker reviews pass. Existing monitoring participant/cleanup/start-stage/history and FA v1/v2 identity behavior are retained.

**Checks:** frontend full2430 passed/24 skipped and production build; committed focused frontend162 passed/2 existing skips; reference full8194 passed; API focused260 passed. Committed API full3621 passed/1 failed/21 skipped retains the Redis readiness timeout reproduced on unchanged prd. The obsolete exact-notification-copy UCSR test was deleted, not repinned; meaningful reference contracts remain. Actual-main worker full1451 passed/7 skipped and TypeScript build pass. The earlier prd-worker qaId mismatch belonged to a discarded artifact, not this main promotion. [1565625](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1565625) records baseline evidence. No CI-green claim; frontend budget/CommonJS warnings remain.

An inherited Cost `sync-context` path updates assignment/date fields without a task-audit event. This exists in dev as well, is separate from evidence/transition auditing, and is tracked in [1565624](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1565624). Do not describe the feature as auditing every task mutation.

All four production PRs are Active/non-draft, cross-linked, associated with1560863 and1563393, with auto-complete off and successful merge previews. Azure readback confirms each exact source head, target and19/46/46/37 changed files. No README, package/environment-setting or platform changes occur in the remote deltas.

| Repository | Production PR | Target | Verified head |
| --- | --- | --- | --- |
| m6-reference | [113622](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/113622) | prd | `e4d27c6486c12976b1135e0c0424e73d33e182a3` |
| m6-functions | [113623](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/113623) | prd | `08d6c9a876de2763f30bfcfd0e1b40915b300660` |
| m6 | [113624](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113624) | prd | `19e4f5ba31e326019ba56167f422ddd9815b39c5` |
| sovops-m6-default | [113629](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/113629) | main | `8266cf5454a0da8c94de666b7dd4a9f44866c5ab` |

The final committed worker8266cf54 executes the real isolated Temporal workflow, initialization/command activities and definition engine through injected audit-failure recovery, concurrent saves, Return/alternate resubmission, live-RF handover with old-RF denial, retained A1/B1/A2, new-only review membership and Not Required cancellation. All three recorded histories replay and the final build passes. Cosmos/Graph/Redis/identity are explicit fixtures, not new live-Cosmos/provider proof. A historical returned-review task remains attributed to its original RF; the final approval task records the replacement RF.

The actual committed API handler rejects unauthenticated and browser actor/header-spoof requests with401 over loopback HTTP, without attempted external HTTP I/O. This is not Azure-host/APIM/JWT-signature certification. Historical real-Cosmos/UI proofs above and the frontend PR screenshot are explicitly historical, not new production SSO/SharePoint/delivery or old-deployed-history certification.

Published story comment20387343 with all four PRs, verification limits and unresolved release gate1565623. The [verification snapshot](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/wit/attachments/a11f66ac-010e-4969-bbc0-554ff294ea4b?fileName=cost-estimates-production-pr-verification-20261201.json) is attached to1560863 and linked from every PR body. Four missing story/correction associations after concurrent creation were repaired sequentially and verified against actual ArtifactLink relations; accepted create arguments alone were insufficient evidence.

No PR merge, deployment, production database mutation or backfill was performed. Temporary runtime drivers were removed from source. Host checkouts and unrelated local changes remain intact.

## REG disabled-upload diagnosis on 2026-12-02

The authenticated [REG project 1005658-000 as MKL](https://reg.m6.sovops.adb.org/projects/1005658-000/cost-estimation?user=MKL) displays Grant, Administration and Active. Actual M3 and canonical `reference/project` responses store `financingInstrument: grnt`. Published primary FMS matches MKL, and `loan-closed.actualCompletionDate` is null. FM Activity Setup returns no row, not an explicit Not Required choice.

Actual `GET /api/cost-estimates/1005658-000` returns HTTP200 with `eligibility: {eligible: false, reason: "Loan/Grant projects only"}`, all permissions false, `currentInstance: null`, and no instances. The actual deployed [bootstrap bundle](https://reg.m6.sovops.adb.org/chunk-YJIG4YZK.js) accepts `loan`, `grant`, `project-grant`, `loan-grant` and `loan/grant`, but excludes M3 `ln` and `grnt`. No Cost ensure POST was observed. The deployed upload guard requires both `permissions.canEdit` and `currentInstance`, which explains the disabled button.

Normalize financing codes consistently in frontend, API and worker eligibility. Do not enable the button directly, rename canonical M3 data, or require FMS re-nomination. Prepared promotion commits in PRs113624/113623/113629 contain alias support, but do not establish REG deployment status. Browser evidence establishes the deployed frontend predicate and API rejection, not the exact backend/worker revisions or post-fix behavior.

Diagnostic comment20392704 was posted on story1560863 without the user's approval. The user then required explicit permission before any ticket writes, including comments, links, fields and attachments. Do not edit or delete that comment without permission either. The later request authorizes code fixes and DEV PRs, not work-item mutations. Sanitized investigation evidence is `local://cost-reg-1005658-mkl-disabled-upload.json`. No application data, upload, workflow trigger or deployment was changed during diagnosis. See [[M6 Workflow State Ownership Proposal]] for the related state-ownership discussion.


## DEV financing-code correction on 2026-12-02

Fresh isolated `origin/dev` snapshots in frontend, Functions and worker all omitted canonical M3 `ln` and `grnt`. Extend each existing Cost financing allowlist by those two codes. Keep normalization, API signatures, ownership, stage/status, actual closure, explicit Not Required, effective published FMS and workflow identity rules unchanged. Shared API classification also corrects the absent FM Activity Setup default. No README, configuration, dependency, schema or workflow-definition changes.

Regression tests fail before the production edits. Frontend reports one failed/five passed with `Expected false to be true`. API reports four failed/52 passed, returning ineligible instead of eligible/created. Worker reports two failed/40 passed with required/eligible false. Test-first commits are frontend20b4e9d, API59cbd59 and worker362928a. After the three one-line edits, frontend25, API68 and worker75 related tests pass. Frontend production and worker TypeScript builds pass; frontend retains existing budget/CommonJS warnings. Independent correctness and comment reviews pass.

Native loopback HTTP through the real API handler/service and built worker initializer accepts both codes. The real workflow engine persists an initialized Not Started instance and task with the published primary. FMS can edit, unrelated commands receive403, repeated ensure returns existing, and missing authentication receives401. TA, unknown finance, explicit Not Required, actual closure, unsupported state, missing primary and conflicting raw TA all remain excluded. External Cosmos/Temporal transport/Graph/Redis/mail/SignalR ports are fixtures, with zero unexpected non-loopback attempts. This is not Azure host middleware, real Temporal scheduling, SSO, provider or deployed-REG proof. No new work-item writes or shared project-data mutations.

Native Chromium smoke executes the actual fixed bootstrap/service, component template, `canAdd`, common-button and document dialog. Both codes initialize from zero instances, enable upload, and open the real dialog with an enabled file input. TA, unrelated actors, explicit Not Required and actual closure remain disabled. Only surrounding page/section/navigation/table/sidebar components and external I/O are fixtures; tables are collapsed and external fonts blocked. This does not prove full-shell layout, backend authority through SSO or real SharePoint upload. Temporary drivers were removed from worktrees and the preview server/tab closed.

Three ready, cross-linked PRs target `dev`, including the worker as explicitly requested. Azure readback at2026-12-02T03:48:48Z confirms Active/non-draft, successful merge previews, auto-complete unset, exact source heads and only the seven expected source/test paths. Test-first commits precede each one-line fix. No new work-item association was requested, and no ticket comments/fields/attachments were written in this fix task. Original dirty host checkouts remain intact.

| Repository | DEV PR | Fix head |
| --- | --- | --- |
| m6 | [113763](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113763) | `46b918413e32922a25039b60fd77e22c41cf1a83` |
| m6-functions | [113762](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/113762) | `4d645ccc15be02daf1cf2aaa10c843fa149c92c9` |
| sovops-m6-default | [113761](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/113761) | `1a14a350dafdd9efee7e798a80ad9e717e41006e` |

Sanitized verification is `local://cost-financing-dev-verification.json`. No merge, deployment, live project/workflow mutation or CI-green claim. REG remains unverified after the fix until the matching frontend/API/worker updates are deployed.


## Authorized DEV and REG deployment triggers on 2026-12-02

The user merged all three DEV PRs and explicitly requested deployments of branch `dev` to DEV and REG. Azure confirms completed PRs and current dev tips equal the merge revisions below. Queued one multi-environment run per repository with `resources.repositories.self.refName: refs/heads/dev` and the exact commit pinned.

| Component | Pipeline | Run | Pinned DEV merge |
| --- | --- | --- | --- |
| Frontend | m6-frontend1636 | [459103](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=459103) | `202bd3d31e8ad3dde6b4a214540c3ddc550f8c59` |
| API | m6-backend1635 | [459102](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=459102) | `39b08776d10390a12d98efd71d9e8d01ef5368b1` |
| Worker | sovops-m6-default2359 | [459104](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_build/results?buildId=459104) | `f0a7d5659d9e4146ed958802143280770821ec93` |

Independent run readback confirms DEV/REG true and all other environment switches false. Frontend/API disable TST/FIX/PRD. Worker explicitly disables SIT/UAT/PRD, whose non-production defaults otherwise include extra environments. No skipped-test overrides, template overrides, pipeline/ACL edits or ticket writes. Frontend/worker preview could not read template repositories, but actual queue and run readback succeeded without auth changes, as described in [[m6-prd-pipeline-dependencies]].

All three runs were in progress without a result at readback, not certified deployed. Sanitized evidence is `local://cost-financing-dev-reg-deployments-20261202.json`. No post-deploy SSO/API/UI smoke or workflow trigger was performed.


## Ensure response identity and pending semantics on 2026-12-02

The user reports `{"outcome":"pending","instanceId":"1005658-000:cost-estimates:initial"}`. This is an API-produced response, not a master-data value. API `cycleIdentity(projectNumber)` in `src/utils/costEstimates.js:51–54` constructs the first-cycle ID as `${projectNumber}:cost-estimates:initial`. A native call to the actual helper produces that exact ID. The API uses it as Temporal workflowId and passes it to the worker as the Cosmos instance ID. Existing lifecycle records reuse their persisted ID. An ID in a pending response does not prove that a Cosmos instance exists or initialization succeeded.

API `ensure()` returns pending immediately for existing history whose `projectionReady()` is false. `startCycle()` also returns pending for Temporal start/update deadline or timeout, a getInstance wait exceeding30000ms, missing/unready Cosmos projection after update, or a duplicate Temporal execution that is no longer RUNNING while its projection remains unready. The last case means pending is not proof that Temporal is still processing. Known Cost400/401/403/404/409/422 update errors are propagated rather than intentionally converted to pending. HTTP handler maps pending to202.

Readiness normally comes from worker `initializeCostEstimates()` creating/recovering real workflow artifacts, then `markCostEstimatesInitialized()` setting workflow/instance.costEstimatesInitialized=true and returning the persisted instance. The workflow getInstance update waits for initialization and propagates its initialization error. `projectionReady()` also handles terminal/completed and legacy history. The user's payload alone does not identify which pending branch executed; no live Temporal history or Cosmos record was read and ensure was not retried.

Read-only deployment follow-up now shows frontend459103, API459102 and worker459104 all completed with pipeline result Succeeded, finishing04:12:07Z,04:05:17Z and04:11:31Z respectively. This is overall pipeline evidence, not proof that this project's workflow initialized or that each runtime/provider behavior is correct. No code, ticket, workflow or project-data mutation was performed for this explanation.


## Recovery after a delayed worker deployment

Deploying the worker later does not by itself require a new execution. A running workflow's queued tasks can be processed once a compatible worker polls the correct namespace/task queue. Distinguish that case from an old worker executing initialization and closing the workflow with failure. The user suspects deployment order; live execution state/history has not established that cause.

Repeating authenticated `POST /api/cost-estimates/1005658-000/ensure` uses the same deterministic ID and is not a restart endpoint. Current API starts with REJECT_DUPLICATE/FAIL policies, uses an existing handle on AlreadyStarted and returns pending for non-running duplicate executions without a ready projection. A partial Cosmos instance also causes an immediate pending return before a new Temporal start. The page Refresh button clears the pending message and performs only a GET load, not ensure.

If no Temporal execution/history and no Cosmos lifecycle record exist, ensure can perform initial creation. If RUNNING, investigate pending initialization/pollers instead of creating another ID. If FAILED or TIMED_OUT due to the resolved initialization defect, controlled Temporal Reset to a point before initializeCostEstimates is a recovery candidate, preserving Workflow ID/history while creating a new run. First inspect the failure, existing artifacts and update history; do not reset completed/cancelled work or blindly reapply mutations. Never delete Cosmos/history, invent an alternate initial ID, relax duplicate policy or mark readiness manually as a shortcut.

Checked installed `temporal workflow reset --help` only. It supports a selected event ID and FirstWorkflowTask, requires a reason and uses the configured namespace/address. No reset/start/retry request or live Temporal/Cosmos read was performed.


The user now confirms the Temporal execution is FAILED. Accept that status without rerunning a confirmation check. Failure details and the point of failure remain unknown. For a failure during initial initializeCostEstimates caused by old worker code, the operator can use Temporal Reset at the first Workflow Task before initialization, provide a recovery reason and confirm a new run under the same Workflow ID. If failure occurred after business actions, inspect history and choose a recovery point rather than blindly replaying the whole initial run or its mutations. Once initialization actually succeeds, ensure should see ready Cosmos history and return existing. No reset was executed by the assistant.


## Encrypted Temporal initialization response diagnosis

The user reports first-page `Cost Estimates initialization could not be confirmed. Unknown encoding: binary/encrypted`. The prefix is frontend project-detail's generic bootstrap error. The sequence illustrates a worker-success case, not a live trace of the project. The Cosmos confirmation branch is proposed, not implemented.

```mermaid
sequenceDiagram
    participant U as Frontend
    participant A as Cost API
    participant T as Temporal
    participant W as Worker
    participant C as Cosmos

    U->>A: POST ensure
    A->>T: Start costEstimates
    T-->>A: Workflow handle
    T->>W: Chạy workflow
    A->>T: Update getInstance
    T->>W: getInstance đợi initialization
    W->>C: Activity tạo instance và task
    W->>C: Set costEstimatesInitialized=true
    C-->>W: Đã persist
    W-->>T: getInstance hoàn tất
    T-->>A: Response binary/encrypted
    A->>A: SDK thiếu codec, decode lỗi

    alt Hiện tại
        Note over A,C: Lỗi throw trước bước đọc lại Cosmos
        A-->>U: HTTP 500 Unknown encoding
    else Hướng sửa đề xuất
        A->>C: Đọc đúng instanceId và readiness
        C-->>A: Record hiện tại
        alt Đã xác nhận sẵn sàng
            A-->>U: HTTP 200 created hoặc existing
        else Chưa có hoặc chưa sẵn sàng
            A-->>U: HTTP 202 pending
        end
    end
```

Native `local://cost-encrypted-initialization-repro.cjs` uses the real installed Temporal Client executeUpdate and real Cost waitForUpdate with a fixture completed/success gRPC outcome. json/plain returns the instance, while binary/encrypted produces `ValueError: Unknown encoding: binary/encrypted`. Network is prohibited, no real cipher/key or live execution is involved. The actual SDK chooses converters by payload metadata and rejects the unsupported encoding. Local checked-in worker registration/entrypoint do not establish the deployed encryption mechanism or key configuration.

Existing startWorkflowV2 handles this exact encoding condition with authoritative Cosmos polling; updateTaskResponseV2 also has an encrypted-result path with persisted-change checks. Cost's waitForUpdate instead only translates known business errors/timeouts and rethrows the codec error. The same Cost wait boundary is used by initial getInstance, document/workflow commands and sync-context, so compatibility work must examine all three.

The safe initialization correction is a narrowly recognized encrypted-result fallback to the exact workflow/instance and its readiness marker; return pending if absent or unready and preserve genuine business/authorization failures. Do not report success from an arbitrary non-empty projection or suppress all exceptions. Command/sync recovery requires operation-specific outcome/persisted-effect confirmation, not a blanket successful view. Do not disable encryption, invent/deploy decoding keys, change platform entrypoints or assume Reset fixes response decoding. Prior Reset advice applies to an independently established failed execution, not this new client decoding error alone.

Investigation artifact is `local://cost-encrypted-initialization-diagnosis.json`. No production-code edit, PR, ticket write, workflow reset/retry/start or shared-data mutation. Live Cosmos readiness/current execution state remains unread.

## Async completion correction

The user rejected waiting for Temporal completion before reading Cosmos and requested SignalR-driven frontend notification. This supersedes the earlier completed-update fallback proposal. A local API-only experiment reproduced twelve failing encrypted-result paths and made focused regressions pass, but was restored before any commit or PR. It is not the accepted implementation.

The selected contract uses durable Temporal signal enqueue for commands and returns HTTP202 with instanceId and operationId without decoding an encrypted update result. Existing core/job stores pending/completed/failed outcomes under partition projectNumber, with immutable project/instance/actor/request identity and retry fingerprint. The worker persists terminal status and Redis before publishing direct Azure SignalR core/job/update metadata. It never calls m6-functions. Initialization uses a deterministic instance-scoped operation ID and publishes readiness only after the Cosmos initialized marker.

SignalR is a refresh hint, not proof of completion or a durable event log. Frontend tracks the exact scoped operation, reads its persisted job, reloads the Cost view on success, retains drafts and shows authoritative errors on failure, and reconciles lost notifications after navigation/reconnect/Refresh. Acceptance does not close a dialog or clear pending. Old workflow update handlers and history argument shapes remain where Temporal replay requires them; new async signal handling must not replay extra activity commands into deployed history.

Implementation contract is local://cost-estimates-async-contract.md. Final local verification passed346 API tests and actual-handler/native-SDK loopback HTTP smoke,102 permanent worker tests plus a real local Temporal execution and five history replays, and98 frontend tests plus development builds. The native API proof reproduces the unsupported encrypted-result decoder control while the new Cost path makes zero update-result waits; fixture IO keeps external providers untouched.

Actual browser proof exercised pending initialization, document failure with retained URL, a separately correlated retry, ignored foreign-project notification, missed-event recovery through Refresh inside both real Document and Return dialogs, and real sibling FM cancellation after Cost component teardown. SignalR delivery/storage/provider IO is fixture-controlled; unrelated metadata/navigation/table/sidebar children are shallow. This does not certify SSO, cloud gateways or deployed providers.

Independent API, worker, frontend protocol and frontend consumer source reviews passed. Configured lint-staged checks ran without bypass; worker retains16 advisory Temporal warnings. Ready cross-linked DEV PRs created on2026-12-03 are API[113951](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/113951), worker[113952](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/113952) `5b5f9c3`, frontend[113953](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113953) `0deb7a2`. The API initially conflicted with new dev; normal merge `7071c4c` preserves both reserved-receipt403 and upstream conditional-ETag412 behavior. Its post-merge376 tests and actual-handler/native-SDK HTTP smoke passed. Remote readback confirms all three Active/non-draft targeting dev, successful merge previews, null autocomplete and zero associated work items; final API feature scope remains23files with no README/platform/config/proof changes. Independent API review predates the minimal conflict resolution; tests and smoke cover that merge.

Rollout dependency is worker, API, frontend; no deployment was performed. Existing failed executions need separately authorized operator recovery; this patch does not reset/retry/start live workflows or repair old failed receipts. No ticket mutation/linkage or provider-data mutation was performed during this async implementation task. This task-scoped statement does not erase an earlier unauthorized ticket comment in the conversation. Trail audit used an independent same-family reviewer, not cross-family certification; retrospective/rounded timestamp limitations are recorded append-only in `.audit/dev-cost-codec-20261202/decisions.tsv`.


## Authorized async DEV and REG rollout

On2026-12-03 the user explicitly authorized deploying all three merged dev branches to DEV and REG. Azure reports the async PRs Completed; pinned dev heads are worker `902a1ee0657e9e800ba1a18c1005c04c6021b71c`, API `ab6262e546a43cf9294752e3d63f39dfe5339d5c`, frontend `248217009757f0e032e35c8633555a11c72afde1`. Worker pipeline2359 run[459938](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_build/results?buildId=459938) was queued first with persisted self refs/heads/dev and the exact worker SHA. DEV/REG are true; SIT/UAT/PRD are explicitly false, overriding unsafe wider worker defaults. Worker completion is pending; API/frontend are not yet queued to preserve rollout order. This authorization does not permit ticket writes or live workflow resets/retries.

Worker459938 subsequently completed both deploy_to_dev and deploy_to_reg stages successfully; SIT/UAT/PRD were skipped. The aggregate build was partiallySucceeded because Snyk OSS policy validation reported108 high and6 critical dependency findings, with SAST stage succeededWithIssues; code scan reported zero high/critical. Missing DOCKER_FILE_NAME/LANGUAGE deployment-variable warnings also remain. No scan/approval was bypassed and no vulnerability-baseline comparison was performed.

After worker deployment completion, queued API1635 run[459944](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=459944) pinned to `ab6262e546a43cf9294752e3d63f39dfe5339d5c`, then frontend1636 run[459945](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=459945) pinned to `248217009757f0e032e35c8633555a11c72afde1`. Separate persisted GETs confirmed self refs/heads/dev, exact SHAs, DEV/REG true and TST/FIX/PRD false for both. API/frontend were in progress on readback, not confirmed deployed. Evidence is `local://cost-async-dev-reg-deployment.json`; no ticket write or live workflow recovery was performed.

## Five reported Cost bugs on2026-12-03

Read bugs1566791,1566794,1566877,1566976,1566985 and every available comment. Initialization also appears after FM nomination; physical PDF upload includes closing after failure, page Retry and a different category/file; submit must validate persisted evidence; deletion concerns the reference row, not irreversible SharePoint byte deletion. No ticket writes/linkage, new deployment or live workflow recovery is authorized by this fix request.

Fresh DEV baselines APIab6262e, UI2482170 and worker902a1ee already contain async PRs113951/113952/113953. Actual-module probes confirmed initialization/start and three signal commands with zero encrypted-result decodes or Update completion requests. Actual Angular classes and SharePoint adapter preserve PDF File bytes through PUT, keep202 pending, retain state after failure, allow Retry/different category, confirm submit/delete only after matching durable receipt plus fresh persisted view, and avoid PUT for external URL. Actual worker source rejects malformed/empty/duplicate/unsupported persisted evidence before mutation. These are fixture-controlled IO proofs, not rendered UI, SSO or provider certification; no duplicate codec patch was justified.

1566976 has a separate reproduced source defect. The Cost-owned definition overrides assignment preview with `Project <code>: Task Assigned`, while actual initialization can legitimately have actor system. The candidate fix resolves canonical RF display name via existing reference:user helper, records display-only initial-assignment context without changing initiatedBy, and interpolates RF/task/project names in the source definition plus worker fixture. A generated-notification regression also preserves recipients, IDs and seen state on retry. A Cost-only12-hour date-format branch produced04:29 PM where other task notices produced16:29; the candidate reuses the shared24-hour format and removes that branch.

Parent observed red worker1failed/43skipped and corrected timestamp1failed/4passed. Green worker103 plus build, API80, reference7 and frontend103 including one temporary rendered timestamp case plus development build passed. The temporary UI case was removed while retaining four existing component tests; final permanent frontend count is102. Actual initialization smoke emitted complete primary/alternate notices while keeping actor system. Source review and authenticated rendering remain open.

One persistent shared REG tab `cost-estimates-bug-verification` was opened for1005855-000/HC7 and paused pending the user's SSO confirmation. No post-login browser actions were performed. Prior API459944 and frontend459945 pipeline timelines now confirm DEV/REG deploy stages succeeded at the source baseline commits, but do not prove the currently served application identity. Existing read-only notification report viewer was reused at http://127.0.0.1:4318; HTTP report/reason filtering passed, live record inspection and visual proof remain unconfirmed. The earlier ambiguous-obligation reason is a source-rule/metadata guard before workflow lookup, not proof that no workflow exists.

Published new ready DEV PRs for the remaining1566976 source fix: worker[113962](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/113962) `747d757`, source reference[113963](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/113963) `0346fa0`, frontend[113964](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113964) `1cdafc0`. Worker regression commit `3800537` precedes its production fix. Both independent source-review slices passed; configured lint-staged completed without bypass. Final committed worker103 and frontend102 tests plus builds passed; reference7/API80 remain green. The initial-assignment source and worker fixture match byte-for-byte. Independent remote audit confirms all three Active/non-draft DEV targets with matching source heads, successful merge previews, no autocomplete and zero associated work items. Their changed scope is3worker/1reference/2UI files, without README/config/platform/proof artifacts. This is not a CI-green or deployment claim.

No new API PR was created because its diff is empty and actual-module probes reproduce the already-corrected behavior. The four encrypted-result bugs remain pending authenticated REG acceptance, not closed solely by these source/fixture proofs. New code and reference configuration require coordinated deployment only after fresh authorization; historical notification records are intentionally untouched. The SSO browser gate is still blocked pending explicit user confirmation.

After the user requested PR work-item associations, linked1566976 to notification PRs113962/113963/113964 and linked each of1566791/1566794/1566877/1566985 to the merged async fix PRs113951/113952/113953. This supersedes the earlier empty-association publication snapshot. Readback verified every exact artifact URI and both sides of all15links, including the worker's cross-project repository. All five ticket states remain New and comment counts are unchanged. PR scope descriptions now distinguish authorized links from comments/state transitions. No browser interaction, deployment or workflow recovery was authorized by this correction; SSO acceptance remains blocked. Evidence is `local://cost-bug-pr-workitem-links.json`.

## Authorized notification-fix DEV and REG rollout

The user subsequently authorized deploying current dev to DEV/REG. Preflight confirmed notification PRs113962/113963/113964 are Completed. Pinning the verified merged heads, queued worker2359 run[459970](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_build/results?buildId=459970) `92204a3abd9bd48dd6d05ac4876ed620b6a6e742`, then reference1948 run[459976](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=459976) `0b2567ad00e41aa32714dcc04c24007c3fb4983d`. Worker DEV/REG deploy stages succeeded; aggregate partiallySucceeded reflects Snyk OSS108 high/6 critical findings, not deployment failure. No policy/approval bypass was applied.

Reference DEV/REG stages and both apply-changes jobs succeeded with persisted `plan=false`, `test=true`; all other environment switches were false. Worker name enrichment deployed before the source template consumed it. After both dependencies completed, queued API1635 run[459978](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=459978) unchanged dev `ab6262e546a43cf9294752e3d63f39dfe5339d5c`, and frontend1636 run[459979](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=459979) `2043a9500630411feff70ebb97fa639f17ebe517`.

Final readback confirms all four runs completed and all eight DEV/REG deployment stages succeeded. Reference/API aggregate results are succeeded; worker/frontend are partiallySucceeded because their Snyk stages have policy findings, not because deployment failed. Worker OSS reports108 high/6 critical findings; frontend OSS reports26 high/0 critical, while both code scans report zero high/critical. All excluded environment stages were skipped, with exact dev SHAs and reference plan=false/test=true verified again. Independent same-family scope/trail audits passed while consumers were pending; parent separately confirmed their final timelines and persisted completed runs afterward. Evidence is `local://cost-notice-dev-reg-deployment.json`. These records do not prove authenticated notification behavior. No ticket mutation, historical notification-content backfill or live workflow reset/retry occurred in this rollout; SSO acceptance is still separately blocked.

## Synchronous initialization feasibility assessment

The user asked whether page entry can block with loading until Cost initialization finishes, whether Function logic can move to the workflow, and whether this avoids encrypted Temporal returns. This is an assessment, not approval to implement another transport cutover. Related ownership context is [[M6 Workflow State Ownership Proposal]].

Current source separates acknowledgement from readiness. Functions `costEstimatesService.js:308-376` checks canonical context/history, starts the stable initial Temporal ID with duplicate rejection, then reads the Cosmos projection; pending maps to HTTP202 in `functions/costEstimates.js:11-12`. Worker `workflows/cost-estimates.ts:221-249` already invokes initialization and remains alive until business completion, so awaiting its final result is not awaiting startup. Activity `activities/cost-estimates.ts:261-346` already reloads authoritative eligibility/FMS/RF/due-date context, creates the instance/tasks, and marks `costEstimatesInitialized`; completion is recorded in core/job before SignalR publication in `services/cost-estimates-job.ts:134-195`.

Two distinct shapes are feasible. A blocking page over the existing asynchronous protocol is the smaller recommendation: derive checking/initializing/ready/ineligible/failed from existing projection/receipt state, keep the loading surface while initializing, and only enable the form after a fresh persisted initialized view. Listen to SignalR before enqueue and retain status readback for missed events/reload; failure must not leave an endless spinner. Existing initialized or historical terminal lifecycles must not be restarted. The bootstrap currently returns as soon as ensure yields pending (`cost-estimates-bootstrap.service.ts:85-94`), while the page renders a generic warning banner; the visual gate is the relevant change, not necessarily HTTP transport.

A synchronous HTTP facade can instead wait for a bounded period on persisted readiness, returning200 only when ready and retaining202/status fallback when the request budget is exhausted. It must not await the entire long-running Cost workflow. Waiting through a Temporal Update such as getInstance, a Query or final result still requires a compatible payload converter for encoded results; changing business-logic location or returning a smaller object does not supply that converter. The current Functions Client construction has no dataConverter (`utils/temporal.js:51-54`). Do not disable platform encryption or add worker-to-Functions callbacks to avoid this boundary.

Moving initialization business ownership further toward worker activities is feasible, but it is already substantially there. Keep authenticated actor resolution, HTTP authorization and input validation in Functions; put I/O in activities, not deterministic workflow code. Thin API preflight only where other view/permission callers no longer need it; do not remove server-side permissions or reuse client eligibility as authority. No new container is required by either proposal.

An offline Node probe executed the actual ensure service with fixture-only Cosmos/Temporal boundaries. It returned pending before projection, stayed pending on repeat using one unique execution, and returned existing after persisted initialization, with zero Temporal result/Update reads. This proves the acknowledgement/readiness distinction locally, not real worker latency, live encryption configuration or authenticated rendering. Probe scaffolding was removed. No production code, ticket, PR, deployment or live execution was changed; the existing SSO gate remains blocked.

## SharePoint upload location before task1570153, 2026-12-03

Before task1570153, Cost Estimates had no dedicated SharePoint subfolder. The frontend uploaded to `config.rootFolder/<projectNumber>-<UUID>-<original filename>` in the configured document library. Both checked-in environment files set `rootFolder: ''`. Local development uses `Projects`; the shared helper defaults production-like environments to `Financial Management`, but the build-injected `__sharepoint_list_title__` can override that name. This baseline is superseded by the local implementation below, not evidence that deployed files moved. Related: [[M6 Architecture Overview]].

## Accepted initialization loading UI implementation, 2026-12-03

The user approved the blocking UI over async backend protocol, not synchronous HTTP or a new Temporal getInstance call. Implemented in isolated branch `fix/cost-estimates-initialization-loading`, worktree `.audit/cost-initialization-loading/m6`, based on dev `2043a9500630411feff70ebb97fa639f17ebe517`. After explicit publication authorization, committed as `b8c2dedd44b50cc1faed1e63542c94670cf412e4` and published in [DEV PR114044](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114044). Four production files and two existing logic specs change; Functions, worker, schemas, README and live executions are unchanged.

`CostEstimatesBootstrapService.loading` spans its prerequisite reads, initial GET and ensure, with generation/project/user-fenced cleanup. `CostEstimatesService.initializing` derives from a tracked initialization-operation signal and the existing error state. The actual page uses a Material spinner and Refresh, hides its two sections and blocks actions during initialization, then opens only after existing receipt reconciliation plus persisted initialized-view readback. Failure exits the spinner, exposes the error and retains the recoverable operation fence. Existing15-second status polling, focus/reload restoration and SignalR identity validation remain unchanged; no new request/result decoding path or container was added.

Independent UI review found a ready-history regression: prerequisite-only refresh temporarily hid an already initialized batch. An actual-component DOM smoke reproduced Missing New Document / Link with1failed/3passed. The corrected predicate prioritizes tracked initialization, but bypasses prerequisite-only loading when current persisted history is initialized; the four rendered scenarios then passed. Ready history remains visible and header actions match the visible workflow surface. A second independent state reviewer passed services and race/recovery contracts. Both reviewers used `openai-codex/gpt-6.1-sol`; runtime model selection is unavailable for ordinary task agents, so this is not cross-family certification. No changed comments or suppressions required deletion.

Permanent regression evidence was3failed/54passed before behavior implementation, with Expected false to be true for pending initialization/loading; final scoped Cost suite is77passed. Added logic coverage includes reload without a hint, a held fresh GET before readiness, failed/completed receipts, and stale A prerequisites finishing while B loads. Replaced affected pending-message wording assertions with lifecycle-state assertions. Scoped ESLint/Prettier and final Angular development build passed. Temporary smoke exercised real component/template and feature services with fixture-only IO and shell/button ports; it covered delayed readback, failed receipt, actual Retry click and initialized-history refresh, then was removed.

Limits remain explicit. No authenticated application browser actions, real provider/SignalR delivery or production-like timing were certified; the user’s SSO login gate remains blocked. Parent Project Detail behavior before milestone completion remains unchanged, including its existing pre-bootstrap interval. The initial implementation phase did not publish code; subsequent authorized publication is recorded below. No deployment or live workflow recovery occurred. Evidence trail `.audit/cost-initialization-loading/decisions.tsv` records artifact1397 red,1410 ready-history repro,1412 rendered green and1417 final permanent suite. Related architecture is [[M6 Workflow State Ownership Proposal]].

## Authorized initialization-loading DEV pull request

Created [PR114044](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114044), Active and not draft, from `fix/cost-estimates-initialization-loading` into `dev`. Independent remote readback confirms source `b8c2dedd44b50cc1faed1e63542c94670cf412e4`, target `2043a9500630411feff70ebb97fa639f17ebe517` and exactly the intended six modified frontend files. Current dev was unchanged at preflight, so no rebase was needed. Commit hooks were not bypassed. PR description records the local77-test/four-rendered-smoke/build/lint evidence and outstanding SSO/screenshot limits. CI outcomes are not certified. No deployment, live recovery or ticket comments/state changes. Evidence `local://cost-initialization-loading-pr.json`.

## SharePoint upload folder task1570153 clarification

Read [task1570153](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1570153), revision1, and its single Gladys introduction comment. The table defines Processing and Administration roots, feature CostEst-FinPlan, References/Others without a version, and Draft/version/category folders for the five numbered Cost document types. The user specifies the concrete folder spelling `Draft/v1`, overriding the table’s illustrative Version1 label. Stage and version are upload-placement dimensions, not a request to alter workflow stage rules.

Baseline source assigned the version in the worker after physical upload, independently per category from approved history, with null for Others. Existing shared path helpers already mapped Processing/Administration and environment-specific library/project prefixes. The previous same-File upload reuse key omitted category/stage/version, so both placement prediction and retry identity required changes.

The user confirmed per-document versions, not a shared workflow cycle, with no version reset on project-stage change. The physical Outputs folder is `Detailed Cost Estimates by Outputs and-or Components`; the display label stays `and/or`. Preserve the original physical filename and report collisions without overwrite or automatic rename. Scope is new physical uploads only. Keep the configured site/library/root and existing environment/project prefixes; do not migrate old files, alter retained links, change external URLs or move files when status changes.

## SharePoint folder task1570153 local implementation

Implemented on `feat/1570153-cost-sharepoint-folders` in three isolated worktrees under `.audit/cost-sharepoint-1570153/`. Frontend baseline is dev2043a9500630411feff70ebb97fa639f17ebe517, Functions baseline a8c21d31cfa0df45d5c24259eb1f01441f81cdae and worker baseline92204a3abd9bd48dd6d05ac4876ed620b6a6e742. This work does not include or modify initialization-loading PR114044. The implementation phase initially remained unpublished; subsequent user-authorized DEV publication is recorded below. No deployment, ticket comment/state write or live-provider mutation was performed.

Within the existing configured root and environment/project prefix, numbered documents upload to `<Processing|Administration>/CostEst-FinPlan/Draft/vN/<category>/<original filename>`. Others uploads to `<Processing|Administration>/CostEst-FinPlan/References/Others/<original filename>`. DEV retains the shared `projectNumber/Financial Management` prefix. REG and other production-like environments retain their project site/library convention. The six category names live in `core/constants/cost-estimates.ts`; `getCostEstimatesUploadPath` extends the existing shared document-path module.

Before fresh bytes, the frontend refreshes the Cost view, validates the current actor/project/batch/edit permission, and predicts the existing per-document version rule. Same-category replacement retains its saved version; a new category uses its own maximum approved version plus one. API GET adds authoritative `projectStage`. The new physical document input carries transient `uploadContext` with canonical stage and version. Functions strictly parses it; the worker compares it against live project context and its own existing version calculation before this operation's new intent/document/audit/task mutation. A mismatch returns409. Existing pending-intent recovery and completed-operation replay still run first. Context is not persisted in documents, pending-document metadata, audit or task inputs.

`SharePointService.ensureFolderPath` reuses existing folders, creates missing parents only after404, and resolves competing create409 by rereading the folder. Existing files cannot satisfy a folder lookup; authorization and other errors propagate. File segments are encoded once, original names are validated, and upload requests use Graph conflict behavior `fail`. A duplicate filename reports a rename-and-retry error without overwrite, automatic rename or metadata submission. Same-File reuse is scoped by project, actor, batch and full destination, so category/stage/version changes cannot reuse a link from the previous folder.

Observed verification passed. Frontend341 checks cover scoped Cost logic and shared SharePoint/path behavior. Functions122 checks passed across utility/service/HTTP suites. Worker135 checks passed across service/activity/workflow/job suites, including a final rerun after import sorting. Angular development build, worker TypeScript build and scoped ESLint passed. `CostFoldersStorageReview` and `CostFoldersContractReview` independently returned PASS, both on openai-codex/gpt-6.1-sol. This is not cross-family review. No new comments or suppression directives were introduced.

A native loopback HTTP smoke executed the actual frontend Cost and SharePoint services, actual Functions command parser and actual worker Cost persistence service with fixture Graph/Cosmos/workflow/receipt boundaries. Seven scenarios verified original bytes under Processing/v1 despite cycle9, Administration/v3 from approved categoryv2 with hash/percent filenames, unversioned Others, duplicate-name409 preserving bytes/all metadata, category-aware retry reuse, live-stage mismatch409 before new metadata mutation, and DEV prefixes with replacement-version retention. It accepted six metadata commands and retained seven physical fixture files. The workflow port was a fixture; real definition-engine behavior is covered by the permanent worker suite. Evidence is `local://cost-folder-1570153-smoke.log`, artifacts1440/1439 and `.audit/cost-sharepoint-1570153/decisions.tsv`.

Limits are explicit. No authenticated application browser, live SharePoint/Graph collision behavior, real Cosmos/Temporal/SignalR delivery or production timing was certified. The SSO gate remains blocked. If context changes after bytes upload, metadata is rejected and unreferenced bytes may remain; this change never deletes them automatically. Deploy compatible Functions and worker before the new frontend. DEV publication is recorded below; merge, deployment and live file tests require separate authorization. Related: [[M6 Workflow State Ownership Proposal]] and [[M6 Architecture Overview]].

## Authorized DEV publication for folder task1570153

The user requested DEV PRs after accepting the local implementation report. Fresh origin/dev checks found no base drift, and no matching active PR existed. Precommit deslop found no new comments, suppression directives, unsafe casts or unrelated changes. No live agent held these worktrees. Commit hooks were not bypassed. Only the intended source/spec files were staged; the worker dependency symlink stayed untracked and was not published.

Created three Active, non-draft PRs from `feat/1570153-cost-sharepoint-folders` into `dev`:

- Frontend [PR114103](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114103), commit `0a43aafeb0fc7f5174274ab8928bc6b4c123377f`, exactly12 intended files.
- Functions [PR114101](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/114101), commit `68f55974af7e9f5830d44a35ea566090d7b461f3`, exactly5 intended files.
- Worker [PR114102](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/114102), commit `d064d3dfc7be597653f744835df2744260e8554c`, exactly5 intended files.

Final remote readback verified repository/project identity, exact source SHA, target `refs/heads/dev`, Active/non-draft state, the full intended file set and task1570153 association on every PR. Each description links the two companion PRs and states the compatible API/worker-before-frontend rollout requirement, verification evidence and live-provider limits. No README, dependency symlink, initialization-loading changes or temporary smoke scaffold was included. Evidence `local://cost-folder-1570153-published.json`; the exercised native smoke source remains archived at `local://cost-folder-1570153-smoke.mjs`.

No merge, autocomplete, deployment, ticket comment or ticket state transition was requested or performed. Work-item mutations were limited to the requested PR artifact associations. CI outcomes are not certified. The previous local341/122/135 suites, builds, lint, native smoke and independent reviews remain the verification record; publication did not modify production behavior.

## Legacy preview service failure notice

The supervisor reported `ce-preview-ui-host-verified` exited with code1. Its retained log identifies the temporary proof UI at `localhost:4283`, not the application on4200. Historical build failures report missing `output/cost-estimates-1560863-preview-driver/tools/cost-estimates-proof/tsconfig.json`, missing `main.ts` and an unresolved Bootstrap bundle. Those logs establish unavailable proof inputs, but do not identify the terminal exit trigger or who removed the files.

Native listener inspection with `lsof -nP -iTCP:4283 -iTCP:4200 -sTCP:LISTEN` showed a Node listener on `[::1]:4200` and none on4283. The command exited1 because one requested listener was absent. This confirms listener separation, not authenticated UI health. The obsolete preview was not restarted and its temporary proof inputs were not recreated. No code, PR, ticket or deployment changes were made. The SSO gate remains in effect. Related [[M6 Architecture Overview]].

## Task1570654 local reviewer assessment

Read task1570654 rev6 and Gladys comment20411243v1. The required reviewer is FM Review Manager or reassigned FM QA Reviewer, not Regional Focal. Existing actionable tasks and notifications must follow FMS/manager/QA assignment changes during an ongoing submission. The matrix covers manager Accept/Reassign, QA Accept/Decline, reviewer Approve/Return and resubmission to the retained QA reviewer. Exact source is `local://cost-reviewer-1570654-task.json`; extracted matrix is `local://cost-reviewer-1570654-requirements.txt`.

Actual local source provenance differs across repos. Frontend `cost-estimates` is4950b762d, Functions `cost-estimates` is3c39fae7 and reference `release/prd-26-nov-v1` is4342a092a83ff319e6c120c3e2bd2a3c79b50b9c, all with tracked task changes present. Root worker is still `feat/cost-estimates-1560863-worker` atface25c with unrelated user modifications, which were not changed or stashed. A remote matching-name search did not find a task1570654 worker branch. This does not establish what worker code is deployed to DEV.

The frontend and API include manager/QA identities and `reassign-review`/`decline-review`. The reference definition uses `qaId || fmReviewManagerId`, reassigned QA notifications, decline back to manager, and retained QA on resubmission. The normal review path is Accept to Review in Progress, then Approve to Completed or Return to Returned. Regional Focal remains legitimate for the separate Not Required cancellation path.

Tracked local findings under1570654:

- L01, important local integration mismatch. Root worker `src/activities/cost-estimates.ts:14-23` rejects both new review actions. `src/services/cost-estimates-service.ts:161-172` still authorizes Regional Focal. An actual-module native probe confirmed the API parser accepts Reassign/Decline but worker activity rejects400 before I/O, and API permissions grant the current manager review while worker service rejects403. First align the worker checkout/implementation with the other repos; do not infer that the deployed DEV worker has this defect.
- L02, important ongoing-role routing gap. Root worker `cost-estimates-service.ts:263-280` ignores `fmReviewManagerId` in canonical/difference fields. With only the manager changed, the real service returned `updated=false` and left the old task assignee, reviewer and notification unchanged in memory. Separately, current Functions `updateReference.js:116-136,320-324` starts manager reassignment for only PPRA/FMA/FA, not Cost; its post-save section has no Cost synchronization for a country reviewer edit. Generic worker `fm-review-manager.ts:103-110` is limited to Not Started tasks. Implement Cost-specific synchronization after the authoritative reference save, preserving QA-owned tasks and historical notifications while superseding stale actionable ownership.
- C01, candidate-policy clarification. Shared `WorkflowDialogComponent.getReviewers():103-110` filters self/preparer/exclusions from the global reference user list, not an explicit QA role pool. `app.component.ts:225-242` loads that global list. The actual method accepted a fixture non-QA user after exclusions. Because the task also says reuse Prelim/FMA/FA behavior, confirm whether any eligible staff becomes QA on reassignment or whether the dropdown must use a pre-existing QA group before calling this a definitive defect.
- C02, BA matrix inconsistency. Its QA Accept row says Completed/Approved, but a separate QA Approve row follows. Keep this as an ambiguity; the existing definition's Accept-to-review behavior matches the named predecessor flows. Do not silently turn Accept into Approve or post a BA comment without permission.

The native probe executed current API parser/permissions, root worker activity/service and the actual shared dialog method with fixture ports only. Output is `local://cost-reviewer-1570654-probe.log`; runnable source is archived at `local://cost-reviewer-1570654-check-local.mjs`. No permanent tests, application edits, branch switch, commit, PR, ticket write, deployment or shared DEV-data mutation occurred. Two scouts inspected complementary source slices, but one could not read the requested worker mount and the other used an older worker worktree; parent directly verified root sources and executed the probe rather than treating those reports as independent end-to-end passes.

Local4200 was already listening and returned HTTP200. Initial source-based DEV-host expectations were superseded by the post-login runtime below, which actually called local Functions7071 and local M3 Functions7072. The configured browser initially attached headlessly; the earlier headed CDP endpoint later died. The successful visible session instead used the explicit Google Chrome for Testing executable and a dedicated persistent profile, with the user's SSO login. Reuse that Testing profile rather than reopening an invisible configured browser. Related [[M6 Accept Review Returned QA Gating]] and [[M6 Architecture Overview]].

## Task1570654 authenticated local browser result,2026-12-07

The user confirmed login, then repaired the local M3 host and confirmed it was running. Earlier7072 `/api/merged`404 and7071 Cost404/Regional Focal500 observations were transient setup blockers, not the final test result. After the repair, authenticated Cost GET returned200 at `http://localhost:4200/projects/E-043197-013/cost-estimation`. The actual API was local7071, not deployed DEV Functions. No server restart, checkout, stash or source edit was performed by the assistant.

Exercised the actual UI with the signed-in non-assignee and then the application's supported `?user=UBK` impersonation for FMS Bernard Kera. The non-assignee could not add documents; FMS could open Add Document/Link. Missing required fields disabled Save, complete document type/URL enabled Save, and Cancel left documents unchanged. Both existing Completed submission rows and all three v1/v2 document records remained visible. Opening a Completed historical row showed Submission Details without review actions.

A controlled new-link Save used `https://example.com/cost-estimates-reviewer-1570654` and Detailed Cost Estimates by Expenditure Category. The POST returned202/pending with operation `e8624c39-a26a-43bd-a9d4-c615856c8d90` and new cycle3 instance `E-043197-013:cost-estimates:after:db2fdc817a46f0c7fcf17b54bea3e328`. Refresh proved the new instance was Not Started with empty documents; all three older document records remained, and the test link was not persisted. Its durable core/job receipt still read `status=pending`, `action=save-document`. The UI showed “This action is pending, not confirmed. Refresh to check the persisted batch before retrying.” The actual notification panel showed a new FYA Task Assigned for the FMS at15:11. This test created that new batch and initial notification; it did not submit, approve, delete or modify the existing approved evidence.

L00, reproduced blocking API/worker signal contract mismatch. Functions `src/services/costEstimatesService.js:292-294` sends `costEstimatesCommandRequested`. Actual local worker `src/workflows/cost-estimates.ts:22-25,65-78` registers updates plus `taskReply`, but no handler for that signal. Read-only Temporal CLI history from `localhost:7233`, namespace `m6-default`, confirmed event6 carried that exact signal. The only scheduled activity was event5 `initializeCostEstimates`; no `executeCostEstimatesCommand` activity followed, there were no workflow-task failures, and history ended at completed workflow task event14. Thus202 did not mean Save succeeded. The command was not consumed in the observed execution. Align the running worker's signal/receipt contract with Functions before retrying pending writes; do not inject an update manually to disguise the failed client path.

L03, reviewer context omitted at creation. Current Functions `costEstimatesService.js:338-350` passes FMS, alternates and Regional Focal to `client.workflow.start`, but omits `fmReviewManagerId` even though `canonicalContext` resolves it. The freshly persisted cycle3 `context.inputs` likewise had no manager field, and its table reviewer was a dash. Together with L01/L02, this prevents declaring the local manager/QA rollout complete. Carry the manager identity through initialization and retain QA ownership on the task-specific return/resubmit path.

Manager Accept/Reassign, QA Accept/Decline, Approve/Return/resubmit and ongoing reassignment-notification routing remain unexercised because the first document Save is blocked. Do not count native fixture probes, historical RF approvals or initial FMS notifications as passes for those scenarios. Sanitized evidence is `local://cost-reviewer-1570654-browser-evidence.json`; screenshots were captured from the actual Testing browser. No ticket comments/state changes, application edits, commits, PRs or deployments were made.

## Task1570654 implemented and browser-verified,2026-12-07

This result supersedes the pending scenarios above. The user requested implementation and completion of the blocked checks, without commit, PR, deployment or ticket writes.

The worker now consumes `costEstimatesCommandRequested` with the API's operation ID, persists scoped durable job receipts, and sends SignalR completion hints. The original Save operation `e8624c39-a26a-43bd-a9d4-c615856c8d90` completed in the existing cycle3. Its single test link persisted as version3. No duplicate document or additional cycle was created. The optional resend helper stopped at its guard before sending anything because another signal already existed.

Worker reviewer context now uses the existing country-based FM Review Manager resolver. Initialization resolves the live manager even for an older start payload; Functions also supplies `fmReviewManagerId` in new starts. Review authorization follows `qaId || fmReviewManagerId`, not Regional Focal. Manager Reassign and QA Decline are supported. Return/resubmit keeps QA; Decline clears QA and sends only the definition's manager FYI. Regional Focal cancellation remains separate.

Country reviewer updates now synchronize active Cost workflows after the authoritative reference save. Country selection reuses single-country/REG normalization. Sync updates active task ownership and applicable FYA recipients without rewriting completed task snapshots or FYI history. Country-save success followed by sync failure returns `countrySaved: true`, allowing the same update to retry synchronization. Regression tests cover manager changes, retained QA, FMS/alternate replacement, retry recovery, unrelated countries and completed projects. No shared live country/FMS assignment was changed.

The authenticated UI exposed an additional header bug. The Cost branch in `project-detail.component.html` mapped every non-Submit/non-Return action to “Approve”. It now renders the definition-provided `action.label`. The visible Testing browser verified Accept Review, Reassign and Decline labels. The local SignalR mock was unavailable because its installed dependencies were missing. After `npm ci --ignore-scripts`, port3000 delivered both `notifications` and `core/job/update`; its connection logs now omit query parameters containing access tokens.

Browser execution used the same project E-043197-013 and cycle3:

- FMS Bernard Kera (`UBK`) submitted the saved link to manager Charlette R. Gingosa (`GHI`), confirmed from `reference/country/PNG.reviewer`.
- Manager Accept entered Review in Progress. Manager Return with a comment returned the submission to FMS.
- Manager Reassign required a directory candidate and accepted Sajid Raza (`SKN`). Optional reassignment comment was blank.
- QA Decline was disabled without a comment. After comment submission, ownership returned to Charlette and the manager received “FYI | Cost Estimates Review Declined”.
- Manager reassigned to Sajid again. QA Accept then Return worked with the local SignalR connection active.
- FMS resubmission retained Sajid. QA Accept then Approve with an empty optional comment completed cycle3.
- The FMS notification panel showed the new Returned and Approved FYIs. All three historical v1/v2 documents and both historical Completed rows remained visible.

The actual API's final view confirmed cycle3 `completed: true`, the manager and QA IDs, one version3 document, and the original Save receipt `status: completed`. No further cycles were created. The test project's missing Fact Finding Mission End planned date remains an explicit warning, not a fabricated due date.

Verification passed:148 API tests across four focused suites,144 worker tests across six focused suites, worker TypeScript build, actual Temporal cycle3 replay, and Angular production build. Angular emitted budget and CommonJS warnings. Sanitized evidence is `local://cost-reviewer-1570654-completed-evidence.json`. Screenshots were captured from the real4200 page, not a proof UI.

Live country-wide assignment mutation, email delivery and deployed-environment behavior were not exercised. Shared candidate behavior still matches Prelim/FMA/FA rather than inventing a new QA security group. Accept starts review, consistent with the existing definition and the subsequent Approve action. Related [[M6 Accept Review Returned QA Gating]] and [[M6 Architecture Overview]].

### Independent review fixes

Two independent reviewers identified additional correctness defects. The shared worker `getFmReviewManagerId` trimmed but did not uppercase financing codes. Regression inputs `['phi']` and `['PHI', ' phi ']` returned null and the regional manager instead of the country manager. The resolver now reuses `selectPffmDirectorCountryId`, matching Functions and preserving the existing nomination caller.

The signal handler released its serialized ticket before storing the terminal receipt. A failed Submit A with delayed receipt, followed by Save B and duplicate Submit A, could mutate the batch to Submitted while A permanently reported Failed. The real service fixture regression failed before the fix with expected In Progress but received Submitted for Review. Command execution and terminal receipt persistence now share one serialized ticket. `cost-estimates-command-receipt-serialization-v1` preserves prior-history command ordering.

Final worker verification supersedes the earlier144-test count: nine focused suites,213 tests and TypeScript build pass, including country normalization, delayed receipt and legacy-to-live patch activation regressions plus shared project/nomination/selector callers. The actual completed cycle3 history replays against the patched code. An isolated real Temporal worker on7233 additionally verified delayed failure receipt gating, queued Save, duplicate rejection and replay of newly recorded patch history. Its activity adapters were in-memory and made no Cosmos writes. Source is archived at `local://cost-reviewer-1570654-receipt-smoke.cjs`.

A further independent review found the same race across an upgrade while an unmarked legacy handler still awaited its receipt activity. The parameterized regression switching from `mockPatched=false` to true reproduced Submitted for Review instead of In Progress. New commands now wait for outstanding legacy receipts while holding their serialized ticket; legacy replay keeps its recorded schedule.

Native upgrade verification used an isolated queue, the unmarked legacy workflow fixture, an async-completion receipt activity, old-worker shutdown, and the actual new worker. Save B and duplicate Submit A remained blocked until the old receipt completed. The final batch was In Progress with A Failed/B Completed; combined old/new history replay passed. Source is `local://cost-reviewer-1570654-upgrade-smoke.cjs`. No Cosmos records were written by either isolated Temporal smoke.

Final independent review closed both finding scopes. The country reviewer reported no normalization/routing findings. The receipt security reviewer re-read the final workflow, activity/job guards, parameterized regression and native upgrade fixture, and reported no remaining findings. These are source-review verdicts; the parent executed the recorded builds, tests, browser actions and native Temporal smokes.

## Task1570654 publication to DEV,2026-12-07

The user requested commits to the existing PRs and explicitly approved a new worker companion because no active worker PR covered this task. Separate publication worktrees preserved the dirty root checkouts.

- Frontend [PR114447](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114447) now serves commit `15352a726e8a498ba90175f3dd042a0ccee4f262` on `cost-estimates` into `dev`. The follow-up commit contains only the header's `action.label` fix. The existing PR's other seven changed files remain its original scope.
- API [PR114446](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/114446) now serves `e5fe6c50aafb9cfa7c848d23fe1d50f986de1024` on `cost-estimates` into `dev`. The follow-up commit contains the two API modules and their two regression files. The full existing PR contains ten files.
- New worker [PR114503](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/114503) serves `e0f302ce27c53ce418d7f8139b987cd6945cc102` on `fix/1570654-cost-reviewer-routing` into `dev`. It has exactly22 files, based on `b256e14`, and preserves the merged upload/deletion and authoritative notification-ownership implementations.

The current-dev transplant uses `NOTIFICATION_OWNERSHIP_SQL`, not the older root checkout's candidate query/filter helpers. Generic workflow, notification, FA, SharePoint, environment, README and local mock changes were excluded. The now-unused RF review-warning export and one redundant comment were removed. Reference definition commit `4342a092a83ff319e6c120c3e2bd2a3c79b50b9c` is already contained in reference dev.

Independent publication review found missing Reassigned/Declined mail templates. Real-engine mail regressions reproduced fallback `FYI | Cost Estimates` with an empty comment-only body. Returned/Approved templates also still named Regional Focal, and Returned had an FYA subject despite its FYI definition. The worker commit adds both template pairs, renders the actual manager/QA actor, and aligns Returned with the required FYI category.

The exact publication checkouts passed frontend production build,148 API tests, worker build and252 tests across nine focused suites. Scoped worker lint has0errors/22warnings. Actual cycle3 replay and native pending-receipt old-worker/new-worker smoke passed against the publication worker. Six compiled renderer cases verified role recipients, actual actor, project, subject and batch links with Graph delivery captured, not sent. Independent API/frontend and worker reviews closed without remaining findings.

Remote readback verified all three PRs Active, non-draft, targeting dev, auto-complete off and successful merge previews. All three now have durable task1570654 associations and cross-linked Markdown descriptions. No source-head or PR-merge validation build was observed for the new commits; older branch builds do not certify these heads. No merge, deployment, ticket state/comment change, live shared-country mutation or actual email delivery was performed. Publication evidence is `local://cost-reviewer-1570654-publication.json`.

## DEV merge and deployment audit,2026-12-07T10:14Z

Read-only audit supersedes the publication-time open-PR status. Frontend114447, API114446 and worker114503 are Completed with their exact published source heads. Native fetch and ancestry checks confirm the source commits are contained in each current dev branch. Reference dev contains the required definition.

- Frontend dev is `b5608efb0cb9cc08b01fb3754fc8d5f65779cf70`. Its latest [build462378](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=462378) instead checked out `17620af478a779c8ec2b0d5af1c2618b526d8094`. DEV deploy succeeded at10:07:13Z, but it deployed the earlier revision. Checkout log32 records `git checkout ... origin/17620af...` and `HEAD is now at17620af`. The deployed revision excludes task commits4950b762d and15352a726, eight frontend files in total. This is not only the final header-label line.
- API dev and [build462392](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=462392) both use `4e95ea948aecfef4702a1a447d5535d064dc233d`, the merge of114446. DEV stage `dev` succeeded at10:02:59Z.
- Worker dev and [build462391](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_build/results?buildId=462391) both use `0e0d942887672a357af43c161ae705410dde9a35`, the merge of114503. `deploy_to_dev` succeeded at10:06:08Z.
- Reference dev and [build461976](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=461976) use `4342a092a83ff319e6c120c3e2bd2a3c79b50b9c`. DEV apply succeeded at04:55:31Z.

Latest builds across repository branches showed no later frontend deployment. Frontend and worker aggregate builds are Partially Succeeded because Snyk SAST stages have `succeededWithIssues`; their DEV deployment stages themselves succeeded. API and reference aggregate builds succeeded.

All task code is merged to dev, but deployment is incomplete. Frontend pipeline1636 needs a new run pinned to current dev/b5608ef, preferably DEV-only rather than also redeploying REG. This audit did not start a pipeline, deploy, change source or exercise the authenticated deployed application. Evidence is `local://cost-reviewer-1570654-dev-deployment-audit.json`. Related [[M6 Architecture Overview]].

## Authorized frontend DEV rerun,2026-12-07

After reporting a workflow still appearing assigned to Regional Focal, the user explicitly requested rerunning the pipeline. Fresh dev ancestry still resolves to `b5608efb0cb9cc08b01fb3754fc8d5f65779cf70` and contains the published header/manager changes.

Queued exactly one frontend [run462425](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=462425) of pipeline1636 at10:23:43Z. The accepted run response pins `resources.repositories.self` to that exact dev SHA. Only `deploy_to_dev=true`; TST, REG, FIX and PRD are false. No workflow data, permissions, source or pipeline definitions were changed.

Preview expansion was denied read access to `devops-templates/shared`, and the existing CLI identity could not read that repository either. The normal queue operation was nevertheless accepted by Azure DevOps. This is not a preview-success or deployment-success claim. A finite native watcher is checking this run's pinned revision, environment flags and stage outcomes; evidence is `local://cost-reviewer-1570654-frontend-rerun.json`. No duplicate run was created. The user's workflow-ownership observation has not been retested after deployment.

### Rerun462425 deployment result

Run462425 completed at10:32:59Z. The unit-test job, DEV build and DEV deployment succeeded. DEV stage finished at10:32:58Z; TST, REG, FIX and PRD were skipped. The aggregate result is Partially Succeeded because Snyk SAST completed with issues, not because DEV deployment failed.

Actual DEV build checkout log31 records `git checkout ... origin/b5608efb0cb9cc08b01fb3754fc8d5f65779cf70` and `HEAD is now at b5608ef Merged PR114447`. Run resource readback confirms that same SHA and DEV-only flags. This closes the stale frontend-revision deployment gap recorded above.

No workflow reset or data changes were performed. The user's Regional Focal ownership observation has not been retested on the deployed application; deployment success alone does not prove the observed assignment issue is resolved. Verified outcome is `local://cost-reviewer-1570654-frontend-rerun-result.json`.

## Local frontend service recovery,2026-12-08

The supervised `ce-local4200-real-project` process reported exit143, and no process was listening on4200. Started the existing root frontend using `npm start -- --port 4200 --host 127.0.0.1` as persistent service `ce-local4200-restored-20261208`. Angular completed bundle generation; native HTTP requests to `http://localhost:4200/` and `/main.js` both returned200. No source/config changes, browser/SSO restart, workflow mutation or additional pipeline run occurred. This proves local serving only, not authenticated workflow behavior or deployed DEV ownership.
