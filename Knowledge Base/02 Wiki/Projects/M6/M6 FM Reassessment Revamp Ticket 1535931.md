# M6 FM Reassessment Revamp Ticket 1535931

## Implementation review branch — 2026-12-09

The user authorized the confirmed1535931/1563212/1563397/1563424 scope. All feature code and subsequent fixes are integrated on `feat/1535931-reassessment-updates` in each independent `m6`, `m6-functions` and `m6-reference` repository. Canonical worktrees live under `.worktrees/fm-reassessment-updates-1535931/`. Detached writers are implementation isolation only, not extra review branches. No worker, README, production data, repair/backfill or deployment changes.

- CRA now derives date/status/remarks/navigation from one selected real PAP. UTC due-today is eligible; overdue starts on the following UTC day. Preserve selected-year future/prior-year fallback and actual Planned Completion Date after rescheduling.
- Seven horizontally scrollable CRA columns follow Figma. Incomplete setup links to the real FMAP setup; completed monitoring uses the selected PAP. Accept descriptions remain text; blank actions cannot be updated.
- Reassessment creation reuses existing Setup Details, with Basic-only Save and full-validation Complete Setup. APFS/AEFS Review creation stays unchanged.
- FMAP Active retains Not Complied; authorized overdue Planned Completion Date edits allow cross-year rescheduling without changing FC/FMC/FSMA policy.
- AD-AUDIT-01/02 are implemented for owned Accept-copy soft deletion. Actor/time/agency/category, authoritative before-image, blank New Value and history after refresh are covered, including migrated items without Create history. Eight reverse-sync rules exclude deleted and independent Accept targets without removing original Processing sync.

Verification observed3471 frontend passes, production build,8567 reference passes, and actual Core-over-loopback authorization/version/deletion smoke. Final backend suite4175 passes/18 existing skips; one `patchData.test.js` Invalid Cosmos URL import failure also reproduces on unchanged dev. The authenticated4200 browser proves viewer-disabled editing, enabled Year/Show-All, seven headers, horizontal scrolling and real setup navigation. DEV Functions CORS rejects4201, so use4200. The account lacks project FM-Team edit permission on examined projects; live create/delete/complete and deployed new reference rules remain unverified.

**GEN-BASELINE-01, tracked baseline limitation.** Existing Complete Setup is not a transactional saga; partial generation recovery was not redesigned. A generation-journal experiment was removed after review exposed cross-generation fencing, indirect-write and recovery-UI risks. Shared generator, synchronization and Core are restored exactly to dev. Do not claim journal persistence, legacy repair or retry convergence. Related [[M6 Project Workflows]], [[m6-reassessment-clarifications]], [[m6-reassessment-utc]]. Earlier documentation-only statements below are dated history, superseded by this implementation section.

## Include-today confirmed — Eden20439518v1 — 2026-12-09

Maria Eden Divinaflor answered the remaining date-selection question in comment **20439518 version1**, created2026-12-09T04:15:05.963Z on [1535931](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1535931): “I agree with your proposal. Please include today.” The user also acknowledged the agreement. **This concern is resolved; stop asking Eden to choose include-today versus strictly-before-today.** This decision supersedes the pending statements in the dated history below.

For monitoring-item selection, compare UTC calendar dates and include a Planned Completion Date equal to today. Eligibility for display is separate from overdue classification. Preserve the confirmed end-of-due-day boundary; an outstanding item becomes overdue on the following UTC day. Do not overwrite Complied or Cancelled statuses.

At the user's request, updated the existing question **20433503 to version3** at2026-12-09T04:19:37.387Z with a Quarterly example and the confirmed answer, rather than posting another unanswered question. The example is one mitigation action, “Submit quarterly financial reports”, with Q1–Q4 monitoring items. Hypothetical30-Jun-2026UTC selects Q2 due today, not Q1 due31-Mar. CRA uses Q2's date, status, remarks and monitoring link; an outstanding Q2 is overdue from01-Jul00:00UTC. The example demonstrates that the due-today boundary is not unique to Specific Dates.

Fresh ADO readback verified Eden's answer, the complete updated comment after observed HTML quote escaping, and the Eden Person mention. The task did not change application code or project data, and does not claim implementation is complete. Accept deletion audit-readiness work remains separate.

## Due-today selection follow-up to Eden — comment20433503v1 — 2026-12-08

At the user's request, posted English HTML comment **20433503 version1** on [1535931](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1535931) at2026-12-08T07:43:06.913Z and tagged Maria Eden Divinaflor. The follow-up asks for an explicit answer in the ticket comments to the remaining part of original question7. It does not reopen UTC or the confirmed end-of-day rule for Not Complied.

The hypothetical example assumes08-Dec-2026UTC with reporting year2026, itemA due05-Dec and itemB due08-Dec. Ask whether to select B by including today or A by strictly excluding today. The proposal is B without making it overdue during its due day. Eden is asked to reply “include today” or “strictly before today”, or specify another rule. This proposal is not BA approval.

Fresh readback verified the full saved content, allowing only ADO's observed conversion of curly-quote HTML entities to Unicode, and the Maria Eden Person mention. Before posting, the latest parent reply was20409271, with no newer Eden answer. The preceding four-ticket check also found no newer comments or requirement edits. No code, original comment or project-data change was made.

## Reply to Eden posted — comment20409271v1 — 2026-12-03

At the user's request, posted English HTML comment **20409271 version1** on [1535931](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1535931) at2026-12-03T13:10:11.300Z, answering item6 in Eden20408790. It proposes soft deletion of the Reassessment-owned Accept and Document item, one Delete audit event with actor/time/agency/category and pre-delete Old Value, blank New Value, and retained existing Create/Update history after reload. It excludes the original FMA risk and annual agency/category ratings and explicitly says audit handling must be extended; implementation is not claimed.

Readback verified the complete exact comment text and a Person mention targeting Maria Eden Divinaflor38b97a6f-fe77-6370-a1ea-38ba422a6ac3. The original clarification comment20392636v3 was not edited. No application or project-data change was made. Due-today latest-past eligibility remains the BA clarification.

## Accept and Document deletion and Audit Trail — discussion 2026-12-03

The user considers deletion acceptable in principle and asks how Audit Trail should display it. This is a feasibility discussion, not an instruction to implement or delete live data. Eden's deletion follow-up is a technical enhancement proposal, not a second unanswered BA rule. The outstanding BA clarification is due-today eligibility for latest-past selection.

**Recommendation:** soft-delete the Reassessment-owned `core:control-risk` copy. Do not delete the original FMA risk, annual agency/category ratings, or unrelated FMAP/PAP records. Accept and Document has no FMAP item to cascade into.

Tracked audit-readiness gaps for [[M6 FM Reassessment Revamp Ticket 1535931]]:

- **AD-AUDIT-01 — deletion event rendering.** FMA already translates `/deleted=true` into one `Delete` row with the prior item content as Old Value (`processors/control-risk.processor.ts:83-119`). Reassessment uses its own processor, whose allowed field labels omit `deleted` and whose empty-change guard skips that event (`processors/fm-reassessment/control-risk.processor.ts:26-39,109-119`). Adding a delete button alone would not provide a visible Delete audit row.
- **AD-AUDIT-02 — history discovery after reload.** Reassessment derives Control Risk audit IDs and category lookup context from its active `controlRiskSignal` (`fm-reassessment.service.ts:958-962,1020`). Its source query excludes deleted records (`451-463`). Unlike documents, which deliberately query deleted metadata at968-981, removed risks would lose history discovery on reload. Keep deleted-risk audit identities and agency/category context discoverable within the current project. The shared dialog receives these explicit IDs; its project-number override is for accounting monitoring, not this Reassessment path (`project-detail.component.ts:1754-1775,1790-1797`).

Proposed acceptance criteria, not implemented:

1. One `Delete` event identifies the actor, timestamp, agency and category.
2. Old Value contains the item's pre-delete description, mitigation type and applicable details; New Value is empty. Do not expose a technical `deleted: false → true` field change as the user-facing deletion.
3. Create/Update/Delete history remains available after refresh even though the item disappears from the CRA table.
4. Preserve enough before-delete content for migrated records that might lack Create audit history. Whether such missing history exists in current production data was not checked here.
5. Keep existing edit authorization and do not alter annual risk-rating snapshots.

**Verification:** ran the actual unchanged Reassessment processor and shared base through TypeScript transpilation under workspace Node. With synthetic Create, description Update and `/deleted=true` events, it renders Create and Update with the correct old/new description but omits the deletion. This is an in-memory transformation smoke, not a browser or live-data deletion test. No application source, ADO comment or live record was changed.

## Eden's answers — comment20408790v1 — verified 2026-12-03

Maria Eden Divinaflor replied on [1535931](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1535931) at2026-12-03T10:13:35.983Z in comment **20408790 version1**, responding to all seven questions in20392636v3. Read the complete reply through ADO comments, not a truncated preview. The three related tasks have no new comments.

1. **Latest monitoring item wins.** Display Q2 in the example, not the older overdue Q1. Eden says users should be able to comply Q1 before setting Q2 to Complied and will check the latest item. This does not explicitly request a new hard validation gate blocking Q2.
2. **Missing selected-year PAPs.** Display the latest earlier-year monitoring item only if it is **Not Complied**. Example2026 with no PAP dates in2026 may display an uncomplied2025 item. Specific Dates uses the same selected-year boundary as other frequencies. Eden explicitly agrees to the first-future-item fallback example when selected-year records exist.
3. **Save versus Complete Setup.** Enable Save when mandatory Basic Information fields are filled. Enable Complete Setup when all mandatory Setup Details fields are filled. Preserve the mitigation-type-dependent mandatory requirements in1563212; the reply does not remove them.
4. **Reporting year follows Planned Completion Date.** Cross-year rescheduling is allowed. A planned date moved from2026 to2027 belongs in CRA2027, not annualTargetYear2026.
5. **Other creation sources unchanged.** Keep existing APFS/AEFS Review and other FMAP creation-source behavior. New Reassessment requirements must not be spread globally to those sources.
6. **Blank-action Accept and Document.** Do not allow updating an Accept and Document item whose Mitigation Action is blank. Users can create a new CRA item instead. This is documentation-only. Eden's separate deletion question is a technical enhancement proposal, not another unanswered BA requirement; the user now considers deletion acceptable in principle and asks to assess Audit Trail. No deletion implementation is approved or claimed here. Do not generalize the blank-action update restriction to every Accept and Document item.
7. **End-of-day boundary.** An item is considered Not Complied only after11:59PM of its Planned Completion Date. In the previously confirmed UTC context this is the end of the due day, with the following UTC day treated as overdue. The reply does **not explicitly answer** whether a due-today item is eligible as latest past.

The unanswered BA detail is due-today eligibility for latest-past selection. Accept and Document deletion is a separate technical enhancement discussion with audit-readiness gaps recorded above. No new ADO comment, application change or production mutation was made. Related: [[m6-reassessment-clarifications]], [[m6-reassessment-utc]], [[M6 Project Workflows]].

## Item5 correction — APFS and AEFS Review also create FMAP items — 2026-12-02

The user's follow-up is confirmed by current source. Absence of a standalone FMAP creation route/list button does not mean Reassessment is the only creation source. The earlier item5 closure was too broad.

- **APFS Review** E.6 exposes **+ New Risk Item** (`apfs-review.component.html:275-282`). `onNewRiskItem` at893 opens its own ActionPlanCreationDialogComponent. The dialog defaults new actions to `type=fm-setup:fmap`; Save appends them to E.5's `apfs-review.actionPlans`, not directly to FM Setup.
- **AEFS Review** has the same entrypoint (`aefs-review.component.html:260-267`, `onNewRiskItem` at837), its own dialog and E.5 `aefs-review.actionPlans` persistence.
- The complete-review workflows call `promoteApfsReviewActionPlansToFmSetup` (`workflows/apfs.ts:675-692`) or `promoteAefsReviewActionPlansToFmSetup` (`workflows/aefs.ts:578-593`). Activities upsert non-Accept and Document actions into `core:fm-setup`, then workflows start applicable FMAP Setup workflows. Accept and Document is explicitly excluded from promotion.
- The two dialog validators use separate field prefixes, `apfs-review` and `aefs-review`, while Reassessment creation validates `fm-reassessment`. All these paths use shared category-rating utilities; changes to shared helpers or FM Setup rules still need cross-consumer checks.

**Concern5 answered by Eden in20408790v1:** keep existing behavior in other FMAP creation sources unchanged. APFS/AEFS Review creation exists but is outside the new Reassessment layout/validation scope. Question5 was added in20392636v2 and retained in v3; the earlier Reassessment-only proposal is now confirmed by BA. No application change, live risk creation or review completion has been performed.

## Eleven-item reconciliation and Maria Eden clarification — 2026-12-02

The user reviewed all eleven concerns and submitted seven questions in English HTML comment **20392636 version3** on [1535931](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1535931), with references to1563212/1563397/1563424. Version2 added APFS/AEFS scope5; version3 added the English first-future-item example beneath2 without changing original questions. Readback verified all seven questions and the Maria Eden Person mention. Eden subsequently answered in **20408790v1**; the latest answer section above supersedes earlier pending/proposed statements. Due-today latest-past eligibility remains a BA clarification; deletion is being assessed technically at the user's request.

The example is hypothetical. On01-Jan-2026UTC, with reporting year2026 and quarterly PAP dates01-Mar/01-Jun/01-Sep/01-Dec, select PAP1 because no selected-year date is past. On15-Jul-2026UTC with the same items, select PAP2 as latest past, not upcoming PAP3. CRA date/status/remarks/link use that selected item. A year with no PAPs at all remains question2; the example does not approve earlier-year fallback or settle due-today boundaries. The user reported Eden requested the example; no new Eden comment was visible in the parent-ticket API read.

- **5 corrected after the user's follow-up.** There is no standalone FMAP list creation route, but APFS Review and AEFS Review also create FMAP-type action drafts and promote them at review completion. Do not close cross-entrypoint scope based on project.routes.ts alone. The local browser attempt remained SSO-blocked; the review entrypoints and promotion paths are established from source.
- **8 resolved by the user's clarification.** The first Figma link is the create-risk/action screen opened through the creation button. The second is the latest main Reassessment UI. Withdraw the earlier concern that these two links are conflicting versions of the same screen.
- **9 approved, not implemented here.** Keep the actual External Audit category rather than copying the duplicated Financial Reporting mockup label.
- **10 approved, not implemented here.** For monitoring rows, date, status, remarks and navigation must use one selected PAP. Incomplete Setup navigation remains the separate Setup case.
- **11 approved, not implemented here.** Keep overdue uncomplied monitoring items in Active without unintentionally reactivating Complied/Cancelled.

Item6 was asked with the user's legacy explanation, not an invented target: Accept and Document has no corresponding FMAP item; Risk Description historically remains plain text. BA is asked whether to retain that behavior and which entry point should reopen/edit an existing risk if editing is required. The reviewed native CRA currently renders Risk Description as text and makes Mitigation Action a Setup link only for non-Accept types; the updated ticket specifically describes Mitigation Action navigation for Mitigate/Monitor.

Source inspection has no configured LSP, so component references were checked by repository search. No application code, reference configuration, PR or project data was changed. Only the authorized ADO clarification comment and knowledge records were written. Related: [[m6-reassessment-clarifications]], [[m6-reassessment-utc]], [[M6 Project Workflows]].

## Confirmed UTC decision — 2026-12-02

The user confirmed UTC for the discussed FM Reassessment monitoring date rules. Establish today and date comparisons for latest-past selection and overdue classification in UTC, independent of the browser timezone. This resolves the timezone portion of concern7 only. Whether due-today counts as latest past and the precise overdue boundary remain pending; do not infer those decisions from the UTC choice. No application implementation or global M6 timezone change is part of this clarification.

## Authenticated Figma cross-check — 2026-12-01

After the user completed login, inspected the actual file/prototypes with Chrome DevTools MCP. Direct Figma MCP is not mounted in this session; the standard Desktop MCP endpoint127.0.0.1:3845/mcp still refuses connections on retry. Do not describe browser inspection as a Figma MCP API extraction.

- The supplied design node16464-85487 opens the **FM Reassessment** page containing creation frames. The supplied prototype starts at [33059-478984](https://www.figma.com/design/uWdDPjSseMiSylRXae2jY8/M6---Financial-Management?node-id=33059-478984&m=dev) on **Reassessment**. The user subsequently clarified that these represent the creation flow and latest main screen, not conflicting versions.
- Inspected creation variants16920-470268,31555-312960 and [34380-578595](https://www.figma.com/design/uWdDPjSseMiSylRXae2jY8/M6---Financial-Management?node-id=34380-578595&m=dev). The last has the reordered Category/Mitigation Type/Risk Description row matching the updated1563212 screenshot, with Mitigation Action/Time Frame below. Creation-frame layout must not be confused with the separate main Reassessment screen.
- Read both agencies' complete CRA text, including Risk Description, Mitigation Action, Responsibility, Mitigation Type, Planned Completion Date, Status and Remarks, using temporary screen-reader adaptation. This is complete column-text inspection, not an application e2e or proof of prototype backend behavior.
- The last category in both agencies is also labeled **Financial Reporting**, while its risk descriptions explicitly concern external audits. The user approved preserving the actual **External Audit** reference category instead of copying this mockup label into domain data.
- The newer creation frame has Save, while [Action Setup31640-180944](https://www.figma.com/design/uWdDPjSseMiSylRXae2jY8/M6---Financial-Management?node-id=31640-180944&m=dev) has Complete Setup. This partially resolves concern3: the two UI steps are distinct. Blank-state button appearance does not establish which fields are mandatory for Save Draft.
- Inspected the Action Needed31680-89200 panel and FMAP-Info33059-486000 component. Their existence is not approval to expand the four-ticket scope. The reviewed main CRA examples show Mitigate/Monitor, not the empty-action Accept and Document edit case.

The reviewed frames do not settle earlier-overdue versus latest-past precedence, absent-year PAP fallback, mandatory draft validation, cross-year date movement, empty Accept and Document edit navigation, or date boundaries. Those six questions were posted to Maria Eden in comment20392636. Item5 was subsequently reopened as a cross-entrypoint scope concern after confirming APFS/AEFS Review creation paths. UTC is confirmed; only the other date-boundary decisions remain open. Save/Complete screen separation is observed. No application code, Figma design content, PR or project data changes. Related: [[M6 Frontend Layout Contract]], [[M6 Project Workflows]].

## November 26 requirement additions — reviewed 2026-12-01, decisions pending

Read live [1535931](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1535931) rev92, [1563212](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1563212) rev3, [1563397](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1563397) rev2 and [1563424](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1563424) rev1, all ten comments and recent revision changes. Compared parent rev88 before the November26 additions with rev92. Inspected all three attached screenshots. The linked quarterly SharePoint video redirects to Microsoft SSO; video contents remain unverified.

Parent additions rename the creation button, remove four CRA columns, add monitoring status/planned completion date, distinguish overdue and incomplete-setup indicators, and leave Accept and Document status/date blank. Child tasks define reordered/shared FMAP creation fields and draft saving; opening incomplete setups versus selected monitoring items; frequency-dependent latest-past/first-future selection within the selected year; and retaining/editing overdue uncomplied monitoring items with item-level audit.

Original BA concern numbers, reconciled with the user's review on2026-12-02:

1. Latest-past display versus unresolved older periods: if Q1 is overdue/uncomplied but Q2 is later and complied, should CRA display/link Q2, prioritize Q1, or separately signal unresolved older periods? The two child requirements do not settle the combined case.
2. No PAP exists in the selected year: blank/no monitoring link, an incomplete/data state, or earlier-year fallback? Specific-date selection also needs an explicit year boundary. Normal earliest-future fallback is already specified for applicable frequencies and is not an open question.
3. Which mandatory fields block Save Draft versus Complete Setup? Clarify incomplete basic information and Mitigate/Monitor action/timeframe/setup details; saving a draft must not be confused with generating monitoring periods.
4. May a monitoring planned completion date move across years? If plannedCompletionDate and annualTargetYear then differ, decide which controls CRA visibility and whether cross-year movement is prohibited.
5. Cross-entrypoint scope remains open. The FMAP list has no standalone creation screen, but APFS Review and AEFS Review have their own creation dialogs and promotion paths. Confirm whether new Reassessment layout/validation also applies to these sources; proposed default preserves existing review behavior.
6. Pending BA comment20392636. The user recalls that Accept and Document Risk Description stays plain text because no FMAP item exists. Confirm that behavior and the entry point for reopening/editing an existing risk when Mitigation Action is empty, without inventing a nonexistent FMAP target.
7. UTC confirmed by the user on2026-12-02. Only due-today/latest-past inclusion and the precise overdue boundary remain pending. Keep calendar-day selection and overdue indicators consistent in UTC.

Current local-source evidence, not deployed verification: `mapPapRemarksToRisks` selects dates strictly before today, permits earlier years, and has no first-future fallback. `projectReassessmentRow` still projects status/date from FM Setup while remarks select PAP separately. CRA mitigation links currently target Setup, and Accept rows render plain action text or a dash. FMAP default `visiblePAPs` retains only Not Yet Due, so the new uncomplied-overdue visibility rule needs an explicit filter update. Status/date/remarks/link should resolve to one selected PAP; cancelled/complied visibility must not accidentally change.

Preserve already agreed boundaries: annual snapshots are assessment/category risk state, not per-year copies of the other CRA action fields; Accept and Document retains its Reassessment control-risk source; documents stay project-scoped. A bare runtime import of the current selector failed on unresolved Angular `@core/models` alias, so no selector smoke or deployed behavior is claimed. No application, reference, backend, ticket, PR or production data changes. Related: [[M6 Project Workflows]], [[M6 Operations and Testing]], [[M6 Reassessment Sources and Frozen Action Tables 1554921 1556152]].

## Current CRA read flow — source verified 2026-11-13

Local current source, not deployed-environment verification: FmReassessmentPageService.load resolves requested nonfuture year, else lifecycle activeReportingYear, else current year; shared FmReassessmentService waits for rule initialization/lookups and M3 agencies before four parallel Core reads. Rendering iterates M3 agency ids and configured categories, not the returned annual agency list.

- core:agency and core:fma always use exact projectNumber, createdFrom=fm-reassessment and selected numeric year with soft-delete filtering. Annual collection GET reads Cosmos directly and retains ETag/_ts. Missing state is not synthesized on GET; duplicate annual FMA or agency identity fails the load.
- Category selector reads agency.categoryAssessments[categoryId].riskRating; publication reads .publish.riskRating; confirmation reads .confirmedReassessment.riskRating. No control-risk/FM​​AP/PAP rating fallback or latest-other-year selection. Agency Control reads agency.controlRiskRating and agency.publish.controlRiskRating. Overall Control reads fma.overallControlRiskRating/publication; pre-mitigation reads fma.preMitigationRiskRating/publication.
- Risk/action rows come from project/Reassessment core:control-risk, grouped by agencyId/category and deduplicated by actionPlanId (otherwise row id), greatest _ts wins with last encounter winning ties. actionPlanId joins active-or-missing-active core:fm-setup rows of type fm-setup:fmap. Missing linked setup hides the row; no actionPlanId remains visible in show-all mode.
- showAllMitigationActions starts true and drops year/date filters from control-risk/fm-setup only. Annual ratings stay selected-year. When false, control-risk also requires selected year; setup must cover that year by period bounds or planCompletionDate. The local due-year gate excludes no-setup Accept and Document rows in this mode.
- Description/mitigation/timeFrame/source/creation/responsibility ids originate from control-risk; period/date/status originate from linked fm-setup; labels use rule/master/M3 lookups. Remarks separately GET project PAP rows of type fm-setup:fmap, join risk.actionPlanId to pap.fmSetupId and select the latest plannedCompletionDate within annualTargetYear (date-year fallback), not newest edit.
- Current CRA template passes draft/publication separately but showConfirmed=false for category/agency controls; agency header badge is the published agency Control rating. An empty category table also disables category rating edit/Confirm. Do not infer publication visibility from the loaded model alone.

Evidence: fm-reassessment.service.ts:406-684 and filters168-293; fm-reassessment-page.service.ts:237-285,675-707; fm-reassessment-pap.ts:15-47; Core handler259-294; CRA template67-79,131-146. Executed actual TypeScript-AST-extracted helpers in an in-memory Node smoke: year/show-all filters, draft/publication/no fallback, dedupe/visibility/due-year and PAP last-period remarks all passed. No app/data changes, persistent tests or live infrastructure claim. Related: [[M6 Project Workflows]], [[M6 Operations and Testing]].


## PR inventory — verified 2026-11-13

Current revamp #1535931 plus the identified document/QA follow-ups has **10 created PRs: 9 Completed, 1 Abandoned, 0 Active**. This is a scoped inventory, not an all-time FM Reassessment count. Earlier implementation, migration and independent confirmation-race PRs are excluded.

- m6: 109498, 111003, 111094, 111095 and 111132 Completed; 111096 Abandoned.
- m6-functions: 110417 and 111051 Completed.
- m6-reference: 110415 Completed.
- sovops-m6-default (standard-task-execution-pattern): 110416 Completed.

Five PRs are linked directly from [ticket1535931](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1535931):109498,110415,110416,110417,111003. The other five are identified follow-ups. Source: live Azure DevOps ticket relations and status=All PR listings across both projects. PR111132 is now Completed and111096 Abandoned; this supersedes earlier Active/draft statements. Related: [[M6 Operations and Testing]].


## 2026 baseline migration discussion — not implementation — 2026-11-11

User proposes current legacy assessments as a2026 baseline only, without reconstructing earlier years. **Confirmed scope:** add numeric year2026 only to core:fma/core:agency records whose createdFrom is exactly 'fm-reassessment'; leave missing/other sources and original FMA unchanged. Populate eligible agency.categoryAssessments from each matching agency/category's first Reassessment control-risk row, preserving all three states. No utility, production scan/apply or application code change is authorized yet.

New storage/UI already distinguish category root draft, publish.riskRating and confirmedReassessment.riskRating; that does not mean this baseline migration exists. The existing annual carry-forward helper deliberately copies only publication into root/publication and confirms it, so reusing it would lose an unconfirmed High draft over a Low publication. Baseline conversion must preserve separate values and never promote draft when publication is missing. Missing/inconsistent state (e.g. confirmed=true with differing or absent publication) needs an exception report, not silent normalization.

Resolved after user's legacy-sync clarification: migrate all three category state values from the same first control-risk record, including its confirmation flag; do not recompute the old UI's any-false group flag. Verified rules before a49d5a9: control-risk:risk-rating updates peer Reassessment riskRating and matching FMAP riskRating by project/agency/category; confirmed-reassessment when true updates matching FMAP/PAP riskRating and peer confirmation flags to true. This supports the category-level domain interpretation the user described. The inspected publish field has no actions; do not infer that every peer publication is identical or promote raw draft into publication. First-row identity/order must still be captured, and invalid first-row state reported without silent normalization. This confirms source behavior/desired migration policy, not production data consistency or permission to implement/apply.

Before any apply, scope original FMA versus Reassessment sources/types and detect duplicate project/year or project/agency/year targets; stamping all records2026 can create ambiguity rejected by the current editor. Proposed operational boundary: dry-run/manifest/before-images/ETag protection and no overwrite of already populated targets. These are discussion safeguards, not delivered migration capabilities. Related: [[M6 Operations and Testing]], [[M6 Project Workflows]].

### Remaining concerns — discussion only

Business selection is settled: same first record supplies draft/publication/confirmation, with the exact createdFrom=fm-reassessment scope already confirmed. User explicitly confirms there are no duplicate targets; do not retain duplicates as an open concern or rerun a check just to challenge that observation. Remaining explanation is about stable first-row identity across API/cache versus Cosmos scan ordering. If all three states agree within a group, ordering does not affect values; otherwise report the selected source id without inventing newest/highest selection.

Validate the chosen record: confirmed=true with missing/different publication may make strict annual PATCH reject the resulting record; draft-only/unconfirmed is valid and must not be promoted. Missing category source stays unavailable, not agency-overall/FMAP/PAP fallback. Re-running or resuming must not replace populated category maps or edits made after a prior run; preserve unrelated parent state and use conditional versions.

Clarification examples are hypothetical, not production findings. Ordering: rowA draftHigh/publishedLow/false versus rowB draftHigh/publishedModerate/false; old API[A,B] and a scan[B,A] choose different official values despite identical synced drafts. State validity under the new contract: High/Low/false is a valid pending edit, High/High/true is a valid confirmation, but High/Low/true contradicts the confirmed-draft/publication invariant and may reject a later PATCH. Do not treat an ordinary differing draft/publication with false flag as invalid.

Recommended production execution boundaries, not implemented capabilities: dry-run with selected source/target ids, conflicts and planned changes; before-image backups and resumable manifest; bounded batches; pause legacy category writes during snapshot/canonical-reader cutover; maintain cache/audit consistency. Rollback after subsequent user edits cannot blindly restore before-images. No production scan has established counts or consistency, and no utility/apply is authorized by this risk discussion. Related: [[M6 Operations and Testing]].



## Historical CRA category rating source — 2026-11-11

Read pre-revamp source at5f13ca13b808ea0521c936e77e4deb23e17c0e58 (parent of d06a626f2). Category selection was `controlRiskMap[agencyId + '-' + category]?.[0]`, from core:control-risk rows filtered to the project/Reassessment source (year filter omitted by old show-all behavior). Published badge read only that row's publish.riskRating; input draft read its root riskRating. Edit/Confirm updated that same first record. No latest timestamp/highest-rating/category aggregation selected the value. Executing the exact extracted selector with an older first row and newer second row selects the older first row; reversing array order changes the selection. No remote data/production state is inferred.

Current old-layout route is not the historical source: its component still injects the now-migrated FmReassessmentService. Current category draft/publication come from the selected-year core:agency.categoryAssessments[categoryId].riskRating / publish.riskRating, confirmed flag on that category state. Table action rows still come from control-risk. This distinction matters for migration/backfill and comparison claims. No application changes or permanent tests. Related: [[M6 FM Reassessment Confirm Button State]], [[M6 Project Workflows]].


## Owned follow-up code published to existing PR — 2026-11-11

Published all16 reviewed Inherent/draft-publication/layout files to existing draft109498/dev: root commits cb29c10ed/723d02b81 carried onto38f57ec43 in the isolated PR worktree as f60f50c03/c2fb40ce3; normal hooks, no conflict/force push. Local environment, unrelated AEFS/APFS/audit files, active user branch/runtime and three companion PR sources remain preserved. Source c2fb40ce35262454e81b2039ec24ad134520e9cd has successful build/lint/format; full2536SUCCESS/17existing skips is followed by a300s post-TOTAL timeout, not a clean test command. Cause unconfirmed; no runner bypass/retry/skip claimed. Updated Markdown description preserves review/rollback gates and historical images; API02:28:37Z confirms Active/draft/dev/ticket1535931/exact SHA/no autocomplete. No merge/deploy/backfill/new data writes. Earlier local-only UI sections below are historical. Related: [[M6 Operations and Testing]], [[M6 Frontend Layout Contract]].


## Left-aligned selectors and Confirmed rows — 2026-11-11

User screenshot correction: align the risk select/Confirm row and CRA Confirmed text to the field's left edge, retaining vertical select/button centering. Two shared-widget CSS justify-content values change to flex-start; Overall published ratings remain in the card headers and CRA widget locations do not move. Native16 controls/14 Confirmed rows show0px left/vertical-center deltas and no aggregate footer; new build and CSS formatting check pass. CSS-only, no test-suite rerun, explicit data writes, config/runtime changes or push. Related: [[M6 Frontend Layout Contract]], [[M6 Operations and Testing]].


## Aggregate publications in legacy-style headers — 2026-11-10

Latest user correction: Overall Control and Overall Pre-mitigation publications belong at the right of their card headers, labeled Risk Rating before the collapse icon, matching old Reassessment. Remove only those two under-input Confirmed rows; preserve CRA category/agency footers, stored-draft inputs and all persistence/Confirm guards. Reuse existing published-only rating models and shared-rating. Actual Chrome verifies publication remains visible when collapsed, zero aggregate footers/14 CRA footers, no overflow and0px header alignment deltas at768/1024/1304px. New production build/scoped ESLint/format pass; layout-only, no new UI tests/full-suite rerun or explicit data writes/config/runtime change/push/deploy. Browser's lifecycle500 and badge/tracking warnings remain outside this UI patch. Related: [[M6 Frontend Layout Contract]], [[M6 Operations and Testing]].


## Inherent parity and draft/confirmed override — 2026-11-10

Local, uncommitted follow-up after PR38f57ec43: Figma31555:305707 now uses FMA shared-table grouping and canonical12px shared-rating indicators. Multiple countries group Country/Sector with rowspan; single-country has three columns. Native E-043197-013 is PNG-only. Its raw primarySector is absent but sectorCode=3200; shared resolved-sector lookup corrects the missing Sector data and now matches FMA's Country High/red, Sector Low/green/latest description.

Latest user override supersedes the prior published-default UX: input always shows stored/root draft on reload, separate readonly Confirmed shows publication. All category/agency/aggregate widgets share the implementation; category raw projection must read the saved root rather than normalize to publication. Official FMAP/published display and Confirm/version/authorization/error guards stay unchanged.

Full active frontend2514pass/17existing skips, production build/lint/format pass. Scoped76pass included13 disposable actual-template UI scenarios, removed afterward; native16 controls keep0px selector/Confirm center difference and readonly confirmed output. True320px plus768/1024/1440 viewport checks contain horizontal table scrolling; existing navigation still constrains320px usability. These source checks preceded the user-approved local runtime switch below. No PR push/deploy/backfill in this follow-up.

Initial save blocker was runtime alignment, not a new nested reference-field requirement: remote DEV annual GET omitted ETag; earlier failed PATCH target/remote version could not be recovered. User then explicitly chose local feature Functions. Replaced root-prd7071 with the complete a9afc8d4 worktree as named service m6-1535931-feature-api, reusing settings by symlink; changed only local environment.development.ts runFunc=true (exclude from PR). Runtime uses the HTTP allowlist plus process-local timer-disable settings, not source/config-secret rewrites. Canonical annual GET now returns id f142a570-5942-425e-b10a-6df8c819594a and ETag. Actual Chrome pre-mitigation High→Moderate and Overall Control empty→Moderate PATCH200 survive full reload as drafts, with Confirmed No Data/publication empty. Pre-mitigation restored to High through a third PATCH200; Overall Control Moderate remains an intentional unconfirmed smoke draft, both flags false. No Confirm/Submit/CRA creation; draft writes produce normal audit history. Feature30 related backend contracts pass. Remote DEV deployment/cache/read alignment remains unchanged; do not infer separate storage or repair unversioned records by bypassing guards. Details/rollback: tasks/1535931/ship-report.md. Related: [[M6 Operations and Testing]], [[M6 Figma Design Inventory]], [[M6 Frontend Layout Contract]].

## Existing PRs updated — 2026-11-10

User authorized publishing current document UI changes. Frontend source082ca3ff0 contains18 source/test/style files, excludes local environment and passes normal lint/format hooks. Carried into the existing isolated PR worktree atop4d63f341b as38f57ec43; non-force pushed to existing draft [PR109498](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/109498). Preserved previous canonical-writer/dev integration, original local checkout/runFunc/runtimes and other repository branches.

Final integrated source full suite **2531pass/17existing skips**, clean exit; production build passes with existing bundle/CSS/Moment warnings. Updated frontend Markdown scope/evidence; all four PRs read back Active/draft/dev/ticket-linked with no autocomplete at2026-11-10T08:35:21Z. Functions110417/a9afc8d4, worker110416/e5592e3 and reference110415/a49d5a9 already contain their ticket changes and remain unchanged. No companion-suite rerun, merge/deploy/backfill or real document deletion.

This supersedes local-only/no-push status in the earlier sections below. Earlier local browser and isolated smoke limits still apply; the latest2531-test result is the integrated PR source, not a fresh native browser/live SharePoint claim. Production NO-GO and Existing Records B4/T13 remain. Related: [[M6 Operations and Testing]], [[M6 Figma Design Inventory]].

## Filename display and delete-only action — 2026-11-10

User's Figma31624:489004 correction supersedes the earlier Open action. Table labels decode the link and remove only the generated `fm-reassessment-<UUIDv4>-` prefix; stored names/hrefs remain collision-safe and unchanged. The blank last header contains only the20px outlined delete icon. The filename is still the readable link.

Delete is a confirmed **metadata soft-delete**, not physical SharePoint deletion. Current FM Team edit checks gate the UI and recheck after confirmation; the existing Core PATCH updates only deleted=true on a loaded project-scoped Reassessment record. No original FMA save/AI/lifecycle orchestration. Pending/error/coverage and project/permission changes retain correct ownership; successful deletion invalidates older reads.

Active-source verification:57 focused tests pass; full frontend2509pass/17existing skips exits cleanly, build/lint/format pass. Disposable real-template ChromeHeadless interaction smoke passes then is removed, covering button/icon dimensions, viewer/cancel/pending/failure/retry/success through isolated HTTP responses. Actual local project has no document rows, so live deletion/remote permissions/SharePoint transport are not claimed; no user document deleted. See tasks/1535931/ship-report.md for exact artifacts and scope. Local/uncommitted, no PR/deployment/backfill changes. Related: [[M6 Figma Design Inventory]], [[M6 Operations and Testing]].

## Documents UI reuse — 2026-11-10

Local follow-up, not yet committed/pushed into the draft PRs below. Read all three requested Figma nodes31598:285760/285780/286142 with design context/screenshots/metadata. Dialog reuses FMA's chip selector and upload/link widget with opt-in compact presentation, 800px layout, accessible close/required inputs, selected-chip layout and regional agency country metadata. Existing FMA widget defaults remain unchanged.

Earlier common-table migration retained six readonly columns, project-wide Reassessment records and file/Open links; the latest action correction above replaces Open with Delete. Canonical M6 dates, loading/error/retry and coverage propagation are unchanged. Do not import the whole FMA/FA ReferenceDocuments wrapper/save orchestration; Reassessment's type and collision-safe `Administration/FMA/` transport remain separate. Existing Records B4/T13 is unchanged.

Actual Chrome verified table headers/empty state, collapse/reopen and horizontal scrolling; post-integration upload dialog still opens/closes correctly with required agency/disabled empty Save. Earlier dialog smoke in this follow-up covers selection/keyboard/focus/reset, URL validity gates, native file chooser cancellation and short-screen body scrolling. Final build/lint/format pass;42 existing contracts plus1 disposable real-template row/date/link/empty-state smoke pass cleanly, then the smoke was removed. No real upload/copy/Save/Confirm/Submit or deployed-transport/full-suite claim. The local project has one nonregional agency; regional country rendering is reused from FMA, not fabricated test data.

Current evidence: tasks/1535931/ship-report.md. User config/runtimes, backend/reference/worker, permissions and release/backfill gates are preserved. Related: [[M6 Figma Design Inventory]], [[M6 Frontend Layout Contract]], [[M6 Operations and Testing]].

## Coordinated draft PR handoff — 2026-11-09

Approved feature code is now committed/pushed for review into dev; this supersedes earlier uncommitted/UI-only handoff statements, not the production gates.

- Frontend: [existing draft109498](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/109498), source4d63f341b.
- Functions: [draft110417](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/110417), sourcea9afc8d4.
- Temporal worker: [draft110416](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/110416), sourcee5592e3.
- Reference: [draft110415](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/110415), sourcea49d5a9.

Final API readback verifies Active/draft, target dev, ticket1535931 association, correct commits, mergeStatus3 and no autocomplete for all four. Worker belongs to standard-task-execution-pattern, unlike the other three repositories in itd-sovops. Markdown descriptions cross-link companion changes and preserve release/rollback limits.

Fresh dev integration: frontend2516pass/17skip, clean exit; build passes with existing warnings. Functions260ticket contracts/14suites pass with1skip; related-test/lint/format hooks pass, not a clean full-suite claim. Worker1080pass/12skip,112suites pass/4skip plus build; reference8067pass/17suites. Narrow integration preserves dev applicability-cancel guard and migrates the legacy UI's pending feedback to canonical state. Header lock regression explicitly enables the dev-only Activity Setup policy while retaining its original assertions. No runner-fix claim for earlier historical timeouts.

Functions/worker/reference original branches/source/index and user-controlled runFunc/config/runtimes remain untouched. Frontend feature commit aa278bd77 is on the active local branch; dev merge/compatibility/test commits were pushed from an isolated worktree, not applied over the active checkout. Earlier native Chrome evidence predates dev integration; no new integrated-browser/deployed-transport claim.

No merge/deployment/backfill or work-item completion. All backfill runner/apply, Existing Records B4/T13 and production data/operational gates remain open; production **NO-GO**. Detailed evidence is in tasks/1535931/ship-report.md. Related: [[M6 Operations and Testing]], [[M6 Project Workflows]], [[M6 FM Reassessment Confirm Button State]].

## Independent bottom-field editing — 2026-11-09

Native Chrome reproduced the reported flicker: a single Overall Control autosave disabled both rating selectors and Executive Summary. Shared record busy flags had leaked into field edit permissions; existing service guards also dropped input during pending writes.

The new-page facade now owns a coalescing upper/rating queue and field-specific draft pending state. Summary remains editable, another selector can accept a change, and canonical ETags serialize writes. The active rating completes only after the shared service adopts a new version containing its requested values; conflicts retain drafts for explicit refresh/retry. Project/year changes discard queued work. Confirm keeps a separate record-busy/error gate and its existing publication/workflow semantics. Existing canonical versions are not recopied merely because busy flags change; the global notice reflects record activity without disabling fields.

Actual local Chrome proved rating-first and Summary-first interleaving, continued typing/focus retention, maximum one concurrent PATCH, all200/ETag, latest values after reload and unchanged publication. Before disabled states were true/true/true; after Control save true/false/false; after Summary save false/false/false. Final-source smoke repeated independent states and focus retention. Raw values/Summary restored with normal UI saves; ratings stay unconfirmed, no Confirm/Submit was clicked. Shared legacy service/auth/backend/reference/worker unchanged. Related: [[M6 FM Reassessment Confirm Button State]], [[M6 Frontend Layout Contract]].

Completed verification and exact runtime boundaries are maintained in tasks/1535931/ship-report.md. Final focused71pass with clean exit; full frontend reached2494success/17skip but its final command timed out after TOTAL at240s. A previous full run in this bugfix exited cleanly, and the same after-TOTAL timeout occurred before this fix; no cause or clean final full-CI result is claimed. Final production build and changed-file lint pass; final-source native smoke preserved independent edit states/focus and saved/restored200. No deployment/backfill or production approval.

## Synchronized local backend retest — 2026-11-09T09:32:15Z

User synchronized backend/reference and requested another test while using local. Browser confirmed runFunc=true, actual API http://localhost:7071, FM Team editing and year2026. Native autosaves for both nested confirmedReassessment aggregate paths and categoryAssessments category state returned200/ETag; reload FMA/agency GET200 retained the changed drafts without altering publication. Three native restoration PATCHes200 and a second reload restored the original managed baseline: Control Low, Pre-mitigation Moderate, category Low, agency Control Moderate and existing Control publication High.

No code/config/identity changes, Confirm/Submit, extra creation, deletion/recreation, first-create POST retest or backfill. Earlier remote DEV400 is historical; remote was not called in this retest, so its current deployment/failure status is not asserted. Payload-level evidence is in tasks/1535931/ship-report.md; related [[M6 FM Reassessment Confirm Button State]].

## Latest autosave fix and native Chrome verification — 2026-11-09

Initial real DEV reads returned no annual FMA/agency, exposing an early return in the shared writer. Fixed first explicit authorized current-year rating edit to POST an unpublished draft, GET canonical identity/ETag and only then unlock versioned writes. Facade adopts that record and cancels its obsolete initial read; GET/absent-record Confirm do not create records, invalid existing records/conflicts do not trigger creation, and publication/backfill remain separate.

Earlier FM Team Chrome exposed the old remote DEV contract: aggregate PATCH400 Invalid property confirmedReassessment,overallControlRiskRating / preMitigationRiskRating, and agency POST400 Invalid property categoryAssessments. This is historical evidence, not the latest local result: after the user's synchronization, the exercised local nested/category PATCHes pass. Current remote deployment was not retested. Never remove managed state merely to accommodate an old endpoint.

Native Chrome against actual local Functions/Cosmos/Redis proved initial FMA POST→canonical GET/ETag, sibling PATCH, category/agency edits and full reload/readback. Final saved drafts were Overall Control Low, Pre-mitigation Substantial, agency Control Moderate and Planning/Budgeting category Low; existing Overall Control publication High was retained. UI reload therefore displayed High/Select/Select, correctly using publication rather than the hidden saved drafts. Confirm enabled after successful explicit selection/save, then was disabled on fresh reload; this verification did not click Confirm/Submit or claim a Temporal transition. Related: [[M6 FM Reassessment Confirm Button State]].

Actual DEV Mitigate creation saved FMAP47400c55-2aca-447b-84f3-d603009d8eda linked to control-riskd135c1af-076e-44ca-b52f-cfdc72d3d27f; both read back after reload without obsolete riskRating. Local Accept And Document control-risk7ab13ec5-56fd-4720-865f-7d8291c199c8 also persisted/rendered and enabled category testing. Clearly marked smoke records were retained. No artificial published rating was required to create.

LOCAL=true forces agency validation through the reference cache. Local403 was resolved by create-only warming one real M3-verified id18584_1855647/project1855647 relation into Redis localhost, not bypassing FK checks or changing roles. User chose the FM test identity and later changed runFunc=true/replaced the7071 host; those changes were preserved. Two Chrome SDK names initially aliased one page; final proof used an explicit separate native target.

Verification: 81 focused frontend and13 Core tests pass; production build passes. Full frontend reached2490 successes/17skips but runner did not exit before300s, so no clean full-suite CI result is claimed. Detailed commands/runtime/IDs in tasks/1535931/ship-report.md and current source flow in tasks/1535931/code-flow.md. No production writes, commit/push/PR update, deployment, new container or backfill; broader production NO-GO remains.

## Current implementation status — 2026-11-09

User authorized the approved feature work but explicitly deferred **all backfill**, including creating the runner. Implemented across frontend, Functions, Temporal worker and reference metadata; no new container, production apply, deployment, commit/push, PR update or branch switch. This section supersedes the older investigation/UI-only implementation statuses below.

### Persisted ownership and consumer separation

- Annual `core:fma` stores Scope/date/manual Overall Inherent/Executive Summary (`conclusionSummary`), with a new `fma-reassessment-executive-summary` section reference. Latest Country/Sector/Entity/Project Specific detail values remain independent of the annual inputs and original FMA mutable service state.
- Annual `core:agency.categoryAssessments[categoryId]` stores draft, publication and confirmation. Reassessment stays selected-year; live FMAP resolves latest applicable published category by project/responsible agency/category, never first action row, parent `_ts`, pending draft or raw FMAP/PAP copies.
- Original-FMA publication, Administration transition and annual preparation initialize future official sources; rollover copies published ratings into root/publication with confirmation retained. Stable create-only destinations preserve edited records. No action cloning.
- FMAP list/detail/report/export/validation/outbound/creation/setup→PAP/worker paths migrated. New write payloads omit obsolete root and nested FMAP rating; shared FSMA fields and captured issued review/checklist/history remain intact. Original FMA/PAM/audit sources exclude annual rows.
- Project-wide `agency-doc.type='fm-reassessment'` metadata uses the three approved types, actual upload/link-copy transport, collision-safe names and environment-aware `Administration/FMA/` paths. No year clone or FMA AI/workflow effects. Per-category creation CTAs removed; section action retained.
- API guards enforce persisted project/FM-team primary or alternate membership, Active Administration, current reporting year, immutable identities, managed-state shape and atomic ETag predicate. Upper autosave and aggregate rating writes coordinate versions; failures do not falsely confirm. Actual-write cache/audit/SignalR events are wired into annual/publication paths; delivery is not a transactional outbox.

### Exercised evidence and remaining boundaries

Frontend full suite **2,467 pass / 17 skips**, production build passes. Worker **1,048 pass / 6 skips**, TypeScript build passes. Reference **8,067 pass in 17 suites**. Functions full run: **2,928 pass / 18 skips / one timeout** in untouched `resetWorkflowTask.test.js:631`: rejection is awaited at :639 before fake timers advance at :642. No unrelated test/source repair or baseline checkout was performed.

A throwaway native local HTTP server executed the actual Core handler with isolated external Cosmos/auth/cache and proved draft→Confirm→readback, sibling retention, viewer403, stale412 and annual Scope/Summary persistence. The script was removed. This is not live Azure/function-host/SharePoint/Temporal verification.

Authenticated browser exercised the actual final development build, shared reads only: viewer year2025/show-all, future-year locks, disabled editing/retry, latest Country rating, exactly one section create action and all nine rating/Confirm centers aligned. CRA content2360px remained inside1101px viewport and reached scrollLeft1259/Remarks. Existing localhost4200 watch server served stale bundles; it was left running and the owned tab used freshly compiled local assets. Shared-service writes were blocked; no authorization bypass or synthetic shared business data.

**Production NO-GO:** deferred canonical-data readiness/backfill, unapproved Existing Records B4/T13, red full Functions suite, existing locked dependency advisories, live infrastructure/transport validation and human acceptance. Missing official snapshots remain visibly unavailable rather than falling back to obsolete raw values. Old comparison layout remains reachable but shares the migrated service; it is not a safe post-cutover rollback.

Detailed commands, full independent code/security/test specialist reports, resolved findings and rollback are in `tasks/1535931/ship-report.md`; current plan/checklist are beside it. Rollback after canonical edits requires write freeze and reviewed publication reconciliation or forward-fix, never restoring stale plan fields blindly. Related: [[M6 Project Workflows]], [[M6 FM Reassessment Confirm Button State]].


Additional 400px resize kept the outer document at400px, but open global navigation reduced the CRA viewport to50px; no mobile-usability sign-off is claimed. Captures and this caveat are in the ship report. The owned verification tab was closed; the existing stale watch server and user comparison tabs were preserved.

## Current code flow and workflow coupling

Source follow-up: page facade loads the active lifecycle, chooses requested/active reporting year, then reads selected-year ratings, annual aggregate and PAP remarks. GET does not bootstrap missing annual records. However, facade load calls `ensureWorkflowTaskInProgressIfNeeded`: an assigned annual task in Not Started can receive V2 `start` while opening the screen, including when a historical year was requested.

Upper-field autosave PATCHes the current annual FMA with If-Match, coordinates its version with aggregate ratings and does not complete/start an annual workflow. Category/agency ratings PATCH annual agency; draft saves preserve publication and set confirmation false, then Confirm publishes the exact saved draft and sets true. Canonical FMAP lookup uses publication, not the draft.

Important existing coupling: every successful rating Confirm calls `completeWorkflowAfterConfirmation()` → lifecycle.complete() → V2 task response action `confirm`. The frontend gate checks active/unlocked annual stage and task assignee, not an aggregate all-categories-confirmed condition. Final transition still belongs to workflow definition/engine. Data PATCH commits before the separate workflow request; a workflow error is logged without reverting the already saved publication. Audit data history alone does not prove workflow transition success.

Annual timer (January1) prepares snapshots first, then resolves primary FM member/due date, cancels a prior unfinished annual instance and starts deterministic project/year workflow. Failed preparation stops before cancel/start. Annual root Scope/date/manual Overall Inherent/Summary copy the saved annual fields because they have no separate confirmation publication; managed rating fields/category states copy publication only with confirmation true. Existing targets remain untouched.

Actual Node source-helper execution with isolated external Cosmos showed Low publication/High pending resolving FMAP Low; after publication resolves High. A2027 snapshot captured before that confirmation contains Low root/publication and confirmed=true, never the unconfirmed High. No application edit, test creation, external data write or deployed-state assertion in this explanation. Related: [[M6 FM Reassessment Confirm Button State]], [[M6 Project Workflows]].

## Historical investigation and UI-only handoff — superseded

Status: UI-first review handed off in PR109498; full persistence/cutover remains unimplemented. User approves annual FMA/agency snapshots, categories embedded in agency/year and latest published category source for FMAP. No new container. Production backfill/all-consumer cutover and Existing Records/human proof remain open. Old FMAP copies can retire only after migration; shared FSMA fields remain. No application/reference/PR or production data changes in this assessment.

Related: [[M6 Project Workflows]], [[M6 Figma Design Inventory]], [[M6 FM Reassessment Confirm Button State]], [[M6 Frontend Layout Contract]].

## Sources and approved planning scope

- [Ticket 1535931](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1535931/), revision 6 and both comments read.
- Figma file `uWdDPjSseMiSylRXae2jY8`: user frame `33059:478984`, ticket frame `31555:305659`; authenticated MCP root/child contexts and full-frame/agency renders inspected. Not app runtime verification.
- User chose ticket-local `tasks/1535931/plan.md` and `todo.md`; root FA plan/checklist remain untouched because rollout gates are open.
- The earlier upper UI-first boundary is historical. On 2026-11-06 the user added real Reassessment-only uploads, FMA-like latest Inherent details and annual storage/carry-forward for Scope, Overall Inherent/Control/Pre-mitigation and Executive Summary. Preserve the old comparison page.
- User subsequently confirmed Remarks reads field `remarks` on the corresponding PAP item. Reuse existing monitoring association/resolution; no new latest-comment policy is requested and Remarks is no longer BA-blocked.
- Executive Summary storage is no longer deferred: save on the current annual assessment. Technical mapping uses `core:fma.conclusionSummary` and existing Executive Summary field `fma:conclusion-summary`, with a new Reassessment section reference rather than a duplicate property. Actual autosave/reference implementation is still pending; never claim the current local draft is saved.
- Ticket comment explicitly excludes Reassessment AI extraction; manual edits/new control risks only.

## Design observations

Tabs: Financial Management Assessment / Reassessment. Scope: Administration + Active only for reassessment.

New upper sections: Agency Documents and Links, Existing Agency Records, Scope of the Reassessment, Inherent FM Risks. Bottom includes agency Control FM Risk Rating, global Overall Control Risk Rating, Executive Summary and Overall Pre-mitigation Project FM Risk Rating.

Full CRA headers, nodes `33059:479065` and `33059:479408`: Risk Description, Mitigation Action, Responsibility, Mitigation Type, Time Frame, Period Covered, Planned Completion Date, Source, Creation Date, Remarks. Content 2360px versus 1036px viewport; inspect child contexts because full screenshots clip the right edge. Category rating/Confirm belongs in group rows inside agency cards. No evidence of a mandatory frozen data column. Sample duplicate Financial Reporting labels must not replace runtime category metadata.

## Source-backed integration constraints

- `ProjectDetailComponent` owns the FMA/Reassessment header tabs. The new additive route is `/projects/:projectNumber/financial-management-assessment/reassessment`; original FMA and legacy `/fm-reassessment` landing sources/routes remain for comparison. New page dispatch clears original FMA workflow strategy; year survives tab round trips.
- Original FMA excludes `createdFrom=fm-reassessment`; reassessment explicitly selects it. Preserve separate services/lifecycles/provider identities and persisted rating keys.
- Legacy `FmReassessmentAccessGuard` still bypasses; it was intentionally preserved for the old flow. A dedicated new-page guard enforces Active + Administration, handles a cold lookup and rejects stale cached-project identity. This is not backend authorization.
- Existing Agency Records is not end-to-end: FMA candidate list empty, reference section commented, selected IDs excluded from FMA save allowlist.
- FMA Scope/Inherent components inject original FMA service and rules lock Admin/Active. Reuse primitives/pure mapping, not those components unchanged or a global unlock.
- FMA document persistence hardcodes `type=fma` and can start/reopen the original FMA workflow; do not reuse it for Reassessment. New metadata needs an explicit Reassessment discriminator/rule branch, not non-FMA→FA fallback. Documents are now confirmed project-wide, not annual; physical root is `Administration/FMA/`, not silently Draft/References.
- Implemented read-only `core/pap.remarks` projection: `control-risk.actionPlanId → pap.fmSetupId`, same project and selected year. `annualTargetYear` takes precedence; date-year fallback applies only when absent. The projection chooses the latest scheduled `plannedCompletionDate` within that year, borrowing monitoring's date ordering, not `_ts`. Latest blank remarks stay blank; no older-comment substitution.

## Preserved behavior and deferred risks

Draft ratings are root fields; official display uses `publish`. Edit must not complete workflow; explicit Confirm keeps current lifecycle behavior, including possibility of completing annual task from one confirmation. APFS/AEFS/Overview/PPR/outbound must not start reading unconfirmed drafts because of layout changes.

Show-all currently removes year filtering from FMA/agency/control-risk queries, not merely mitigation actions. Reference category confirmation cascades lack year filters. The newly requested old-year readonly contract therefore needs isolated annual mutation targets and direct/indirect write protection, not just disabled controls or cancellation of the old workflow.

The current upper fields still show unsaved local state. Their annual ownership and Summary destination are now approved directions, not missing prerequisites; actual persistence remains unimplemented. PAP Remarks remains approved. UI milestone/PR creation is not production readiness.

## Deliverable

Plan, task evidence and complete parallel specialist/rollback report live in `tasks/1535931/`. New code is under `m6/src/app/features/project/project-detail/financial-management-assessment/reassessment/`. It includes reference/context local UI, grouped CRA/rating controls, page facade, PAP projection and a dedicated landing guard. No placeholder upper-persistence services were created.

## Implementation findings

- The new page facade is component-scoped; legacy reassessment persistence remains root-scoped so header/audit and body share state. New public types are concrete named exports, not `ReturnType`-derived contracts.
- Root loads capture project/year/show-all before asynchronous readiness, cancel obsolete reads early and reject obsolete readiness/results/errors. Row filtering must use captured values, not mutable current signals. Context changes clear prior record snapshots; success clears stale load errors.
- The facade switches a valid requested year immediately, covers annual initialization with busy/error state and hides matching late snapshots until initialization finishes. PAP/lifecycle subscriptions are cancelled on superseding requests/page destruction.
- Contextual creation uses a fixed marker/destination, validates actual agency/category options and never overwrites an already populated or manually edited/cleared field. New-view Save/Cancel return to the new route/year; default legacy behavior remains.
- `AgencyDisplayService.selectOptions` produces id/name-style options, whereas normal `m6-field-select` consumes value/label. The explicit adapter is required; otherwise choices render blank.
- Local document multi-selection feeds Scope's covered-agency preview. Reference entry is single-agency. Upload, lookup and commit remain disabled; Summary/Scope are explicitly unsaved and reset on project/year change or leaving the page.
- Wide-table containment requires both shrinkable grid/card items (`min-width: 0`) and `contain: paint` on each scroll viewport. In the observed 400px layout, paint containment reduced outer form scrollWidth from 789px to its 336px client width while retaining 2360px CRA content. Do not mask this by shrinking all columns.
- Small screens omit the sidebar and render related links inline. Shared quick-nav uses native keyboard buttons; normal input/date/textarea labels target native controls. New rating controls have one published-default value with immediate local editing, not duplicate Published/Draft displays or Confirmed badges.

## Exercised verification

- Latest new-page/Auth suite: **80/80 pass**; production build and changed-source ESLint pass. Full frontend suite: **2,207 pass / 17 skipped**, exit 0. The earlier date-sensitive nomination failure was not observed in this run; no unrelated date test was edited.
- Regression proof: 12 of 41 loader/creation/rating cases failed before the fixes; three annual-initialization cases failed before their fix. Removing PAP risk-project validation caused the intended isolation test to fail; restored source passed the full suite.
- Real browser: eligible cold/reload; legacy agency/category data still present; FMA ↔ Reassessment keeps year 2025; historical year clears local drafts and disables rating edits; show-all GET responses succeed; future year 9999 falls back to active 2026; contextual create prefill/Cancel; local dialogs, Escape/focus, collapse and keyboard scrolling.
- All 10 CRA columns and far-right Remarks reached with category controls visible. Desktop and 400px narrow layout reviewed; outer form does not scroll horizontally. Real project read returned nine PAPs, one in 2026 with blank remarks; no fabricated remark was substituted.
- No actual rating/Confirm/create mutation or persisted reread was attempted on shared DEV. Assigned-task initialization retains its existing possible In Progress transition. Browser keyboard/label/visual review is not a screen-reader/automated WCAG or Core Web Vitals certification.

## Release holds and rollback

Three parallel reviewers found no confirmed introduced Critical security issue. Required default-overwrite and missing-coverage findings were fixed. The final report retains the original specialist reports and distinguishes subsequent parent verification.

Production remains blocked by document association/annual clone policy, Existing Records, human approval, real write/authorization integration proof and dependency triage. The historical native lockfile audit reported 3 critical, 16 high and 5 moderate affected-package entries, not proven browser exploits. Existing SignalR credential-bearing logging and unkeyed M3 agency-loading races remain separately acknowledged risks.

Immediate UI fallback is the preserved legacy `/fm-reassessment` route. No upper data migration is needed because those fields were never persisted. Deployment rollback must identify actual release/previous artifact IDs before approval; none were created here. See the ticket ship report for trigger conditions, precise entry-point disable steps and target recovery times.

## User correction — published-first risk controls

The user clarified category row presentation: category on the left, a single borderless rating selector with its color indicator and Confirm on the right; no Published/Draft/Confirmed badges or visible category input label. Retained Figma nodes `33059:479078`, `33059:479738` and `33059:479756` were re-inspected. The agency footer retains its separate Control FM Risk Rating caption from the design; selectors retain accessible names.

The new control starts from `publishedRiskRating`, ignoring older unconfirmed drafts for its initial display. A local valid selection updates display immediately; Confirm waits until that value is persisted, unconfirmed and not saving. Success copies the saved root value into `publish`, sets the matching confirmation flag and resets the control to clean/disabled. Failures never falsely confirm. The shared service synchronizes raw records before refresh, blocks duplicate/shared-FMA writes and ignores late project/year callbacks. This prevents a fast Confirm from publishing a stale root value. Lifecycle completion remains after successful Confirm, not edit.

Browser evidence: category height 40px at a 1440px viewport, controls 12px from the right heading edge, zero visible category labels, agency/category-specific accessible name; controls remain visible at far-right Remarks in a 2360px table. Cold 400px layout keeps the document at 400px and CRA in its own scroll viewport. The signed-in browser role was read-only: persistence transitions were exercised through controlled service/control logic tests, not shared DEV writes. Four context-isolation tests failed before the callback guard and passed afterward. See [[M6 FM Reassessment Confirm Button State]] and the latest section in `tasks/1535931/ship-report.md`.

## Dropdown edit access and label correction

Actual main-world diagnostics found development actor JBJ absent from the authorization roster, which contained JKJ primary and VIB alternate; the header displayed a different FM member. These are observed project assignments, not constants or a new permission rule. The development eOps relaxation flag is off and remains unchanged. The page now supplies current projectNumber to the existing AuthService policy, matching other monitoring pages, without bypassing access. Two real-policy page regression cases failed before this fix; all six page access cases now pass.

Figma label presence is not determined solely by compact styling: category has no visible label; agency Control FM Risk Rating has a required label; Overall Control has no repeated field label; Overall Pre-mitigation Project FM Risk Rating has its own label. The reusable selector now exposes independent showLabel/required inputs and uses aria-labelledby plus aria-required for labeled variants.

All four menus were opened with the assigned FM development context and each offered High/Substantial/Moderate/Low. Local intercepted API fixtures exercised High selection, enabled Confirm, successful publication/confirmation state and disabled Confirm; the dropdown remained editable after Confirm. A rejected intercepted PATCH exercised failed-save safety. Core/test workflow writes were not sent to shared DEV. Cold 400px layout remained contained at document 400px and form 336/336px. See `tasks/1535931/ship-report.md` for current evidence and [[M6 FM Reassessment Confirm Button State]] for the historical contract.

## Full-box popup visibility correction

Native clicking exposed another defect beyond authorization: the bare Material select's styled border/padding did not open its panel, whereas the inner trigger did. The shared rating template now calls MatSelect.onContainerClick for the entire host. Material's own disabled/options safeguards remain in force. Compact CRA panels use content-based width rather than squeezing full labels and selection indicators into the compact trigger.

Verification used separate native browser windows rather than a tab the user had navigated to APFS. At 1440×802, top-left/bottom-right clicks on category, agency, overall and pre-mitigation boxes opened painted panels; every option was within the viewport, hit-testable and text-fit checked. Space/Escape also opened/closed every variant. Before-fix padding click kept aria-expanded false. Screenshot: `/tmp/m6-cra-open-panel-final.png`. Latest build and template lint pass; the last full-suite date failure remains unresolved and no full suite was rerun for this template-only fix. All smoke business writes were blocked.

## Actual-tab diagnosis and preserved access decision

Both actual open reassessment tabs were inspected without changing their identity or navigation. Both used `?user=JBJ`; the page's canEdit, direct AuthService check and every category's canEdit were false. Current-year state was true, pending was false and all four rating options existed. Both AuthService and the loaded project's fmStaffs agreed on JKJ primary / VIB alternate. This rules out a missing option list or a stuck save for those tabs: readonly was the expected policy outcome.

The user explicitly selected **keep current permissions**. No source, assignment, migration flag or access-policy change was made for this investigation. Earlier authorized-context click checks remain valid but do not establish editability for an unassigned actor. Review/edit must use a currently authorized FM context; the JBJ tabs remain readonly under the chosen policy.

## Latest user requirement — FM-team-only editing and visible disabled state

The user subsequently tightened editing to the current project's FM Team. New-page `canEdit` requires both canonical project update permission and the shared `FM_TEAM` assignee-role gate, plus Active Administration. Primary, alternate and existing Graph identity matching are reused without a new role classifier. Broad STAFF or migrated/PFFM access alone is not enough. This is a scoped new-page restriction, not a global Auth change or a nomination/header repair.

Upper local FormGroups, Summary and all editing buttons use real disabled state. **Year/show-all are read filters and remain enabled for viewers.** Disabled ratings are visually muted with a neutral background and not-allowed cursor; current-year creation buttons remain visible but disabled for nonmembers. Mutation callbacks reject readonly/historical events. Open document/reference dialogs close when permission is revoked; enable/disable does not emit phantom edits. Reading navigation, quick-nav, help and collapse remain usable. Original FMA and legacy reassessment were not changed.

Native authenticated browser evidence: JBJ cannot edit ratings/local drafts or open editing dialogs, but can change year/show-all to read data; collapse still works. JKJ primary and VIB alternate opened all four menu variants, entered local Scope/Summary text and used enabled document draft fields in the preceding permission smoke. Upload/Save remain unavailable pending storage contracts. Business writes and the assigned-task start were intercepted; no shared DEV mutation was performed. Original readonly screenshots remain historical evidence.

Seven of twelve access cases failed before the fix. Final new-page/Auth suite: 80 pass; full suite: 2,207 pass / 17 skipped; build/lint pass. Source/evidence: `tasks/1535931/ship-report.md`. This supersedes the earlier access-decision scope above while retaining [[M6 FM Reassessment Confirm Button State]] behavior and all UI-first persistence boundaries.


## Read filters and center-aligned control rows

The user clarified that Year and show-all must not be disabled for ordinary viewers: they select which data to read, not edit project state. Native JBJ interactions selected 2025 and then show-all=false; successful Core reads produced matching loaded project/year/filter contexts while edit access and all editing fields stayed readonly. This supersedes the earlier blanket-disable interpretation.

Year label, select and checkbox share a center-aligned desktop row using the existing shared field className hook. Rating labels sit above the horizontal select/Confirm row so labeled agency and compact category variants both center correctly; all nine rating pairs measured equal center-Y. At 400px, filters wrap without overflow (document 400px, controls 336px, CRA content 2360px).

Latest targeted access/rating suite: 35/35 pass; latest build and affected-source lint pass. Broader/full-suite results above are from the preceding permission change. Inspected screenshots: `/tmp/m6-reassessment-year-inline.png`, `/tmp/m6-reassessment-cra-centered.png`, `/tmp/m6-reassessment-year-inline-400.png`. No business writes, global style changes or legacy-page changes. See `tasks/1535931/ship-report.md` and [[M6 FM Reassessment Confirm Button State]].


## Draft review PR into dev — 2026-11-03

[PR #109498](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/109498) is a draft from `feature/1535931-fm-reassessment-revamp` to `dev`, linked to ticket #1535931 with Markdown scope/verification and two native screenshot attachments. Server merge status succeeded; auto-complete unset. Commits `d06a626f2` and `849028cd7`; no merge or deployment.

Rebasing onto newer dev exposed a semantic integration conflict: `currentActivityKey` classified the nested reassessment URL as original FMA. The shared activity fieldset then disabled its checkbox despite `input.disabled=false`. Explicitly exclude the new route from original-FMA applicability; preserve its own eligibility/FM-team policy and retain original FMA locking. One regression failed before the fix; final full suite is 2,382 pass / 17 skipped, production build and commit hooks pass.

Fresh native smoke proves JBJ can change year/show-all without editing, while JKJ can open all four risk choices. Business writes including assigned-task start were intercepted. PR screenshots downloaded with matching local hashes. Upper/Summary storage and production integration/human-review gates remain unresolved by agreement. See `tasks/1535931/ship-report.md` and [[M6 FM Reassessment Confirm Button State]].


## Supplemental design and storage review — 2026-11-06

Authenticated Figma MCP high-fidelity contexts and screenshots confirm upload dialog `31598:285760` and exactly three options at `31598:286176`: **FM Review Mission Report, FM Reassessment Report, Others**. The dialog has required agency/type fields and Upload Document versus Enter SharePoint link. Do not reuse all 19 original FMA types.

All 12 category headers in the two agency cards were inspected, plus the full agency render. There is no per-category New Mitigation Action; the intended action is at CRA section header `33059:479059`. Removal from the new implementation is planned T18, not performed in this investigation. See [[M6 Figma Design Inventory]] and [[M6 Frontend Layout Contract]].

Annual aggregate identity is project + `createdFrom='fm-reassessment'` + `year` in `core:fma`. Established properties: `dateOfFma`, `scopeMethodology`, `overallInherentRiskRating`, `overallControlRiskRating`, `preMitigationRiskRating`, `conclusionSummary`. Latest country/sector/entity/project-specific details are distinct from the annual saved Overall Inherent. Original FMA components/services must not be rebound to the annual record.

### Existing annual job does not copy content

`m6-functions/src/functions/job/timerStartFmReassessmentWorkflowsForNewYear.js` runs January 1 (`0 0 0 1 1 *`). `fmReassessmentAnnualWorkflowService.js` resolves assignments/due dates, cancels unfinished prior workflow and starts the deterministic annual workflow. The worker's definition-driven path creates workflow instances/tasks, not core assessment records. The separate assessment-copy timer covers country/sector/PFM-related assessment containers, not core FMA.

`initiateFmReassessment.js` is instead called on Processing→Administration. It queries all project FMA rows, lacks source-year/latest/destination filtering, assigns execution year, and rebuilds publish from top-level draft ratings with confirmation=true. It is not a safe annual carry-forward helper.

Actual Node execution with in-memory Cosmos/cache/Temporal boundaries requested a 2027 workflow, queried only `workflow:instance` and made zero core writes. Running the actual stage initializer against an original FMA plus a 2026 annual source produced two 2027 FMA rows, then six after a second call; a Low published/High draft source became High published/confirmed=true. This is isolated behavioral evidence, not a live DEV integration run. No dependency installation, suite/build or remote mutations were performed.

Annual content preparation must precede existing workflow cancellation/start, use explicit target year, preserve source history and avoid duplicate creation or overwriting an edited destination. Cancelling last year's workflow does not lock last year's core data. New upper drafts are currently FM-team-gated but not fully historical-year-gated; persistence requires both UI and server/rule isolation.

### Supplemental decisions — Q1–Q3 finalized

1. Documents project-wide; no annual association, metadata carry-forward or physical copy.
2. Copy published values only for confirmation-managed annual ratings; never promote an unconfirmed root draft.
3. Keep the carried official value confirmed, with target root/publish consistent; no fresh yearly confirmation or carried pending-draft state.
4. Copy named aggregate fields only versus agency/category CRA snapshots too; do not silently clone FMAP/fm-setup/PAP actions.

Existing Records retains its separate earlier contract gap. Updated vertical slices, dependency graph, acceptance and checkpoints are in `tasks/1535931/plan.md` / `todo.md`: T18 category UI; T17 annual preparation; T09 annual Scope/locks; T10 latest Inherent/annual Overall; T11/T12 uploads; T14 Summary/reference/audit; T16 final integration. [[M6 Project Workflows]] and [[M6 FM Reassessment Confirm Button State]] remain relevant.


## CRA risk-rating provenance

The new page delegates rating data/writes to `FmReassessmentService`; it does not derive a max/average from mitigation actions.

- Category: group `core:control-risk` by agency/category and read `publish.riskRating` from the **first response record** (`fm-reassessment.service.ts:319-331,485-516`). There is no standalone category-rating record. Visible action rows are deduplicated separately by actionPlanId/newest `_ts`, not used to choose that rating.
- Agency footer: `core:agency.publish.controlRiskRating` (`:579-595`); `arrayToObject(..., 'agencyId')` lets later response entries overwrite earlier duplicates.
- Overall Control and Overall Pre-mitigation: `core:fma[0].publish.overallControlRiskRating` and `.preMitigationRiskRating` (`:631-647`).
- Published helper has no root fallback by default; missing publication is empty. Category confirmation is an all-group check for any explicit false, not only the first record.

Category edit and Confirm also target the first risk record (`:1098-1113`). Edit writes root + confirmation=false; Confirm writes publish + confirmation=true. Inspected metadata propagates root risk/confirmation to related records; sibling control-risk filters in `control-risk:risk-rating.json` and `control-risk:confirmed-reassessment.json` lack year. These field rules do not declare sibling-publish synchronization; do not assume every risk row holds the same official snapshot.

Show-all defaults true and removes the year condition from **all three** rating sources, not just FMAP rows (`:215-226,340,438-454`). Consequently frontend representative selection can use other years or combine different source years. A selected-year snapshot contract needs rating identity independent of the action-list filter and protection against cross-year cascades. This is repository-source evidence, not verification of deployed rules.

Actual TypeScript service/helpers ran in Node with real RxJS and in-memory API/DI/signal seams. Seven read scenarios plus category edit/Confirm demonstrated strict-year selection, first-row rather than highest rating, response-order dependence across years, empty missing-publication state, and absent current-year CRA/agency values when only current-year FMA exists. Show-all can hide that missing-snapshot condition by reading older data. No real API/workflow effects or production source changes occurred.

**Q4 category scope is now approved:** user requires annual category snapshots. This closes the earlier whether-to-snapshot question, not the physical storage decision. The existing first-risk-row mapping above remains current code until cutover; proposed replacement is recorded below and in plan section 16.


## Original FMA Risk Rating column — source check

The original FMA Control Risk table still includes **Risk Rating**, id `control-risk:risk-rating`, as its third column (`control-risk-assessment.component.ts:94-108`). Its `editable` callback returns false; it is readonly, not removed. `buildControlRiskTableAttributes` retains it regardless of edit permission, and shared-table `displayedColumns` only excludes attributes with `show === false`.

The column's cells merge across each contiguous category via `getCategoryRowspan` / `shouldShowCategoryCell` (`:514-532`), so subsequent action rows in the same category do not repeat the rating cell. The agency rating field beneath the table is a separate control. This is distinct from the redesigned Reassessment category-header selector.

On 2026-11-09, an actual-source TypeScript/Node probe executed the FMA attribute factory, shared-table column selector and grouping methods: Risk Rating included at position three, editable=false, first grouped cell rendered with rowspan and later same-category cell suppressed. No authenticated application tab was available in the inspected browser, so live SSO UI/deployed visibility was not asserted. No application source or business data changed.


## Approved category snapshot storage

User approved annual `core:agency` with `categoryAssessments[categoryId]`, no new container. Each entry owns `riskRating`, `publish.riskRating` and `confirmedReassessment.riskRating`; logical identity project/year/agency/category. FMAP display reads the canonical latest published category, not the first risk row or plan/PAP copies.

The existing agency-record builder already includes projectNumber, agencyId, year and Reassessment source (`fm-reassessment.service.ts:699-715`). This keeps category ownership with agency/year, avoids coupling the official rating to the first action row and avoids putting all agencies' category writes on one FMA aggregate. Existing agency overall rating remains separate; original FMA source/UI is unchanged.

Separate container is justified if category assessments require independent document lifecycle, authorization/retention, substantial concurrent writers or category-centric queries. Without those requirements it adds provisioning/partition/mapping/cache/audit/copy integration. Mixing special category records into the existing control-risk action list is not the proposed reuse.

Implementation still needs selected-year assessment reads, latest-category FMAP resolution, guarded per-category PATCH/conflicts, validation/audit, initialization and all-caller cutover. Annual rollover remains published-only/confirmed; current production migration must separately preserve or explicitly resolve pending work, rather than silently applying the new-year reset policy. Do not clone actions or re-persist derived ratings into FMAP records.

Actual Node execution of existing `common-api-ts` nested PATCH-conversion helpers succeeded. It also reproduced the generic Core handler's shallow validation merge losing sibling category context on a partial map patch. This is a validation-view constraint, not evidence that Cosmos PATCH deletes sibling data. Actual Cosmos/rule/audit/concurrency integration was not exercised.

Category snapshot is the annual rating/publish/confirmation state, not a new immutable document per edit or a snapshot of every action/PAP row. Detailed proposal/tradeoffs are in `tasks/1535931/plan.md` section 16. No container, application code, PR or shared data was changed. Related: [[M6 Project Workflows]], [[M6 FM Reassessment Confirm Button State]].


## FMAP cutover and production backfill concerns

Two independent scouts traced frontend/document and backend/worker/reference ownership. These are repository findings, not deployed behavior or production-data audit.

### Canonical live versus historical reads

- FMAP live lookup: project + `responsible` agency + category; use `categoryAssessments[categoryId].publish.riskRating`, not agency overall `controlRiskRating`.
- Recommended latest means highest applicable assessment year with a valid publication for that category, not parent agency `_ts` changed by drafts/other categories/backfills. Pending confirmation does not hide an older official publication in the same entry.
- Historical Reassessment remains selected-year. Issued review/checklist/audit snapshots retain historical content; no blanket replacement with today's value.
- Read in batches and invalidate relevant agency-publication state; no reliable agency-publication→FMAP live badge/list refresh subscription currently exists.

### Do not drop shared rating fields globally

FSMA still actively binds `fm-setup:risk-rating` and `pap:risk-rating` (`fsma-basic-information.component.html:56-62,134-140`). FMAP obsolete persistence removal is type-scoped, not a container-wide field deletion. Keep shared field definitions/lookups, FSMA propagation, original FMA ratings and old audit decoding.

Known FMAP consumers/producers requiring migration:

- Raw detail `fmap-basic-information.component.ts:46-72`, shared `ProjectActionPlan`, setup/monitoring lists.
- FM-Setup/Validation reports, rating statistics, all-row Excel exports and backend data-validator required-field rules.
- Outbound `actionPlanMonitoring.js:29-44,128` reads raw PAP rating; keep its outward DTO key `riskRating` but derive FMAP value from agency category publication.
- Original FMA/manual/reassessment creation guards and spread-based payloads, setup completion→PAP and synchronization.
- APFS/AEFS worker promotions bypass frontend creation; embedded review items/checklist documents are separate captured-value contracts, not simply obsolete PAP copies.

Remove reference FMAP/sibling propagation only after all affected callers move. Non-Reassessment control-risk→FMAP branch is not automatically obsolete; original FMA-created FMAPs still use it. FMAP Setup is reachable before annual Reassessment snapshots exist, so future-project/category publication/bootstrap and explicit no-publication presentation are required as well as today's backfill.

### Backfill is a migration, not a raw copy

Group by project/year/agency/category; use publications, detect divergent sibling publications even when all confirmation flags are true, and report missing identity/year/evidence rather than choosing first/highest or action due-year. Never infer historical category values from current raw FMAP/PAP data. Existing target/user-edited snapshots must not be overwritten.

Annual rollover's published-only policy differs from a current-year production migration: recommended safe default preserves saved pending draft/confirmation alongside publication. Missing/conflicting draft/publication evidence is a reviewed exception, not auto-confirmation.

Existing `prd-migration/recreateFmReassessmentControlRisk.js` can delete migrated risks broadly and fabricates publication from raw setup values; it is not this migration. Existing `prd-migration/backfillFmReassessmentPublish.js` raw-promotes aggregate/entity values. Actual Node pure-helper execution demonstrated Low published/High pending becoming High published/confirmed in that operation; audit-aware helper execution preserved existing publication or recovered Low while retaining High pending. No live backfill was run.

A new runner needs dry-run by default, explicit environment/project/year scope, backup/provenance/ETag manifest, conditional missing-entry writes, bounded/resumable batches, cache/audit, semantic verification and tested rollback. Coordinate a legacy category-writer freeze for consistent source capture; target ETag alone is not cross-container atomicity. Do not physically erase old FMAP values/audit evidence in the initial backfill; cleanup is a separate approved step.

After canonical edits resume, legacy fields become stale: rollback cannot blindly restore old readers. Freeze/reconcile latest canonical publications under an approved recovery plan or forward-fix. No permanent raw fallback/double-write is the intended end state.

### FMA/PAM source-isolation risk

Worker `workflow-service.ts:3174-3184,3210-3234` publishes all project risk/FMA rows without original-versus-Reassessment/year scope. Outbound PAM `pam.js:48-60` selects latest `_ts` FMA publication. Annual rows must not become original PAM or be overwritten by original FMA publishing; cover this in cutover regressions.

Updated plan section 17 defines T19 canonical current-year path, T20 migration runner, T21 all FMAP consumers/initialization and T22 coordinated cutover. No production scan/conflict count/apply, application/reference edit, PR update, dependency install or suite/build in this analysis. Related: [[M6 Project Workflows]], [[M6 FM Reassessment Confirm Button State]].

## Imported-local baseline2026 dry-run — 2026-11-11

User authorized read-only localhost evaluation after importing data. Actual `GET http://localhost:7071/api/core/{fma,agency,control-risk}` returned524FMA,76agency and3,831control-risk records in exact Reassessment-source scope. No application code or production/business-data write. Report `/tmp/m6-1535931-baseline-2026-dry-run.json`, generated2026-11-11T04:38:30.513Z; this temporary local report is not a permanent apply utility or production backup.

All524FMA already have years2020–2026; literal baseline coercion overwrites497existing years.65agency records lack year.91category entries map to36existing scoped agency targets, whereas1,707category groups lack a target across728project/agency keys.40existing agency targets have no category source;184blank-category risks are skipped. Missing targets were reported, not created or sourced from original FMA.

Same-first-record policy remains unchanged: retain draft, publication and confirmation together, preserve response order/source IDs, never sort by year/latest/highest or aggregate flags.305groups have differing managed states;15are mapped to existing agency targets. This is actual imported-local evidence that old synchronization is not sufficient proof of identical publications.

Two mapped category sources fail the new managed-state invariant: E-051189-001/13292_1020389/funds-flow-and-treasury-management has Substantial draft, empty-string publication and true flag; E-055040-001/20227_1492516/financial-reporting has empty draft, no publication and false flag. Eight FMA records have confirmed=true for an absent draft/publication. No automatic repairs, raw promotion or confirmation.

Literal year assignment projects local FMA collisions for E-053290-002 (2025+2026) and E-056223-001 (two records already2026). These are not verified production duplicates; source provenance of any retained local test rows is unknown. The user's earlier no-duplicates statement remains a production-scope assertion, not a reason to suppress observed local projection conflicts.

Verification: original in-memory source hash unchanged; all91copied states exact; projection replay on a clone yields no further operations. Actual backend state validator, run offline with no Cosmos/HTTP dependencies, accepts590/600projected records and rejects the8FMA+2agency above. No date validation needed for this dataset. This is not authorization, live PATCH or storage proof. Core LOCAL full-fetch behavior was source-verified; paginated control-risk probe is unsupported400 and no allowlist change was made.

Apply is not approved. Normal annual Core PATCH treats year as immutable, so the future administrative migration cannot simply submit these year operations through that route. Review existing-year replacement, missing-target initialization and invalid states before apply; recheck ETags, retain manifest/backup and existing cutover/rollback gates. GETs may warm cache; zero business writes is not a zero-cache-activity claim. Related: [[M6 Project Workflows]], [[M6 FM Reassessment Confirm Button State]].

### Complete issue-review artifacts

User requested the full issue inventory after the dry-run. `tasks/1535931/dry-run-2026/issues.md` documents10issue/watchlist classes and includes all8invalid FMA and44invalid category sources, not only the10existing targets rejected offline. Ten adjacent CSVs contain497year rewrites,4collision rows,1,707missing-target groups,1,798selected sources,52invalid source/fields,108issue occurrences,1,213peer rows across305divergent groups,184blank-category rows,40agencies without category sources and21pending/No Data watchlist groups. Counts overlap across inventories and are not an additive unique-record total.

The selected control-risk source year differs from2026 in374groups, including8year1905 and119future-year sources; the meaning/cause of those source years is unverified and no year filter/order policy changed. Independent Python parsing of exact file pages validates all saved CSV row/column counts, invalid-code coverage, every invalid source ID and all report links. This documentation reuses the retained snapshot: no new Core API or production read/write, application code, apply or PR change. Related: [[M6 FM Reassessment Confirm Button State]].

### User-resolved FMA duplicate and next missing-target example

User confirms deleting one excess E-056223-001 FMA record in local and production; accept the same-project/same-year duplication as resolved without requerying. Deleted/surviving ID was not supplied. Preserve the original dry-run snapshot/CSV as historical evidence, not post-remediation counts. E-053290-002's2025+2026 records are a separate projected collision only under forced year2026 assignment, not the resolved existing same-year duplicate.

To explain the next issue, read local agency for E-052028-004 by project filter: GET200 returns an empty array. The retained control-risk snapshot has agency18591_1104363/accounting-staffing-policies-information-systems first source0a82960a-2cf3-4850-987f-bc67f9e8f618 with Substantial draft/publication and true confirmation, but no eligible agency target. Missing parent initialization is different from invalid risk state; creating Reassessment agency/year targets is a proposal, not approved/executed. No FMA rescan, production request, data write, application code or PR change. Related: [[M6 FM Reassessment Confirm Button State]].

### Approved missing-target/No Data/skip policies

User approves three migration rules: create missing Reassessment agency/year2026 targets and attach grouped categoryAssessments; treat exact empty-string ratings as No Data for later user updates, without inventing publication; skip control-risk records without category as erroneous migrated data. Same-first-source draft/publication/confirmation selection otherwise remains.

User explicitly selected confirmed=false for No Data publication. This is the approved exception to preserving source confirmation: retain nonempty draft, do not invent publication, normalize the confirmation flag to false only when no valid publication exists; keep the source confirmation for valid publication. Actual backend validator, executed offline on a cloned E-051189-001 agency/category candidate, rejects No Data/true409 and accepts No Data/false with the Substantial draft retained. The three policy groups and this edge are finalized; no normalization/create/write, new API request or production apply occurred. Policy approval is not a delivered utility or permission to apply production migration. Related: [[M6 FM Reassessment Confirm Button State]].

### Fill-only year policy supersedes forced2026 assignment

User proposes preserving existing year and assigning2026 only when missing; this is the recommended safe year rule, replacing the earlier all-record year coercion. Missing means absent/null/empty string; do not overwrite an existing year or clone old FMA into2026 as part of this operation. New Reassessment agency targets use2026. E-053290-002's2025 and2026 records stay distinct; its projected collision disappears without deleting either record. The user-resolved same-year duplicate remains closed.

Read-only in-memory year-policy preview on the retained pre-deletion snapshot reports0FMA year additions and65agency additions, with all existing years preserved and no replay year changes. Original source hash unchanged, no API/data write. This is not a full refreshed dry-run under all new policies. A retained old-year FMA remains historical and does not automatically supply selected-year2026 data; any carry-forward/create for2026 is a separate annual lifecycle, not implicit migration year rewriting. Original forced-year CSV is historical, not the current proposed apply plan.

### Refreshed full-rule dry-run V2

Fresh local source-only GETs06:37:39–06:37:40Z2026-11-11 return524FMA/76agency/3,831control-risk. Full planner applies all current rules: preserve existing year, fill missing2026, create missing grouped agency/year targets, same-first state, empty→No Data, no publication→confirmed=false, skip missing category. Plans0FMA year additions,8FMA flag normalizations,74existing agency updates including65year fills,728new agency records,1,798category entries and184skips. New parent overall controlRiskRating stays No Data, not category-derived.

Actual backend state validator accepts all1,328projected records, subject to explicit state-only harness limits:497historical-year clones temporarily use current year and728new clones have sentinel versions; auth/storage/concurrency not exercised. Actual FMAP lookup returns1,752unchanged publications and46No Data, no mismatches. First-source/nonempty draft/publication/valid-confirmation/year preservation passes; replay generates zero updates/creates/categories and source hash is unchanged. Six complete saved V2 CSVs independently parsed. Source control-risk normalization is only copied into snapshots, not a source update.

Readable evidence `tasks/1535931/dry-run-2026/issues.md`; full `v2-report.json` and six v2- CSVs beside it. Fresh API still returns both E-056223-001/2026 FMA IDs: keep the user's deletion confirmation, treat as reader/source alignment notice, do not allege failed deletion or delete another record. Ordinary snapshot-create validator rejects713/728preserved-publication seeds; the approved migration needs a trusted guarded write seam rather than normal POST/Confirm/PATCH. Year remains immutable through normal Core PATCH. No production request, application edit, API mutation, permanent runner, commit/push or apply; original release gates remain.

### Requested FMA recheck and plain-language create-guard explanation

Fresh user-requested GET2026-11-11T06:54:13.491Z returns524active FMA in source scope, no missing years, and both E-056223-001/2026 IDs9e26b8c6-4b35-46ef-b873-c7e2f4193cdf/d7e39320-5ff7-4c02-92ee-e426e1fc68a6. Accept user-reported deletion without alleging failure; alignment cause remains unknown. Runtime proof: func38967/7071, feature Node worker39018/current worktree and actual established sockets toIPv4/IPv6 localhost8081. Inspected Core database is core/container fma; annual-source GET bypasses Redis. No production read or deletion.

The second notice is not invalid migrated data: ordinary user creation must begin draft/unconfirmed, whereas migration restores already-published state. Actual offline create-validator example accepts draft Substantial/no publication/false but rejects same rating with publication Substantial/true400. No HTTP POST/auth/write exercised; no need to re-confirm hundreds of legacy records. Implement a separately approved guarded migration writer, not a user-flow guard bypass. Evidence `tasks/1535931/dry-run-2026/fma-recheck.json`, explanation at top of issues.md. No application code, mutation, permanent apply runner or PR change.

### FMA clean and deployable e2e-tool migration approach

Latest requested local GET2026-11-11T07:05:53.560Z returns523active source-scoped FMA,0duplicate project/year and0missing years. E-056223-001/2026 only retains9e26b8c6-4b35-46ef-b873-c7e2f4193cdf; prior reader-alignment notice is now resolved. Fresh FMA-only projection finds8approved No Data flag fixes, no year additions/blocking state issue. Evidence `tasks/1535931/dry-run-2026/fma-latest-check.json`; not a new full agency/control-risk or production scan.

User plans to deploy a utility and invoke it through e2e-tool. Recommend a distinct migration op, proposed migrate-fm-reassessment-snapshots, registered under existing POST migration/{op}, a prd-migration domain service and complete e2e Migration form/adapter/result path. Direct Cosmos writes preserve trusted legacy publication without ordinary Core create/Confirm. Existing backfill-fm-reassessment-publish is unsuitable: actual offline helper promotes High draft/Low publication/false into High publication/true.

Implementation guards: dry-run true in both UI/server and target/env confirmation; source-scoped fill-only defaultYear; production dry-run plus backup and one-project verification; bounded HTTP batches/resume despite20minute host timeout; pinned first-source/version and conditional create/patch; cache/audit receipts and rollback protecting later user edits; matching feature reader/Core/reference/worker rollout. Keep keys server-side. The internal helper uses jwt.decode and does not verify token signatures; truthy LOCAL including `"false"` bypasses the helper. Require deployed gateway/EasyAuth JWT verification and LOCAL unset before prod apply. No gateway JWT config found in searched tf-conf/pipelines, not proof of missing deployed security. No production request, API mutation, utility implementation, auth edit or deployment performed. Plan section19 records complete vertical path; business migration rules unchanged.

### Explicit standalone, one-call migration contract

User clarifies this is a completely new utility, unrelated to old migration utilities, and one e2e-tool apply call must finish the entire approved scope. No manual per-project/per-batch calls, continuation-token handoff or required multi-phase production invocation. Shared Cosmos/cache/audit/auth infrastructure is not a legacy migration algorithm and may be reused.

The same request must perform fresh preflight, backup, all migration writes, cache/audit refresh and readback verification, then return created/updated/skipped/failed counts and errors. Pagination/batching remains internal. Optional dry-run and safe accidental rerun do not mean the operator must call twice; no mandatory production pilot then full run. This supersedes the earlier operator-resume/pilot suggestions. One call is not a global Cosmos transaction; retain explicit partial outcomes and backup. Verify actual HTTP/APIM execution time before release rather than silently replace the requested contract with background jobs, polling or Temporal. No implementation, invocation, production read/write or changed business rules in this clarification.


## Standalone one-call migration implemented — 2026-11-11

User subsequently authorized implementation. New planner/runner live in `m6-functions/src/services/prd-migration/fmReassessmentSnapshotsPlan.js` and `migrateFmReassessmentSnapshots.js`; strict operation `POST /api/migration/migrate-fm-reassessment-snapshots` and a separate e2e Migration option are complete. Default dry-run; `{"dryRun":false}` performs the full approved scope in one request, without old migration algorithms, manual cursors, mandatory dry-run token, background polling or Temporal.

Approved exact source/agency-type filter, fill-only2026, same-first legacy draft/publication/confirmation, No Data normalization and missing-category skips are preserved. Existing canonical categories remain byte-for-byte equivalent JSON state, including sparse entries. Complete raw, version-checked before images are journaled before any core write; IfMatch/create, source pins, acknowledged/unknown outcomes and conservative side-effect recovery prevent silent clobbering.

Fresh new-service imported-local dry-run09:33:08.683Z took718ms:8FMAupdates/74agencyupdates/728creates/1,798categories/184missing-categoryskips/0conflicts/0writes. Full report including184IDs: `tasks/1535931/dry-run-2026/standalone-utility-dry-run.json`.

Real isolated native-browser/Functions/Cosmos/Redis apply made one POST in13,539ms:834creates/12updates/2,519categories/846backups/audits/cache/readbacks,0failures. Separate synthetic LOCAL actor scenario verifies token actor and ignores impersonation header; this is not JWT-authenticity proof. Replay was mutation-free. Across847targets, conditional rollback restored12existing records/deleted835created records, refused stale ETag412, restored full business metadata and independently checked Redis12restored/835removed entries. Owned services/page/fixture namespaces were subsequently removed; user7071/page were not changed. Evidence: `standalone-utility-smoke.json`.

Three focused suites134tests, scoped lint/format and e2e typecheck/build passed;2outcome-mutation assertions failed under inversion and passed after source restoration. Parallel code/security/coverage findings closed. Positive actor persistence remains runtime proof rather than a permanent HTTP assertion.

**Implementation handoff GO; production execution NO-GO until operator checkpoints.** No deploy/push or imported-source/production apply. Verify deployed JWT/origin protection, actual gateway lifetime, matching Core/reference/readers and edit window, plus audit-container access/retention. Full raw backups inherit audit permissions. Functions README contains conditional rollback procedure and15-minute objective, not measured production RTO. See `tasks/1535931/ship-report.md` latest standalone section. This supersedes prior “not implemented” status, not earlier production release gates. Related: [[M6 Figma Design Inventory]].


### Local7071 operation availability fixed — 2026-11-11

User reported404 `Unknown migration operation: migrate-fm-reassessment-snapshots`. Process cwd proved7071 was running the older temporary ticket worktree, while implementation was in root checkout. Synchronized only the two new migration services and registry/import/wrapper into the active worktree, preserving settings, branch and its distinct Cosmos patch helper. File watching picked up the change without manual restart. Actual same-URL explicit dry-run returned200/success:true in804ms,0conflicts/failures/writes and the same8/74/728projection. Three synchronized files pass Node syntax checks. Evidence: `tasks/1535931/dry-run-2026/standalone-utility-live-7071-check.json`; Functions README now documents this worktree trap. Supersedes prior7071-not-updated status only; no imported-source/production apply or deployment/push.


### Standalone utility published — 2026-11-11

User authorized pushing all ticket code. Existing Functions draftPR110417 now includes exactly9utility/source/test/e2e/runbook files at440444c8a976c48b735ca3a970d7b5f507885a38, normally pushed from its feature worktree. Unrelated ML/FM-team baseline additions, APFS/audit, settings, dependencies and root-prd ancestry excluded; active feature helper differences preserved. Integrated133tests/3suites, scoped gates, e2e build and normal hooks pass; root134had one unrelated baseline test not transplanted. Existing Vite envFile warnings retained.

Azure11:34:42.085Z verifies all4Active/draft/dev/ticket-linked/no autocomplete and exact Markdown descriptions. Frontend109498/c2fb40ce3, worker110416/e5592e3 and reference110415/a49d5a9 source commits unchanged because their code was already published; descriptions clarify runner implemented versus unperformed Apply. Fresh7071dry-run200/success:true/0conflicts/failures/writes after push. Evidence tasks/1535931/publication-2026-11-11.json. No merge/deploy/imported-source or production Apply; production gates remain. Related: [[M6 Internal Dev Caller Authorization Helpers]].


### Independent aggregate Confirm feedback — local fix2026-11-11

Overall Control and Overall Pre-mitigation Confirm buttons still shared the annual-record saving flag. Two failing logic regressions also showed that enabling the second button alone would leave a silently ignored click. New-page facade/template now separate field feedback from the shared ETag mutex: queue explicit Confirm against its captured persisted draft, publish on the next canonical version, cancel on a new edit/different readback/error/project-year change. Explicit refresh/error safety remains; CRA, legacy layout and backend persistence unchanged.

43focused and182related tests pass; scoped lint/format/ng build pass with existing warnings. Native isolated Chromium smoke uses the production aggregate control nodes and actual facade/shared service with in-memory API, showing untouched sibling enabled during a save and both confirmations ordered by V1→V2→V3 with correct final publication/flags;1smoke/0failures/0console errors. Owned app session needs SSO, so no authenticated project/API proof claimed. Both4200listeners run changed rootm6; no user runtime restart/data writes. Temporary spec/config/service/tabs removed. Evidence tasks/1535931/confirm-feedback-2026-11-11.json. Three-file fix remains local/uncommitted/unpushed, previous PR source commits unchanged. Related: [[M6 FM Reassessment Confirm Button State]].


### Confirm fix published to existing PR — 2026-11-11

User authorized publication. Frontend draftPR109498 advanced normally c2fb40ce3→35d4d1a32e4dba3477efd4a67e88510a3e7b7193, exactly3files/214insertions/14deletions. Only two pending bindings carried inside the template; newer root loading-message removals, context/APFS/audit/environment/history excluded and preserved.

Integrated182related tests, production build/scoped checks and normal hooks pass; existing warnings/full-suite limitation retained. Azure13:47:41.583Z verifies exact source/Markdown description, Active/draft/dev/ticket1535931/no autocomplete. Prior isolated browser proof is not authenticated API proof. Evidence tasks/1535931/confirm-feedback-publication-2026-11-11.json. No merge/deploy/runtime restart/data write; supersedes local-only status, other PR sources unchanged.


### Root checkouts synchronized, unrelated work archived — 2026-11-12 local

User selected clean synchronization rather than restoring unrelated edits. Rootm6 now feature35d4d1a32; rootm6-functions now feature440444c8 instead of prd. Only intentional frontend environment changes remain (runFunc/M3localhost); ignored Functions settings exactly preserved. Reference/worker unchanged and clean.

Gitstash-u snapshots6601e8c2aadede63ca4474998e531906fc049165(frontend19files) and4e8176fda657b63e1d94ab3ec300442351dacd36(Functions16files) retain all tracked/untracked work, including APFS/ML/audit/loading edits and duplicate published code. Durable refs/backups/1535931-local-sync-20261111T195647Z protect both. Old frontend723d02b81/three local commits retained on backup/1535931-local-before-sync-20261111t195647z. Recover selectively/on original-base worktrees, never blind stash-pop onto the new source.

Existing API worktree detached at unchanged440444c8; same process listeners, no manual restart. Root ng build passes; actual7071dry-run200/zero writes. No reset/clean/deletion/remote push/PR change/merge/deploy/Apply. Manifest/recovery commands tasks/1535931/local-sync-20261111T195647Z.json. This supersedes earlier root-divergent/dirty-worktree observations, not archived history. Related: [[M6 Local Fixture Refresh]].


### Success copy removed; missing snapshot is not a conflict — 2026-11-12 local

User requires mockup fidelity: removed `All assessment changes saved.` and `Changes are saved automatically.` from the new page's two templates, including the empty success box. Saving/error/retry/unavailable states and persistence logic are unchanged. Root build passes with existing warnings; isolated Chrome rendering of the production template fragments verifies saved/saving/error/missing transitions, not authenticated transport. Fixtures removed; changes local/unpushed.

The separate annual-snapshot warning currently conflates missing, duplicate and malformed records. Recent UI logs identify E-053262-001; read-only local API shows its reassessment record has year2023 and no2026snapshot. Preserving existing years during migration leaves this state intact. Do not describe this evidence as a duplicate or failed save, relabel2023, or fabricate a2026snapshot. Related: [[M6 Local Fixture Refresh]].

### Empty year creates its record on first edit — 2026-11-12 local

User confirms missing annual data is normal, not an error. New-page Scope/Inherent/Summary controls no longer depend on an existing record; auth/current-year/loading/context guards remain. A completed empty GET permits the first edit to POST a sparse unpublished draft, read canonical id/ETag and serialize queued upper/rating PATCHes. Load/history never create records; GET/POST/readback failures require explicit retry, while duplicate/invalid records remain errors. No auto-copy from2023 or year relabeling. This supersedes the prior missing-snapshot warning, not the migration's existing-year rule.

156related tests pass (1legacy pending); build/scoped checks pass. Native actual-control/facade/shared-service smoke with in-memory API passes1spec:1POST/1queued PATCH, Scope/Summary/Inherent values survive year round-trip, publication stays empty, non-FM fields disable while Year stays usable. Not authenticated API proof; no business writes. Temporary harness removed; changes local/unpushed. Related: [[M6 FM Reassessment Confirm Button State]], [[M6 Local Fixture Refresh]].

Failure-path follow-up consumes the empty-read proof before POST: a background/show-all refresh cannot silently clear a create/readback error and replay the draft. Both failure-stage regressions fail before and pass after this guard; final156related tests/build/scoped checks pass (artifacts1399/1401). User must explicitly retry after ambiguous creation failure.

### Local agency-reference mismatch and text debounce — 2026-11-12 local

Control FM Risk Rating creates a missing annual core:agency risk snapshot, not an M3 agency. E-050394-002/project1026374 had7valid M3:7072 partners absent from LOCAL=true authorization's reference:agency-partner Redis source. Verified full canonical M3 rows and inserted7with HSETNX into loopback6379 only; hash1→8, no overwrites. Actual membership helper403→allowed for these IDs, foreign ID stays403. No backend/auth/role/snapshot/production change. LOCAL m6Merged/getReference still read missing Cosmos reference data rather than this Redis path; a cache flush needs reimport/sync. Related: [[M6 Local M3 Redis Import]], [[M6 Local Fixture Refresh]].

New-page Scope/Methodology and Executive Summary now debounce network writes500ms while optimistic values remain immediate. Discrete date/Inherent changes flush buffered upper fields; rating/Confirm do not wait or prematurely flush text on their responses. Timer canceled on project/year reset/destruction; explicit retry bypasses it using a fresh canonical ETag.6red→green regressions,57focused/162related tests pass (1existing pending), build/scoped checks pass. Native actual-control in-memory-API smoke shows no calls while typing, first POST501.1ms after final input, one queued PATCH and correct unpublished final values;1spec/0failures/0captured page errors. Not authenticated transport proof; temporary runner removed, local/unpushed.

### Autosave follow-up pushed to existing draft — 2026-11-12 local

Frontend PR109498 normally advanced35d4d1a32→d251e960f3847412342a85ec0229beb3f29f3462, exactly7files/401insertions/93deletions: sparse annual first-save,500ms debounce, empty-year editability and mockup-only status copy. Normal ESLint/Prettier commit hooks pass; prior162related tests(1legacy pending), build/scoped checks and native in-memory proof retain their transport/full-suite limits.

Azure21:33:00.187Z verifies exact source/Markdown description, Active/draft/dev/ticket1535931/no autocomplete. Root matches origin; only intentional frontend environment.development.ts remains dirty. Functions440444c8 clean/no new source push, companion PRs untouched; reference cache repair stays local data. No force push/merge/deploy/Apply. This supersedes prior local/unpushed statements for these changes. Related: [[M6 Local M3 Redis Import]].

### Snapshot creation flow verified — 2026-11-12

Feature source has two creation mechanisms: published-baseline preparation and sparse draft creation on first authorized edit. Loading a missing project/year alone does not write or report an unavailable snapshot.

- Storage: one annual `core:fma` per project/year; one annual `core:agency` (`type: fma`) per project/agency/year, with category rating states embedded in `categoryAssessments`. All are scoped by `createdFrom: fm-reassessment`. No separate category container; this operation does not clone documents, PAP, or entire control-risk rows.
- Published preparation: original FMA official publication seeds the current year in both Functions task-response and Temporal V2 publication paths. An M3 project transition into Administration also calls `ensureAnnualSnapshots`. The January 1 timer prepares annual snapshots before separately reconciling/starting that year's workflow.
- Carry-forward prefers the latest earlier annual source, falling back to published original FMA. Managed overall, agency and category ratings copy only published values into both the editable value and `publish`, with confirmation true. Categories can use their latest earlier publication independently. Scope/date/Inherent/Summary are plain fields without independent Confirm: a prior reassessment supplies their latest root values; original FMA supplies published values.
- Existing destination snapshots are preserved. Official original-FMA publication may initialize missing category keys but does not replace existing ratings/aggregates. Preparation iterates existing source `core:agency` FMA rows, not every M3 partner; a missing agency snapshot can still be created on first edit.
- First-edit creation is intentionally different: POST only the selected annual draft fields, `publish: {}`, and false/unset confirmation; no hidden copy from an earlier year. Returned ID is re-read for canonical identity/ETag; subsequent writes use conditional PATCH. Text Scope/Summary debounce 500 ms; risk selection and explicit Confirm do not share that text delay.
- Confirm explicitly publishes the persisted draft and sets that field's flag true. Snapshot autosave itself does not start Temporal. Editing is restricted to authorized FM Team/current year/Active Administration, with agency membership and duplicate/ETag checks.

Read-only builder demonstration: 2026 overall draft High/published Moderate becomes 2027 Moderate in root and publish with confirmation true; an agency category follows the same rule, while a different published agency rating remains independent. Both source objects remained unchanged. No database write, timer invocation, workflow start, migration Apply, or deployment was performed.

Sources: Functions `fmReassessmentSnapshots.js`, `fmReassessmentAnnualWorkflowService.js`, `timerStartFmReassessmentWorkflowsForNewYear.js`, `initiateFmReassessment.js`, `core.js`; Angular reassessment facade/shared rating service. Worker PR110416 commit e5592e3 was read remotely (root worker checkout is dev): `workflow-service.ts` invokes `FmReassessmentSnapshotsService.seedPublishedFmaSnapshots` after original FMA publication. This describes feature-branch source, not verified production rollout.

### Draft autosave and ETag concurrency clarified — 2026-11-12

`_etag` is Cosmos's opaque revision of a whole document, not a year, confirmation flag, permission or exclusive edit lock. A draft is already persisted in the same annual record as its separate published fields.

The first sparse POST returns only the record ID; the facade therefore GETs that ID, verifies the saved identity/fields and obtains `_etag`. Later PATCH requests send that exact value as `If-Match`; successful PATCH returns the canonical record/new ETag, so another GET is not required after every successful change. Edits arriving while the FMA request is active remain pending; success merges those unsent edits over the response and flushes the next write with the refreshed revision.

Backend `validateSnapshotPatch` rejects missing/wildcard If-Match with428 and stale revisions with412. `patchRecords` also enforces the ETag as a Cosmos atomic filter predicate plus access condition, closing the race after the initial server read. Two users starting from one revision cannot both write against it; even distinct fields conflict if they belong to the same document.

On a failed FMA save the facade retains pending values and blocks background flush. Explicit retry re-reads the current record, overlays the pending fields and attempts a conditional write. This is not automatic semantic conflict resolution or a three-way merge: retrying a same-field local edit can replace the other user's latest value. Source: facade334–370,412–440,455–590; core544–577; cosmos173–191.

Exercised the real pure validator without database writes: absent header428, stale header412, matching header accepted the Scope patch; input object remained unchanged. Confirm remains a separate business operation that uses concurrency protection too.

### Explicit FMA conflict choices implemented locally — 2026-11-12

User approved replacing ambiguous conflict Retry with **Load latest data** versus **Save my changes** for annual core:fma. Generic failures still retain Retry save. HTTP412 and concurrent-create409 retain drafts and pause background writes; both failed/queued overall rating choices remain visible through reactive pending projections.

Load latest validates the fresh project/year/ETag before discarding pending fields, ratings and queued Confirm; then canonical state and dirty Context/Summary controls reset via a dedicated revision. A failed/malformed fetch keeps drafts and conflict; zero rows clear the old snapshot and only the next edit can sparse-create. Save my changes refreshes and conditionally PATCHes pending fields only, never auto-publishes/confirms. Repeated conflicts remain explicit; project/year changes cancel obsolete recovery. This is not semantic merge or durable browser draft storage.

Two agents owned UI and regression slices; main integrated services. Native browser used real Page/Context/Material controls and facade/shared service with in-memory API because a new actual localhost tab redirected to SSO. Verified discard resets dirty Scope/Summary without writes; explicit save uses SERVER-2 and preserves an unrelated server Scope; repeated risk conflicts keep High visible and save it while published Low remains unchanged, with zero lifecycle completions and zero final page errors. Mobile390px action geometry fits and keyboard Enter activates Load latest. Disposable runner/files/tab removed; no project/production writes.

Scope: agency/category recovery unchanged; backend auth/current-year/atomic ETag untouched. Local commit9d2cebafd follows previously published frontend d251e960f;11files/472insertions/55deletions, normal ESLint/Prettier hooks pass. Final235related tests pass with3pre-existing disabled legacy suites; production build/scoped checks pass with existing bundle/CSS/Moment warnings. No push, PR update, deployment or authenticated project writes.

Publication follow-up: user-authorized normal push d251e960f→9d2cebafde00b15e6c03ae938bdd3216ea74e9b9 reached existing frontend PR109498/dev. Azure readback verifies exact source and Active/isDraft=false; draft state changed between the pre/post reads, and no PR metadata was written by this action. Environment remains excluded; no force push/merge/deploy/data writes. This supersedes local/unpushed status for conflict recovery.

### Original upload filenames with duplicate errors — 2026-11-12

User removed the unique-name requirement. New Reassessment direct uploads and copied SharePoint files retain their original names under Administration/FMA. Removed UUID generator/session resolver and obsolete unique-name tests; preserved legacy display-name decoding without renaming stored files.

Dialog now supplies its persisted project documents to the existing FMA upload widget. Shared filename validation accepts a supplied display filename for legacy UUID-backed references, checks case-insensitively before upload/copy and displays the same **File already exists.** error. Save stays disabled after failed direct uploads. A fresh name clears the inline error and can save metadata.

Risk addressed: Graph PUT defaults to replacing existing content, so post-upload validation alone could overwrite an original FMA file. Reassessment alone opts into `@microsoft.graph.conflictBehavior=fail`, propagated through real SharePointService for both upload/copy. HTTP409 remains an error, not a successful file/metadata result. Other upload clients keep their transport default; metadata type, folder, scope and auth unchanged. Official source: https://learn.microsoft.com/en-us/graph/api/resources/driveitem?view=graph-rest-1.0#instance-attributes .

Proof:3regressions failed before;407related tests pass with3pre-existing disabled. Production build/scoped ESLint/Prettier pass with existing bundle/CSS/Moment warnings. Native actual MatDialog/widget/file input and SharePointService used in-memory Graph/Core: legacy duplicate causes0requests, storage409 preserves original contents and disables Save, Accepted.pdf keeps its name and saves exact metadata;0uncaught page errors. System ChromeHeadless failed to connect; managed Chrome150 attached to the unchanged Karma suites, completed TOTAL407/exit0 (disconnect logged during server shutdown). Temporary files/spec/config/runners/owned tabs removed. No live SharePoint/production writes, push or deployment.

Published `7d93fe4f84de2dfdb4af5bb12b8dae596afaa784` in draft [PR 111003](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111003), `fix/1535931-reassessment-document-duplicates` → `dev`, linked to #1535931. PR 109498 was already Completed; confirmed only this one new commit is ahead of current dev before normal push. Azure readback verifies Active/draft, exact source SHA and 15-file scope; environment/local settings excluded and preserved. No force-push, deployment or real data writes.

### Agency document soft-delete rejected as immutable identity — 2026-11-13

Diagnosis only, no source changes or data writes. `ReassessmentDocumentService.remove()` sends `set /deleted = true` via `updateCore('agency-doc', ...)` (`reassessment-document.service.ts:83-105`). Core PATCH calls `validateReassessmentDocumentPatch()` for documents with type fm-reassessment (`m6-functions/src/functions/core.js:802-806`).

The helper's mutable-field whitelist contains agencyIds, documentType, link, originalLink, sourceType and uploadedDate, but omits deleted (`fmReassessmentSnapshots.js:566-587`). Thus legitimate soft-delete reaches the generic HTTP400 `Document identity is immutable` rejection even though id/projectNumber/type are unchanged. Replayed the real exported helper with a valid synthetic document: `/deleted=true` produces that exact400; changing only documentType succeeds and preserves id. Module loaded with dummy localhost COSMOS_ENDPOINT; no database/network calls or document deletion. An initial replay lacked that required import-time endpoint and failed before validation; the configured replay reached the actual guard.

Required correction: permit the legitimate boolean soft-delete operation while retaining immutable identity, project/FM-team authorization and rejection of unrelated or invalid patch operations. Existing UI intention is to remove document metadata from the Reassessment list, not delete the SharePoint file (`reference-records.component.ts:195-199`). This diagnosis does not claim a deployed fix.

Related: [[M6 Processing FMAP Setup Risk Rating Source]].

### Document soft-delete fix implemented locally — 2026-11-13

User authorized the correction. Added deleted to the existing document patch whitelist, restricted to boolean true; existing top-level/operator/document validation remains. Identity changes, nested paths, invalid values and restoring false stay rejected. Core authorization and SharePoint behavior unchanged; no frontend/schema/reference changes.

Existing Core handler tests reproduce primary/alternate400 before fix and now prove successful persisted deleted=true plus removal from filtered GET, while preserving identity/link. Viewer soft-delete403 and invalid/identity-changing batches400 keep records/audit unchanged.40related tests across3suites pass. Actual exported-validator standalone smoke confirms accepted deletion and rejected restoration/non-boolean/nested/identity changes with0database writes. Syntax/scoped ESLint/production-helper Prettier pass; package has no build script. No real document deletion, push or deployment.

Full Functions run:253passing suites/3242passing tests,18skipped (1suite skipped). Guard inversion is killed by all4invalid-value cases; restored guard gives40related tests passing again. Local commit `d36e130e` contains only the helper and existing Core regression file (44insertions/1deletion); normal related-test/ESLint/Prettier hooks pass. No push/deploy. Runtime limit: retained Functions host38967 has cwd under temporary ticket1535931-functions-e_my1pw6, not the main source checkout; its validator file is absent at that cwd. Did not modify/restart that pre-existing host or claim that localhost7071 loaded this commit. Source-level direct smoke and Core-handler tests used isolated in-memory data.

### Soft-delete fix published for bug1551268 — 2026-11-13

User requested a separate PR into dev for [bug1551268](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1551268), titled “[SIT] SovOps M6 Wave 1 Enhancements: FM Reassessment: Unable to delete the uploaded document”. Created Active/non-draft [Functions PR111051](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111051), branch `fix/1551268-reassessment-document-delete` → `dev`, with unchanged `d36e130e554778ab0a82e8687d7a113d969499d6`.

Fetched dev and confirmed exactly one new commit/two files before normal push. Azure readback verifies exact source, helper+Core-test-only scope, ticket1551268 association, Markdown description/test evidence/rollback and no autocomplete. No frontend/environment/reference changes, force-push, merge, deployment or live-host restart. This supersedes local/unpushed status only; existing isolated3242-test/40-related/runtime-smoke evidence remains unchanged.

### Shared FM Reassessment bug query access — 2026-11-13

Verified access to [FM Reassessment bugs](https://dev.azure.com/asiandevbank/itd-sovops/_queries/query/19181637-07f5-4f5c-b090-c40b471515a3/), path `Shared Queries/M6/FM Reassessment bugs`. Saved flat query filters the project/title prefix and ChangedDate within180days, without excluding resolved/closed states; ordered by severity. Returned23IDs; explicit-field batch retrieved all23, including populated Microsoft.VSTS.TCM.ReproSteps, severity/assignee/state/comment-count metadata. Observed states:19New,2Resolved (1551194/1551268),1Closed (1551272),1Pending Clarification (1551757); these are a dated snapshot, not permanent status claims.

ADO-tool gotcha: get_batch without an explicit fields list returns a minimal projection, not all work-item content. Initial absent description/repro/severity/comment fields therefore did not mean the tickets lacked details. Explicitly request System.Description, Microsoft.VSTS.TCM.ReproSteps and other needed fields. All23here have repro steps, rather than System.Description. No comments or embedded screenshots/attachments opened in this access check, and no bug/code/PR changes were made.

### Assigned TODO bug batch: decisions and verification checkpoint — 2026-11-13

User authorized seven parallel implementation slices for the19New/BoardColumnNew tickets assigned to Hoang Nguyen. Existing resolved/closed/other-assignee tickets are excluded. Integration lives in `/tmp/m6-fm-qa-bugs-20261113`, separate from the user's dirty frontend checkout. Full repros/comments and31screenshots inspected; no ticket states changed.

-1551107: exact QA Complete Setup was enabled; user accepts no longer reproducible. Evidence-only, no speculative validation change or empty PR.
-1551455: user chose latest published **original FMA**, not annual selected-year ratings, for the two inherent overall rows. Control description is `—`; project description is published conclusionSummary. Missing publication remains No Data; country/sector sources stay latest.
-1533387/1551445: original FMA control-risk rows without publish are visible as current-year source baseline; a full published row takes precedence when present. No live original fallback into history, annual confirmation changes, seeding, writes or backfill. Native DEV10014924-000 shows all15original risk rows and the existing10linked FMAP setups. REG1533387still awaits user SSO; do not claim its separate FMAP repro verified.
-1551434 is **document-row** agency chips, not Scope agency selection. Real component tested against actual GET data with isolated503failure then200retry: selection3→3→2. Same-instance writes serialize; failed writes retain persisted selection; overlapping document reloads preserve successful newer agency changes. Backend agency-doc has no conditional ETag contract, so no fake frontend If-Match protection is claimed.

Native verification serves only local frontend assets at the authenticated DEV origin, leaves normal authenticated GETs intact and blocks business writes; simulated writes are explicitly in-memory. This avoids modifying CORS/environment or copying credentials. Production build/scoped lint and2761Angular tests passed (17existing skips) at this checkpoint. Cold direct creation then exposed missing canonical project-team permission initialization, despite mocked tests passing; fix and reverify before publication. Keep genuine project/year/viewer guards; do not enable the picker by bypassing authorization. Related: [[M6 FMAP Complete Setup Ticket 1551107]].


## Assigned QA publication and REG blocker — 2026-11-13

| PR → dev | Trạng thái | Phạm vi |
|---|---|---|
| [111095](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111095) | Active, non-draft | 12 lỗi UI, navigation, document agency selection |
| [111094](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111094) | Active, non-draft | 1551455, 1551762: published original-FMA context và future date |
| [111096](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111096) | Active, **Draft / REQUEST CHANGES** | 1533387, 1551292, 1551445, 1551456: source/creation; chưa được ship |

Full integrated suite trên fetched dev c73db448e: 2770 SUCCESS / 17 existing skips, process exit0. Ba standalone production builds pass; UI build chạy lại sau CSS-only specificity fix cũng pass. Normal commit hooks/scoped checks pass. Native DEV preview dùng local assets trên authenticated DEV origin và actual GETs; business writes bị chặn, document PATCH503→200 là in-memory, không phải live persistence. Đã exercise cold-link FM-team context, description503→Retry→radio selection, breadcrumb/year/user round trip, agency removal/re-add, keyboard dialog focus trap/Escape, và future-date pointer rejection. Material date cell dùng aria-disabled/class, không phải native button.disabled. Navigation heading sau scoped :host specificity fix là 12px/20px, không overflow. Initial/CommonJS/style budget warnings có sẵn; không tuyên bố dependency-CVE clean hay WCAG certification. Không đổi env/schema/dependency, không merge/deploy, không apply data repair.

REG SSO đã hoàn tất. Trên project 1005624-000 có 15 original control-risk và 15 annual 2026 record. Bảy actionPlanId không resolve được: REG project/type và exact-ID queries đều HTTP200 rỗng; project-only có sáu FC/FMC record, không có FMAP; DEV exact-ID và REG project PAP cũng HTTP200 rỗng. Không thể kết luận record đã bị xóa vật lý hay xác định nguyên nhân từ API này. Replay bằng chính loadSelectableControlRisks() cho 30 input → 23 output, 15 bộ agency/category/description, tám bộ bị lặp. Đây là regression đã xác nhận ở nhánh source: linked pairs được gộp bằng actionPlanId, unlinked pairs vẫn khác record ID. Existing FMAP join còn bỏ bảy linked risks khi thiếu setup. Các bộ agency/category/description trùng nhau chỉ là candidate matches, không phải identity contract được duyệt.

Cần hai quyết định của owner trước khi hoàn tất1533387: (1) nguồn dữ liệu authoritative để khôi phục bảy FMAP setup, hoặc explicit approval tạo lại draft từ các field FMA thực có với lifecycle được chốt; không tự suy đoán frequency/completion/PAP history; (2) identity/provenance mapping original↔annual và display precedence. Không tự dedupe bằng description, không tạo fake setup/broken link, không chạy migration apply. Existing recreateFmReassessmentControlRisk utility không an toàn để dùng làm repair: apply xóa migrated records với predicate không giới hạn project. Current standalone FMA/agency/category year migration không khôi phục FMAP hay individual-risk lineage.

The earlier REG SSO limitation is resolved. Overall source decision is NO-GO, not a completed19-bug release. Two independent PRs are ready for review; source111096 stays Draft,1551107 is accepted unreproducible,1533387 still needs owner decisions. Normal original-FMA creation persists fm-setup before linking its returned ID; Complete Setup creates PAP later. No safe automatic orphan-repair/individual-risk lineage contract was found. Full code/security/coverage reports, current REG review and rollback are in tasks/1535931/ship-report.md. Preserve original-FMA/annual isolation described in [[M6 FM Reassessment Revamp Ticket 1535931]]; do not infer data recovery approval from code-push authorization.


### Owner follow-up — 2026-11-13T08:16:52.578Z

Owner decision (2026-11-13): temporarily skip #1533387, including both FMAP recovery and original/annual identity questions. This is deferred, NOT fixed and NOT acceptance of the confirmed source-loader regression. No data repair/backfill, guessed linkage or migration apply authorized. Keep111096 Draft/NO-GO;111094/111095 remain independently ready for review. Other source/creation case changes remain preserved in the Draft PR.


## Document metadata correction1551434 — 2026-11-13T08:40:36.939Z

User correction1551434 requires BOTH Executing/Implementing Agencies and Document Type editable with white backgrounds. Agencies were interactive inside readonly gray td; Document Type was static text without a save path. Corrected table row/column edit contract and conditional bg-white, added native Material select using existing feature pattern and persisted selection until PATCH success. Existing permission/project/pending guards retained; other columns stay readonly/gray. Shared service serializes agency/type writes per document and merges overlapping refreshes by individual field version, not last whole-document metadata. Backend already allows documentType; no Functions/reference/schema/env change. Native DEV actual GETs plus isolated PATCH503→200/reload and agency3→2 pass; logged-in viewer has disabled gray controls. No live business writes, workflow effects or remote save claim. Pre-rebase2732full tests pass/17existing skips,63related pass, lint/build pass; validation inversion5failures then exact restoration. PR111095 is now Completed, so publish a fresh1551434 follow-up against current dev rather than append to the closed PR.

See [[M6 FM Reassessment Revamp Ticket 1535931]] task ship report for verification and eventual follow-up PR.


### Document metadata publication — 2026-11-13T08:49:22.746Z

Published [PR111132](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111132), fix/1551434-reassessment-document-metadata → dev, Active/non-draft, exact source d7412eef28c6646a36308db2bef16acbf7759bc8, one correction commit onto current dev58e358849207c9339e128025a9938da02155da59. Six feature files only, ticket1551434 linked, description/screenshot/source/scope verified by ADO readback; no auto-complete/merge/deploy.111095 was already Completed, so it was not modified. Fresh-dev full suite2745pass/17existing skips, production build and scoped lint pass;64related tests before rebase. Existing bundle/style/CommonJS/matBadge warnings remain. Native fresh-dev preview confirms white editable Agencies+Document Type, three select options, failure retention, retry, fixture reload and agency3→2 with unchanged agencies on type edits. Logged-in viewer remains gray/disabled. Real GETs, intercepted business PATCHs; no live persistence or workflow mutation claim. Main checkout/local settings untouched by our edits.

Code/security/coverage review evidence and scoped rollback retained in tasks/1535931/ship-report.md. This supersedes the earlier111095-ready publication status for this correction, not the independent legacy source-data boundaries.


## Original FMA versus Reassessment SharePoint deletion — 2026-11-13

Original FMA binds the shared `reference-documents` component (`financial-management-assessment.component.html:33-43`). Its `removeAgencyDocument()` (`reference-documents.component.ts:683-769`) attempts SharePoint deletion before metadata soft-delete only when the row is persisted, SharePoint config/link/fileName exist, sourceType is `upload`, and the link is recognized as SharePoint. `deleteFileByUrl()` resolves drive/item and calls Graph HTTP DELETE `/drives/{driveId}/items/{itemId}` (`sharepoint.service.ts:231-232,362-368`).

URL-source rows and rows missing fileName skip file deletion. Locked/423 stops before metadata deletion; other SharePoint failures are logged and swallowed, so metadata may disappear while the file remains. Successful SharePoint deletion followed by metadata PATCH failure can leave a visible reference pointing to a removed file. `FinancialManagementAssessmentService.deleteAgencyDoc()` itself only patches `agency-doc.deleted=true`; inspecting that service alone misses the component's preceding SharePoint operation.

Before the user's later stored-file deletion request, FM Reassessment deliberately soft-deleted metadata only and its confirmation said the file would be retained. This earlier distinction is historical, superseded by the implementation section below; original FMA remains unchanged.

Verification: executed the actual original-FMA component method extracted with the TypeScript AST in a disposable in-memory Node/RxJS harness. Five scenarios confirmed upload → SharePoint then metadata; URL and missing-fileName → metadata only; locked → error/no metadata; other SharePoint error → metadata continues. No real Graph request, document mutation, source edit, or deployed-version verification.

## Stored-file deletion implementation — 2026-11-13T11:22:27.697Z

User now requires Reassessment document deletion to remove the stored SharePoint file as well as its reference, superseding the earlier metadata-only policy. Implemented in isolated frontend branch fix/fm-reassessment-sharepoint-document-delete, source c95c0936ff832ba2b32b0eb43251455c49376b44 on dev e1fa2c73bf97e4334533f330d35704c25b5db918; no deployment or data migration. Original FMA behavior above is unchanged.

The feature resolves configured project site/library/exact folder and validates the actual Graph driveId and parentReference.id, a file facet and no folder facet. Real authorized GraphGET200 proved Office webUrl can remain Doc.aspx, so browser URL appearance cannot establish folder membership. A shared safe segment encoder builds a durable direct URL from the resolved library, configured folder and Graph filename. A changed /link is persisted before DELETE; after file deletion, Core deleted=true removes the reference. URL imports delete only the stored copy, never originalLink.

Graph errors preserve row/coverage. Core failure after file removal retains the saved canonical reference and a safe partial-failure message so manual retry survives reload. Callback404 does not count as a missing file; neither do site/library/folder404 or unresolved opaque-link404. Only scope-validated direct-file lookup404 or actual validated DELETE404 permits cleanup. Existing project/FM-team/pending/context guards remain; stale unconfirmed destructive dialogs cannot revive after permission or project round trips.

Native authenticated DEV-origin/local-asset proof intercepted all Graph DELETE/Core PATCH and simulated startup acknowledgements: Cancel0writes; canonical persistence→Graph403 keeps file/row; reload→file success/Core503 keeps recoverable reference; reload→canonical404 cleanup removes only the selected row4→3. Separate real Graph reads reached the deliberately blocked canonical PATCH after the folder-ID fix. No real file, reference or workflow was changed.

Native keyboard proof found the shared dialog lacked an accessible name; the local invocation now sets MatDialogConfig.ariaLabel. Enter opens, six Tab moves remain in the dialog, Escape cancels0requests and restores focus. The exercised Delete button text contrast is4.80:1. This is not a whole-app/other-theme accessibility certification.

Code/security/coverage specialists found no remaining material blocker. Full source0486c8c2d4f03aba88f81128814a7e3bbddcb081 suite2868passed/17existing skips exited0; the accessible-label follow-up also completed all2868tests but one repeated runner failed to exit before its300s deadline. Final source production build and normal hooks pass; publication runner resolution/PR evidence is recorded separately below and in tasks/1535931/ship-report.md. Do not misstate a TOTAL line as a clean runner exit.

Standard [Graph DELETE](https://learn.microsoft.com/en-us/graph/api/driveitem-delete?view=graph-rest-1.0) moves the file to the SharePoint recycle bin, not a permanent purge. Rollback code cannot itself restore deleted data; affected files require authorized exact-item recycle-bin restoration, then owner-approved narrow Core reference repair. Existing Core validation allows /link and deleted=true but intentionally rejects undelete via deleted=false. Deployed ACLs, live deletion/cleanup, dependency CVEs and physical restore are not certified.

Related: [[M6 Architecture Overview]], [[M6 Operations and Testing]].


### Stored-file deletion publication — 2026-11-13T11:24:15.048Z

Published [PR111177](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111177), fix/fm-reassessment-sharepoint-document-delete → dev, Active/non-draft, ticket1535931 linked. Exact source c95c0936ff832ba2b32b0eb43251455c49376b44 comprises two scoped commits on dev e1fa2c73bf97e4334533f330d35704c25b5db918; Azure readback confirms9files, source/target, work-item association, exact Markdown/screenshot description and no autocomplete. No force-push, merge, deployment, broad migration or live destructive request. Prior document-metadata PR111132 was already Completed, so this is a separate new PR.

Final full npm test -- --reporters=dots:2868passed/17existing skips, clean exit0. An earlier repeat reached TOTAL2868but timed out during runner shutdown; it is not counted as a clean pass. The final full rerun excluded no tests and changed no source/test/runner config; owned preview/browser were closed. Shutdown cause is not established. Final production build and normal hooks pass; scoped lint/format pass. Native deletion/denial/reload retry and accessible keyboard/name/contrast proof retained, all business writes isolated. Existing warnings remain. Full independent reports and scoped rollback: tasks/1535931/ship-report.md.


### Reuse of existing SharePoint deletion helpers

`SharePointService.removeItem(driveId, filePath, preventDelete=false)` deletes by a drive-relative path; `removeItemById(driveId, itemId)` deletes by the resolved item identity. The current Reassessment flow reuses the existing `removeItemById` at sharepoint.service.ts:500 after resolving and checking the actual Graph drive/parent-folder/file identity. It does not implement another HTTP DELETE transport.

Using `removeItem` is possible with the correct relative path; it was not rejected as broken. Once Graph item IDs are available, using the existing ID helper targets the item already validated without converting back to a filename/path. `deleteFileInFolder` adds scope validation and pre-delete canonical persistence, not an alternative low-level delete API. Switching transport alone would not replace those lifecycle responsibilities. Code inspection only for this clarification; no source/PR change or live delete.


## Executive Summary guidance1551757 — 2026-11-13T12:51:52.200Z

Ticket1551757 revision4, QA screenshots and the owner's updated description approve: “State the project’s pre-mitigation financial management risk rating, and succinctly describe the main FM risks and corresponding mitigation actions.” The existing page still supplied the RRP-specific prompt. Shared m6-field-textarea renders its placeholder both as textarea.placeholder and matTooltip, so the scoped fix replaces only the page binding, not the shared component. Label/control/value/required state, autosave and risk confirmation remain unchanged.

One HTML-line correction on isolated fix/1551757-reassessment-executive-summary from fetched dev ae99bef7a (already including merged111177). The initial SSO hold is resolved. Published [PR111189](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111189) → dev, Active/non-draft, linked1551757, exact a12550054a3eedc62bb03a63299ce8956223bde2. Azure verifies one HTML file, approved description/screenshot and no autocomplete. Fresh dev rebase was already up to date. Production build, template ESLint/Prettier and normal hooks pass; existing warnings retained. No logic tests/full suite run for this static wording-only correction, and no permanent wording/UI test added.

SSO completed after reopening the preserved owned Chrome. Actual deployed QA placeholder and visible hover tooltip both showed the old RRP text; both failed the approved-copy comparison. The same authenticated QA page with local assets shows the exact approved sentence in both placeholder and visible hover tooltip; tooltip fits the viewport and textarea value is unchanged. Controlled smoke writes were blocked/simulated; no data edits were performed by the smoke. Screenshot captures the placeholder; tooltip text/visibility was separately observed before capture. Unrelated CRA/loading behavior is not certified. No merge/deployment or ticket-state change performed.

Related: [[M6 Operations and Testing]].


## Folder-deletion concern — 2026-11-13

User asks whether deleting a Reassessment document also deletes its SharePoint folder. Inspection of the merged111177 source shows folder lookup is GET only; `folder.id` is retained to compare with the resolved file's `parentReference.id`. DELETE calls the existing `removeItemById(item.driveId, item.itemId)`, not the parent folder ID. The wrapper requires a file facet and rejects any non-null folder facet. There is no empty-parent-folder cleanup in this document-removal path.

The low-level `removeItem` and `removeItemById` APIs themselves are generic DriveItem operations and can delete folders if supplied a folder path/ID; file-only protection belongs to the scoped caller. A separate existing upload-permission probe creates and removes its own uniquely named `__perm_check_*` folder with conflictBehavior=fail. It is not evidence that the Reassessment Delete handler removes Administration/FMA or that this explains the user's observation.

Executed the existing SharePointService suite in the merged-source worktree:58/58 pass with clean exit. HTTP-controlled cases assert DELETE of file-1 while the parent is folder-1; resolved folder results, including simultaneous file/folder facets, cause no DELETE. No new tests/source edits or live SharePoint mutations were made for this investigation.

Evidence limit: these checks establish the inspected source's target selection, not the request issued in the user's particular session or whether a real folder disappeared. The original m6 checkout still has the older metadata-only document removal, unlike the merged-source worktree, so deployment/local-version assumptions must not be inferred. Actual affected folder URL or DELETE request target is needed to diagnose a concrete incident; never dismiss the report solely because tests pass.



## QA follow-up15519xx — 2026-11-13T13:55:32.535Z

Five distinct fixes:1551915 agency unfold_less_vert/unfold_more_vert with category chevrons unchanged;1552033 one label-adjacent keyboard-accessible methodology hint;1552153 Mitigation Action hint “Link to FM Action Plan”;1552152 native mitigation links without underline in rest/hover/focus/active;1551976 project-wide Reassessment document history through the existing AgencyDocProcessor. Duplicate1552152 URL handled once. Generic Core already records create/soft-delete; only frontend discovery/dispatch needed. Discovery includes deleted IDs and all years, requires current project, escapes apostrophes and fixes type=fm-reassessment; original-FMA registration/query unchanged.

Verification: three new logic regressions fail3/3 on unchanged source and pass3/3 after; full Angular suite2873pass/17existing skips with clean exit0; production build, scoped TS/template ESLint and all-six-file Prettier pass. Existing bundle/style/CommonJS warnings remain; CSS is not configured for ESLint. Native authenticated DEV-origin preview uses local assets and actual read-only project data: collapse/reopen, single methodology hint, both keyboard hints and all four link decoration states pass with unchanged textarea value. Exact REG and DEV deployed baselines reproduce the old four UI defects. Native audit dialog on deployed REG shows zero document rows for the controlled fixture; corrected DEV preview renders exactly5 sorted Create/Update/Delete rows from two interleaved documents, including deleted2024 metadata and current2026 events. Cold actor lookup resolves both upload/removal authors; latest delete context and doc-type labels are correct, foreign-project and original-FMA negative controls are absent, and no cross-document state leaks. Native original-FMA page was not separately exercised. All business writes blocked/simulated; no live upload/delete/audit persistence or authorization certification. REG with DEV-configured local assets has no CRA table; cause not established, no REG-after claim. Early harness failures were overly broad network-idle waiting plus fixture quote matching, corrected without production changes.

1551997 administrative completion: existing merged PR111177, implementation0486c8c2d4f03aba88f81128814a7e3bbddcb081 and merged completionae99bef7af2468d18b30a6bcf682d283bfc5b89b verified. Added existing PR/commit artifact links; state readback rev4 Resolved/Fixed. No duplicate fix/history rewrite or new live destructive test. Deferred1533387 remains out of scope; its prior source PR111096 is now Abandoned, not an active Draft.

Related: [[M6 Operations and Testing]].



### Publication — 2026-11-13T13:59:50.668Z

Published [PR111194](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111194), fix/fm-reassessment-qa-15519xx → dev, Active/non-draft. Azure readback verifies exact source f7d3400a8e9f99e94316747c3f3acffb3d7a75e4 on target a2c3881680992309c194d2e021398e12b524785a, six frontend files, all five work-item links, exact Markdown plus three screenshots and no autocomplete. Three scoped commits:799df96f3 CRA1551915/1552153/1552152;684705460 Scope1552033;f7d3400a8 audit1551976. Normal hooks pass; rebase onto freshly fetched dev already up to date. No force-push, merge, deployment, environment changes or backend PR. Screenshots linked to the five tickets; audit image explicitly marked controlled fixture.1551997 remains separately Resolved on merged111177, not a new fix.

Batch preview stopped and only owned verification tabs released; preserved authenticated Chrome, user localhost services and unrelated sessions. Unused backend scratch worktree removed without force; no backend edit was needed. Frontend publication worktree retained for review. User main-checkout changes left untouched. Rollback source command, if source commits are retained: git revert f7d3400a8 684705460 799df96f3 on a scoped rollback branch, then normal tests/build/PR/deployment. No data/schema rollback.



## Ticket requirement-history review — 2026-11-13T14:14:30.827Z

Read all45revisions and6comments of work item1535931; latest current revision45 Description exactly matches revision42. Maria Eden Divinaflor changed requirements at37/40/41/42 on2026-11-13; last Description edit07:09:49UTC/14:09Vietnam. Revision39 has HTML-only visible wording equivalence;43–45 have administrative-field changes only.

- Rev37: breadcrumb label FMA/FM Reassessment; one FM Reassessment Report at a time, existing report may be updated/replaced; migrated-project Task2 removes/disables2025-and-older years.
- Rev40: Overall Pre-mitigation FM Risk Rating renamed Overall Project FM Risk Rating.
- Rev41: reassessment date cannot be future; Inherent rows are Entity and Project specific, descriptions come from the corresponding FMA inherent descriptions, readonly—not Reassessment overall ratings.
- Rev42: Country/Sector ratings map to their country assessment sources; Entity/Project inherent ratings map to FMA and are readonly. Overall Inherent remains user-editable, initially defaulted from FMA at Administration start. Migrated-year Task2 explicitly can be developed later.
- Rev22/24(2026-11-11): Existing Agency Records and Dec31/23:59 snapshot function marked TO BE DEVELOPED LATER; remove Extract AI now and defer AI enhancement. This does not authorize removing previously owner-approved annual snapshot implementation.
- Per-category Add New Mitigation wording already existed in rev2(2026-10-26), not a new13-Nov requirement. Do not undo the owner-approved no-extra-per-category-button UI based on this historical text alone.

This is requirement-diff evidence, not a current-code compliance audit or implementation approval for all newly clarified rules. User received the detailed before/after list at out://ticket-1535931-updates.md. Related: [[M6 Operations and Testing]].



## Three additional QA fixes1552063/1551292/1551313 — 2026-11-13T14:25:33.102Z

Tickets1552063/1551292/1551313 only. Required markers reuse shared date/textarea/rating contracts, exactly one visible star and aria-required=true on all four fields. Updated QA screenshot explicitly requires visible Overall Control FM Risk Rating field label, superseding the old hidden-label choice. Shared Scope label retains one tooltip. Existing permissions/autosave/draft-confirmed logic unchanged. Breadcrumb keeps query-free path plus existing Breadcrumb.queryParams; actual Router regression fails on encoded %3Fyear%3D before and focused21pass after. Preserve selected project/year and legacy Cancel/Save branches; no global header change or abandoned111096 source-loader changes. Quick Navigation retains CRA group, uses actual discovered section index via existing divider API, and shows FM Action Plan in a white page-local card.

Verification: full2874pass/17existing skips, clean exit0; production build/scoped TS/template ESLint/Prettier pass; normal hooks are checked at publication. Existing bundle/style/CommonJS warnings remain. Native authenticated DEV-origin local-asset preview confirms all four markers/required ARIA, white card/correct href, visible1px Material divider and keyboard Enter navigation. Real Year2026→2025→2026 changes discovered nav entries7→5→7; divider remains immediately before summary in each state. Actual QA New Action Item page E-055104-001?reassessmentView=new&year=2026&user=JKJ rendered encoded href before; corrected actual anchor click reaches correct Reassessment scope with displayed Year2026 and preserved user query, no under-construction. All business writes blocked/simulated, including automatic startup acknowledgements; no live save/workflow/authorization certification. Screenshots under /tmp/m6-next-qa-evidence/.

Ticket1535931 history question answered separately from full45revisions/sixcomments; no automatic expansion into single-report replacement, inherent-risk changes, annual-job deferral/removal or1533387 repair. Prior111194 is Completed; new six-file branch from dev71e798fb8. No backend/schema/env/dependency change.

Related: [[M6 Operations and Testing]].



### Publication — 2026-11-13T14:28:29.509Z

Published [PR111195](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111195), fix/fm-reassessment-qa-1552063-1551292-1551313 → dev, Active/non-draft. Azure readback verifies exact source6b62d7cc800937b3bebfa79c98bf7f95361b9700 on dev71e798fb86a45efa9c58427acfcd2815aea43b05, six frontend files, ticket1552063/1551292/1551313 links, exact Markdown/four screenshots and no autocomplete. Two commits:b43801635 required/quick-nav presentation;6b62d7cc8 breadcrumb/query regression. Fresh-dev rebase already up to date; normal hooks passed. No force-push, merge or deploy. Screenshot attachments linked to all three tickets (two for1552063); concurrent same-work-item attachment linking caused one conflict, resolved by fresh relation read and sequentially linking only the missing file, then readback verified. No duplicate successful mutations.

Scoped GO for merge review only; full2874tests/17existing skips, production build/lint/format and guarded actual UI/dynamic-year/breadcrumb proof recorded above. Four screenshots include the complete rating viewport. Owned preview stopped and only the new QA tab released; persistent authenticated Chrome, unrelated sessions and localhost4200/7071 preserved. Main user checkout changes untouched; published worktree retained. Rollback via scoped completion revert, or git revert 6b62d7cc8 b43801635 if retaining source commits; normal test/build/release pipeline. No data/schema rollback. Main ticket1535931 history analysis stays separate from implementation scope.



## Requirement implementation comparison1–7 — 2026-11-13T15:02:34.313Z

Read-only comparison of ticket1535931 rev42/45 requirements against frontend source6b62d7cc8 plus inspected local Functions source; actual deployed DEV inherent-table smoke used guarded GETs. This distinguishes ticket edits from implementation gaps.

-1 implemented: project-detail.component.ts:250–254 displays FMA/FM Reassessment.3 implemented: Overall Project FM Risk Rating label observed on deployed DEV and current template.4 implemented: context datepicker maxDate=today plus page-service save guard rejects future/invalid date (:368–371).
-2 NOT implemented end-to-end: document service save(:277–290) always creates agency-doc; dialog calls it with no existing-report replacement selection. Backend Core agency-doc branch(:607–629) validates identity/agencies/type but does not query uniqueness by project+documentType. Duplicate filename409 protection is not one-report/replace semantics. No live second upload was attempted.
-5/6 partial/mismatched: Country/Sector latest source reads and readonly rendering already exist. However reassessment-inherent.logic.ts:125–138 still labels bottom rows Overall Control Risk Rating/Overall Project FM Risk Rating; entity description is empty and project description uses conclusionSummary. Ratings come from original.publish.overallControlRiskRating/preMitigationRiskRating, not entityRiskRating/projectSpecificRiskRating. Correct FMA fields already exist: entityRiskDescription/entityRiskRating and projectSpecificRiskDescription/projectSpecificRiskRating. Actual guarded deployed DEV table shows the old two overall labels, confirming these rows have not switched to Entity/Project specific.
-7 existing logic: Overall Inherent select emits annual field changes/autosave with permission/year gating. Backend m3ProjectDataService.js:1063–1068 calls initiateFmReassessment on transition to Administration; ensureAnnualSnapshots(:238–245) seeds missing overallInherentRiskRating from original FMA publication, preserving existing destination snapshots. Source verified; no live Administration transition or seed write executed.

Remaining work is single-report replacement(2) plus correcting Inherent entity/project labels, descriptions and rating mapping(5/6); do not reimplement1/3/4 or assume7 lacks all logic. No feature-source edits, new tests, PR or data mutations in this investigation. Related: [[M6 Operations and Testing]].



## Requirements5/6 and8 UI-only implementation — 2026-11-13T15:34:35.196Z

Owner-approved scope:1535931 items5/6 and8(dropdown-disabled only). Entity/Project specific now read entityRiskDescription/entityRiskRating and projectSpecificRiskDescription/projectSpecificRiskRating from the existing latest original published FMA selection. No overall-control/pre-mitigation/executive-summary fallback; missing fields stay unavailable. Country/Sector source precedence unchanged. Clean row IDs entity/project-specific; removed obsolete overrides and reused original-FMA table colspan/category callbacks. Existing FmaData.publish gains only two optional description properties.

Migrated Year options before fixed2026 remain visible but disabled via canonical ProjectDetailService.isMigratedProject signal and feature constant. Normal historical options and existing future disabling preserved; Year/checkbox controls remain usable by viewers. Direct historical URLs/programmatic loads are intentionally unchanged: this is not an access-control rule. Single-report replacement(item2), overall-inherent/default(item7), annual jobs and deferred1533387 are not changed.

Verification: tests first in two independent worker slices; combined85tests had5behavioral RED failures before production edits, then85/85GREEN. Full Angular suite2877pass/17existing skips with clean exit0. Production build/scoped ESLint/Prettier pass; normal hooks recorded at publication. Existing bundle/style/CommonJS warnings retained. Real authenticated DEV-origin preview uses local assets plus controlled read responses and actual remaining GETs, all business writes/startup acknowledgements blocked/simulated. Single-country rows show correct published descriptions, Moderate/yellow and High/red with no inputs, rejecting conflicting draft/overall/annual/foreign values. Multiple-country financing-read fixture yields Kiribati+Philippines; bottom cells colspan2, redundant category cells hidden, aligned descriptions/indicators and no inputs. Settled screenshots captured after loading overlays/animations finish. Actual migrated project retains visible disabled2021–2025, enabled2026, disabled future2027; native mouse2025click leaves2026, enabled selection and viewer checkbox toggle/restore work. Actual migrated directURL2025 still loads scope readonly and retains selected year. Non-migrated project-metadata read fixture with numeric number/properties.migrated=false passes the real classifier/select: historical years enabled and native2025selection succeeds, future disabled. No auth signals/decisions were overridden.

Limits: editable surrounding-role state was not separately exercised natively; source keeps these row templates intrinsically readonly regardless of canEdit. Controlled metadata/FMA/financing fixtures are not production data or live write/deployment certification. An unmodified DEV1005706 navigation did not reach Reassessment and provides no classification evidence; explicit read fixture supplied the negative case. Earlier native baseline click timed out; no product conclusion drawn. No new endpoint, dependency, backend/schema/env change, migration or backfill.

Related: [[M6 Operations and Testing]].



### Publication — 2026-11-13T15:37:01.120Z

Published [PR111196](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111196), fix/fm-reassessment-inherent-migrated-years → dev, Active/non-draft. Azure readback verifies exact source697f139a9dc58c65f93ba42cb3c02b271889f72c on target9ac9e722ce642180c09c3243534d7048aeb5338f, seven frontend files,1535931 work-item link, exact Markdown/two settled screenshots and no autocomplete. Two commits:b19b3ca46 inherent5/6;697f139a9 migrated Year8. Fresh-dev rebase already up to date; normal hooks passed. Screenshots linked sequentially to main ticket to avoid same-record revision conflicts. Refs only: this is partial feature delivery, not resolution of all1535931 requirements.

Scoped merge GO after85/85focused,2877full pass/17existing skips, build/lint/format/hooks and native proof described above. No force-push, merge, deploy, backend/schema/env change or data mutation. Owned568preview stopped and only its QA tab released; authenticated Chrome, unrelated tabs and user localhost4200/7071 preserved. User main worktrees untouched; published worktree retained. Rollback on a scoped dev/release branch via completion revert, or git revert 697f139a9 b19b3ca46 if preserving source commits, then both focused suites/build and normal deployment; no database reversal.


## QA1551873 migrated FMAP without CRA row drivers — 2026-11-13

Read ticket1551873 revision1 and tester screenshot. Reproduced on the exact authenticated REG URL https://reg.m6.sovops.adb.org/projects/E-059295-001/financial-management-assessment/reassessment with actual deployed assets and responses: Year2026, Show All checked, Eximbank and six category headers render, but no mitigation rows. Native FM Action Plan link displays four existing setups.

| Actual API read | Result |
|---|---|
| Project active core/fm-setup, type fm-setup:fmap | 4, all properties.migrated=true |
| Reassessment core/control-risk, createdFrom=fm-reassessment | 0 |
| Original-FMA Audit Trail core/control-risk, excluding Reassessment and including deleted | 0 |
| Diagnostic core/control-risk GET with ONLY projectNumber eq 'E-059295-001' | 0 |
| Annual core/fma and core/agency, source fm-reassessment/year2026 | 0 each |

The project-only diagnostic forwards the existing authenticated browser GET to the same REG endpoint, relaxing only the project filter. Its response is actual backend data, not a fixture; no credential/header extraction. Removing createdFrom/year filtering alone therefore does not recover rows through the current API.

Direct cause: fm-reassessment.service.ts loader(:461–478, inspected source697f139a9) fetches both containers, but row construction(:556–574) iterates only controlRiskMap[agencyId-category]. fmSetupMap provides secondary enrichment through controlRisk.actionPlanId, not independent rows. Existing migrated FMAPs alone cannot produce CRA rows. Normal saveReassessment(:691 onward) creates both the counterpart and FMAP linkage. Missing annual rating snapshots are separate and do not generate per-action rows. Historical writer/deletion/cache provenance of absent API data is not established by these reads.

Causal check in a separate, now-closed tab: replaced only the control-risk GET response with an in-memory projection of the four real FMAPs, preserving responsible/agency IDs, categories, actionPlanId, riskDescription and mitigationDetails. Actual REG assets rendered every description exactly once, all four rows: three Accounting/Staffing/Policies/Information Systems, one Internal Controls/Internal Audit. This rules out agency/category identity and table rendering for these records. Replay is not persisted repaired data; original unmodified REG view restored afterward.

No source changes, permanent tests, PR, migration, backfill or explicit business/SharePoint mutations were performed. Probe write guards apply within their tab.run invocation; a retained page property is not proof that raw interception survives later calls. User localhost4200/7071 and unrelated sessions untouched. Evidence directory: /tmp/m6-1551873-evidence/, including qa.png, reassessment.png, fmap.png, read-projection-replay.png and reassessment-final-actual.png.

Fix requires an intentional migrated-FMAP-to-CRA read contract or scoped idempotent data repair; do not create control-risk records during GET or confuse adding year/createdFrom to fm-setup with creating records in another container. Deferred1533387 repair is not authorized by this diagnosis. Related: [[M6 Operations and Testing]].


### Owner clarification for1551873

Owner confirmed the intended migration contract: an FMAP record in core/fm-setup must have its corresponding core/control-risk record. The missing counterparts are a migration-team omission, not authorization to introduce a frontend fallback. Next requested deliverable is an English ticket reply so the migration team can determine remediation. Preserve the observed distinction between API absence and unverified historical write provenance; request correct project/agency/category/actionPlanId and source/year mapping when repairing migration data. No code or data repair authorized by this clarification.


## QA1533387 resumed read-only diagnosis — 2026-11-13T16:48:05.855Z

Owner explicitly resumed debugging, not data repair. Read current ticket revision6 and its QA comment requesting FMAP inspection. Opened exact authenticated REG FMA URL https://reg.m6.sovops.adb.org/projects/1005624-000/financial-management-assessment, followed its FMAP link, and inspected canonical Reassessment route with actual deployed assets and API responses.

| Actual observation | Result |
|---|---|
| Original FMA control-risk | 15 records; 7 Monitor/Mitigate with actionPlanId |
| Annual2026 Reassessment control-risk | 15 records; all 7 links preserve original agency/category/description/actionPlanId |
| FMAP setup list, project+type=fm-setup:fmap | 0 |
| Project-only fm-setup GET, no type/active predicate | 6 records, all FC/FMC, no FMAP |
| Exact seven referenced setup IDs GET, no project/type/active predicate | 0 |
| Actual CRA, Year2026/Show All checked | 8 visible Accept And Document rows; all 7 linked rows absent |

Direct root cause is seven unresolved FMAP counterpart references, not lost annual control-risk copies. fm-reassessment.service.ts:173–181 returns false for a controlRisk.actionPlanId absent from fmSetupMap; :556–560 skips the row. Original FMA control-risk-assessment.component.ts:759–760 checks only whether actionPlanId is nonempty; template:56–63 then displays Added to Action Plan and a link without checking target existence. That label is not evidence the setup still exists.

Seven missing setup IDs: df4c4d90-05f2-498e-8984-7da95f16e294; f83cb854-7477-426f-b700-e7a8b0f86b46; 32cd70cd-a8c9-4477-adcb-fdd26985564b; 9059c7fa-69ef-400d-84bb-18796e1c17ea; 52677381-befd-45a6-b428-968886994c68; 3866e6b2-0b2d-45b4-b3a3-92d8d32d3fc0; 7b6245bd-8abf-4515-bc83-b8eca7f0266e.

Guarded causal comparison: actual response yields RED,15expected/8visible/7linked missing. Replaced only fm-setup GET response in memory with seven minimal projections using existing annual risk fields and the referenced IDs; same REG assets/actual remaining reads yield GREEN,15visible/0linked missing. Matching is agency-scoped, preventing identical descriptions in different agencies from creating false positives. No frequency, lifecycle, completion dates or monitoring history inferred; replay is not a real restoration. Both complete guarded invocations report staticAssets=0, blockedBusinessWrites=[], simulatedAgencyWrites=[] and finish about:blank before removing handlers. Probe tab released.

This is the inverse of1551873: here control-risk exists and its FMAP target is missing through the API. Missing targets do not establish physical deletion, migration ownership or historical cause. Next step is data-team verification/restoration from an authoritative source, preserving references or consistently remapping original/annual/PAP links if identity changes. Simply hiding the existence gate would leave FMAP empty and broken links. Earlier111096/source-loader lineage proposals remain unshipped; no new source fallback, data writes, tests or PR authorized or implemented.

Evidence: /tmp/m6-1533387-evidence/reads.json and comparison.json distinguish actual GETs from the controlled response projection; screenshots cra-actual-before.png/cra-read-projection-replay.png are viewport-only, not full-table visual proof. Initial tab/hover automation timeouts are harness limits, not product findings. Raw page request/response handlers are cleaned at tab.run end; later page.__state markers must not be treated as persistent write-guard evidence. Related: [[M6 Operations and Testing]].


### QA1533387 creation-time check — 2026-11-13T16:52:10.016Z

Converted the captured actual createdDate and _ts Unix seconds for all seven linked original risks and their annual counterparts. Vietnam time(UTC+7): originals created07-Oct-2026 12:28:50–12:28:51, last modified12:29:05–12:29:41; annual2026 copies all created/last modified07-Oct-2026 12:58:09. Approximately37days before this investigation and15days before the22-Oct ticket, not newly created in the last few days. createdDate is application metadata; _ts is last modification, not creation. These timestamps do not establish who created/deleted the missing setups.

Current source review, not a live creation test: FMA control-risk-assessment.component.ts:391–433 prompts for Monitor/Mitigate when no actionPlanId, then addToFmActionPlan(:649–739) calls FmSetupService.createActionPlan. fm-setup.service.ts:1697–1725 returns ApiService.createCore('fm-setup',payload); api.service.ts:2060–2082 returns the HTTP POST observable without manufacturing an ID. Only its successful next(actionPlanId) callback sets and saves the control-risk link; POST failure shows an error rather than running that callback. Existing actionPlanId short-circuits creation(:397–400) without validating the setup target, so this flow does not repair an orphan link.

This frontend sequence does not explain absent linked targets simply as a failed create POST, nor prove what deployed code did on07-Oct. Historical API/audit/deletion/import evidence remains necessary. No live create request, code edits, permanent tests or repair. Detailed converted metadata: /tmp/m6-1533387-evidence/creation-times.json. Related: [[M6 Operations and Testing]].


## QA1551445 actual DEV source-filter diagnosis — 2026-11-14

Read current ticket1551445 revision4, no comments. Exact QA URL: https://dev.m6.sovops.adb.org/projects/10014924-000/financial-management-assessment/reassessment?user=F9K. Authenticated owned browser, actual deployed DEV assets, no local preview. Preserve tester impersonation. Earlier linked111096 is Abandoned; its historical preview proof is not an applied fix.

Actual normal navigation: Year2026, Show All checked; original FMA has15control-risk records, Reassessment-source query has0, active FMAP query returns10. All10actionPlanId references resolve to those setups. Original risks were created12-Nov-2026 17:31:04–05Vietnam and have no createdFrom/year/publish; original FMA record also lacks publish. After waiting for actual original risk content, native FMA shows the risks/links. Workflow table reports FMA Not Started despite project Administration/Active and the test activation control. Do not conflate these draft/root values with confirmed values.

Observed read-side cause: fm-reassessment.service.ts:225–236 builds createdFrom eq fm-reassessment; :461–478 only queries that source for control-risk; :507 assigns its empty result to controlRiskSignal. Original FMA risks have no source flag and are excluded. Show All removes year, not source filtering. Historical trace below establishes that this filter already existed before the revamp: the old backend created matching per-action copies, whereas the09-Nov initializer replacement no longer does. Therefore this is a producer/reader contract gap, not proof that the new frontend introduced the filter. Normal reads also show0annual FMA and1annual agency record; per-action rows and rating snapshots are separate.

Falsifiable feedback: normal actual queries produce RED,15FMA risks/0annual risks/0visible CRA cases. Diagnostic changes only the existing authenticated control-risk GET query to projectNumber eq '10014924-000' plus the same soft-delete predicate, preserving host/auth and all other real reads. Backend actually returns the15original records, no synthetic response. Same DEV frontend displays15/15 in their correct agency sections, including all10real FMAP links. This rules out missing setups, agency/category identities and table rendering for this dataset.

The diagnostic proves that the source predicate excludes existing FMA rows, not that globally removing it is the correct fix. Preserve annual overrides, stable identity/deduplication, publication semantics and historical isolation. The historical producer/reader trace below supersedes the earlier frontend-only attribution. Published-only selection alone still discards all15unpublished source risks in this test project; whether/how to display current-year draft baseline is separate from restoring official preparation. Do not revive111096 wholesale, mark drafts confirmed, recreate existing FMAP or run data migration without approval.

No source edits, permanent tests, new PR or remote data writes. Complete probes run with single-invocation write guards and finish about:blank before cleanup; staticAssets=0, blockedBusinessWrites=[], simulatedAgencyWrites=[]. Owned investigation tab released, persistent authenticated browser/unrelated sessions preserved. Evidence: /tmp/m6-1551445-evidence/baseline.json, query-probe.json and project-only-query.png; screenshot is the explicitly modified diagnostic read, not normal behavior or deployed fix. Related: [[M6 Operations and Testing]].


### Clarification: per-control-risk publication versus FMA aggregate publication

Source review distinguishes contracts. Current legacy Functions workflow/updateTaskResponse.js:449–498 publishes each original control-risk as a full snapshot on record.publish(excluding nested publish/system metadata and aiGenerated), persists those rows, and also stores their snapshots in fma.publish.controlRisks. This FMA detail-publication path was added09-Nov in a9afc8d4; it runs when FMA reaches a workflow end stage(completed=true), except applicability cancellation, not ordinary row autosave. This is distinct from pre-existing Reassessment risk.publish.riskRating initialization and category Confirm.

Current Temporal workflow-service.ts:3285–3299/3302–3364 instead attaches cleansed control-risk records to fma.publish.controlRisks and persists FMA; that path does not publish each individual control-risk record. Therefore absence of control-risk.publish alone is NOT reliable proof that FMA is unpublished. This qualifies the earlier1551445 draft interpretation; that project's FMA record also lacks publish and its actual workflow says Not Started, while the direct CRA source-filter diagnosis remains unchanged.

CRA revamp category Confirm belongs to core/agency.categoryAssessments[categoryId].publish.riskRating, not a new per-action control-risk risk-rating publication. The old recreateFmReassessmentControlRisk utility also emits a legacy risk.publish.riskRating; that compatibility/history shape does not establish the new category contract. Do not confuse confirmed category ratings, full FMA publication snapshots and draft per-action fields. No publication/migration executed; source-only answer. Related: [[M6 Operations and Testing]].


## Pre-revamp CRA contract traced through history — 2026-11-14

Verified frontend revamp introduction d06a626f2db008f59fbb6dac7ae2b8ffaf045749(03-Nov09:44Vietnam), whose exact parent is5f13ca13b808ea0521c936e77e4deb23e17c0e58. Backend pre-revamp baseline6f3387308178449f8d64b3acb92bbff12e269edd; annual preparation replacement a9afc8d4cda40e0ba97b1f9469fd4797f1432e79(09-Nov17:45Vietnam). Reference rule cutover a49d5a9f334d2de4bfc21cde55e307eee542b79e(09-Nov17:41Vietnam). Current old-layout route shares the migrated service and is not a historical baseline.

Old Administration initialization: initiateFmReassessment read qualifying live core/control-risk rows(project, required fields present, not deleted), not fma.publish.controlRisks. It removed IDs, retained actionPlanId and risk/action fields, assigned new Reassessment records with createdFrom=fm-reassessment/year/current creation time, set publish.riskRating=root riskRating and confirmedReassessment.riskRating=true, and persisted risk/FMA/agency copies plus cache/audit. It did not require a source FMA publication, and its query did not isolate original sources or provide safe repeat-run deduplication. May17commit3f19fa306665bfc57ea7ad7d74599000cd710184 introduced invocation on Processing→Administration; a separate internal-dev endpoint also invoked preparation.

Old CRA read: project/Reassessment control-risk query, year omitted with Show All; group by agencyId-category. Render all eligible rows, joining actionPlanId to active FMAP; no-action-plan Accept And Document rows are visible in Show All. Category input uses first group record.root riskRating, header uses only its publish.riskRating; category confirmed state is false if any group member has confirmedReassessment.riskRating=false. Update/Confirm targets the first record. It never renders directly from fma.publish.controlRisks and does not compute latest/highest category rating.

Pre-cutover reference rules propagated a changed Reassessment root riskRating to peer risks in project/agency/category and matching FMAP ratings. Confirm propagated ratings to FMAP/PAP and peer confirmation flags; it did not publish every peer risk. Thus peer publish values could differ despite synchronized root/flags. Current category state correctly has an independent annual agency.categoryAssessments home; do not restore first-row reads as the new authoritative category contract.

Important correction to earlier explanation: control-risk.publish existed on Reassessment copies before the revamp, initialized by Administration preparation and updated by category Confirm. A full publish on each ORIGINAL FMA risk is a different contract added09-Nov. FMA workflow's fma.publish.controlRisks aggregate already existed; old CRA did not consume it.

09-Nov cutover replaced the full legacy initializer with ensureAnnualSnapshots(project,year), which writes only annual FMA and agency/category rating states. Both ensureAnnualSnapshots and seedPublishedFmaSnapshots omit creation of per-action Reassessment control-risk copies, while the frontend still queries them. This identifies a concrete preparation/read-contract gap. Actual1551445 has no per-action annual rows, but lifecycle invocation time/input completeness for that QA project has not been audited, so do not claim the historical event definitely ran or that this single change proves all runtime provenance.

Offline verification executed node /tmp/m6-cra-history/probe.cjs using exact historical initializer, current snapshot module and TypeScript-AST-extracted selector/filter/visibility helpers; no real Cosmos/cache/audit calls. Synthetic qualifying inputs without publish produce2legacy risk copies with year/source/rating publication/confirmed=true. Current preparation with the same unpublished inputs writes nothing; with published fixtures it writes FMA+agency only and0risk copies. Actual legacy selector picks Moderate first; reversing input order picks High. Both legacy rows render when the linked FMAP is supplied. Metadata cleansing/clock/persistence are stubbed: this is code-contract proof, not a deployed lifecycle/migration test.

Recommendation: keep row data separate from category rating state. Preserve selected-year Reassessment rows for the table and selected-year agency.categoryAssessments draft/publication/confirmation for the category controls. Complete explicit per-action preparation with stable source lineage/idempotence rather than globally removing source filters or blindly restoring the old non-idempotent initializer. If choosing an official frozen source, fma.publish.controlRisks can seed initial rows but that would be an explicit new source contract; old code copied live rows instead.1551445 has no published FMA snapshot yet, so immediate visibility requires an explicit current-year readonly draft baseline or completion/preparation, never promotion to confirmed or leakage into historical years.

Evidence: /tmp/m6-cra-history/findings.json. Throwaway probe removed after successful execution; no application source changes, permanent tests, commits, PR or remote writes. Related: [[M6 Operations and Testing]], [[M6 Project Workflows]].


### Current Administration trigger and annual snapshot source criteria

Source m3ProjectDataService.js:1063–1075 calls initiateFmReassessment only when stageChanged and M3 stage=stage:administration; a newly stored local Administration project also sets stageChanged. Administration→Administration with an existing matching stage does not re-run this preparation. Active status is not part of that condition; enteredAdministrationActive at:1080 drives a separate FA Reporting/Auditing notification. Do not describe these as the same trigger.

Year is current UTC year, not dateOfFma or the financing date. Existing destination FMA/agency snapshots are preserved. Without a destination, source is the most recent earlier annual record, otherwise original FMA/original agency matched by project and agencyId. Original source requires a truthy publish object; preparation does not query whether FMA workflow is Completed and does not validate that publish was emitted by a particular workflow engine. Rating values come from publication; FMA text/plain fields come from prior annual root or original FMA publication. Initial category ratings come from original control-risk.publish.riskRating, not fma.publish.controlRisks, and conflicting category values are not selected arbitrarily. Older Temporal FMA aggregate publication alone does not satisfy the per-original-agency/risk publication assumptions. No workflow transition or write executed for this explanation.


## Owner revision: two CRA row sources and lifecycle-aware Remarks — 2026-11-15

Owner clarified why duplicate control-risk sources exist: Accept And Document must remain visible and editable in Reassessment without modifying the original FMA data. Requested reader contract is duplicated Reassessment control-risk for mitigation-type:accept-and-document; FMAP fm-setup for other valid types; agency/category ratings remain the selected-year core/agency snapshots. This supersedes earlier recommendations to use duplicated control-risk as the primary source for all row types. It is a requested contract, not an implemented cutover.

Remarks before Complete Setup come from fm-setup.remarks. Once complete and PAPs exist, use the appropriate linked PAP.remarks; never take2027 when displaying2026. Existing model has completeSetup and PAP.fmSetupId/annualTargetYear/plannedCompletionDate. Existing mapPapRemarksToRisks already selects selectedYear, annualTargetYear before date-year fallback, latest planned completion within that year, and preserves blank latest-period remarks rather than substituting an older one. It has no incomplete-setup fallback and skips unlinked Accept And Document. No control-risk remarks reference/model field was found in the inspected current contract.

Source evidence: fm-reassessment-pap.ts:15–47; fm-reassessment-page.service.ts:148–155/675–707; project-action-plan.ts:17–74; completeFmSetup.js:135–217/579–609. FMAP supports quarterly, semiannual, annual and specific-date recurrence, so current PAP selection within a year matters. Completion persists completeSetup=true before PAP persistence, so a complete flag does not itself guarantee that a current-year PAP is available. Current new CRA row cells are text/links; edit ownership must target the copied control-risk for Accept And Document and fm-setup for other types, never the original FMA.

Owner clarified that CRA descriptive/action fields are NOT annually frozen snapshots. FMAP rows read live setup data; Accept And Document uses an independently editable Reassessment control-risk copy to isolate original FMA, not an approved per-year row-freezing/carry-forward model. This supersedes the earlier proposed source+assessment-year duplication constraint. Keep copy initialization idempotent by source identity, preserve Reassessment edits and original FMA, and do not create yearly copies or freeze FMAP rows without a new requirement. Agency/category rating snapshots remain annual. Mitigation-type transitions must not duplicate/lose rows or silently delete PAP history. Existing missing FMAP targets still require separate data repair.

All Remarks-related questions remain deferred to BA; do not re-ask or choose unresolved period/fallback/new-field rules. CRA row content is live, not annually snapshotted. Owner approved both remaining rules: checked Show All bypasses FMAP schedule-year filtering; unchecked applies fixed-date-year or inclusive period-year eligibility. Accept And Document remains visible in BOTH checkbox states, without substituting createdDate for a schedule. No source/filter business clarification remains open.

Scoped specification saved in repository tasks/1535931/SPEC-cra-two-source.md, proposed for human review. Business rules are confirmed; specification review and implementation planning are separate subsequent steps. No application source edits, tests, runtime writes, migration, PR or publication performed in this discussion. Related: [[M6 Operations and Testing]], [[M6 Project Workflows]].


### Schedule-year clarification for non-snapshot CRA rows

Owner confirmed live row content and schedule-year filtering: fixed scheduled calendar year equals selectedYear, or periodCoveredStartYear <= selectedYear <= periodCoveredEndYear inclusive. Follow the active schedule mode rather than a stale field. Owner subsequently approved checked Show All = no schedule-year filtering; unchecked = apply those schedule rules. Accept And Document always displays in either state and is not filtered by createdDate, legacy year or an invented annual row version. Remarks remain deferred to BA. See the proposed scoped specification at repository tasks/1535931/SPEC-cra-two-source.md; application implementation has not started.


## Approved CRA two-source cutover implemented locally — 2026-11-15

Supersedes the planning-only status above; not deployment evidence. Source, regression and authenticated native browser acceptance are complete locally. Browser Core API state and explicit client role fixtures are isolated from shared business data.

- Explicit Administration preparation first preserves/prepares annual ratings, then creates independent original-Accept copies once. No annual action-content snapshots or GET bootstrap writes. Deterministic original identity, setup-derived counterpart identity and server-generated standalone manual identity prevent duplicate initialization without description matching. Real ambiguous legacy provenance remains a separate approved repair.
- Accept content belongs to its Reassessment control-risk copy; other active actions render directly from live FMAP without a counterpart requirement. Checked Show All bypasses schedule; unchecked uses calendar-date year or inclusive active period range. Accept remains visible in both states. Agency/category/FMA ratings and existing PAP Remarks mapping remain unchanged; BA fallback/lifecycle questions are not implemented.
- Promotions never reuse shared original FMAPs. Temporary properties.reassessmentTransition records desired source-change intent, not a yearly business version. Conditional writes retain one canonical visible row and explicit Retry when container updates partially fail; conflicting prepared-target edits are preserved.
- Core closes source/type spoofing and POST overwrite paths, validates resulting owned promotion links, and requires concrete current ETags for copy/type/intent writes. Ordinary copy-content reference rules never forward Reassessment copies to shared FMAP; original FMA behavior remains. Existing ordinary FMAP content-only writes retain inherited last-write behavior.
- Complete Setup uses a canonical conditional completion claim before PAP/workflow effects and applies assigned published active/nominated FM Team Member primary/alternate + Active Administration policy. A mixed batch can retain earlier claims if a later claim conflicts, but writes no partial PAP batch; explicit manual sync remains the recovery path. The demo route also requires internal-dev allowlisting and canonical project authorization.

Observed verification: frontend2794 passed/17 skipped; backend3347 passed/18 skipped,255 suites passed/1 skipped. Angular production build passed with budget/CommonJS warnings; scoped ESLint and backend syntax checks passed. Actual preparation helper, outside Jest with isolated external storage, passed concurrent/repeat calls and preserved edits/originals. Full backend lint reports65 errors/21 warnings in untouched files/generated assets; not green.

Three independent follow-up specialists approve the scoped code/security boundaries and identify no further mandatory-test defect. Authenticated Chrome passed five unique two-source rows, fixed-date/inclusive-period Year filters and Show All, viewer controls, correct source links and live FMAP entrypoint. Accept edits target only the independent copy, adopt canonical v2, survive reload and leave original FMA unchanged; same retained component locks historical Year and restores current-Year editing. Explicit role fixtures verify FM Team/non-FM-Team and historical/current creation gates after project hydration. These controlled API proofs do not establish remote persistence or deployed authorization. No shared-data write, real workflow start, backfill, commit, push, PR or deployment. Existing Administration projects require separately approved explicit preparation, not automatic page-open repair.

Release hold: native local proof is complete, but production deployment is not authorized. Pin compatible previous frontend/Functions/reference artifacts and deploy the three together; rollback must preserve copies, annual records and PAP/workflow history. Deployed upstream JWT validation remains unverified; code review assumes that trusted identity boundary. See repository tasks/1535931/code-flow.md section15 and SPEC-cra-two-source.md. Related: [[M6 Operations and Testing]], [[M6 Project Workflows]].

## CRA two-source dev publication — 2026-11-15

Supersedes only the earlier no-publication status: owner requested dev PRs after local acceptance. Published Active/non-draft [frontend PR111219](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111219), [Functions PR111217](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111217) and [reference PR111218](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/111218). All target dev, associate1535931 and cross-link companions; exact15/13/16-file scopes and source commits were read back from ADO. No local environment/settings in PRs; original working trees preserved through clean dev worktrees.

Latest integrated verification: frontend2945 pass/17 skipped; production build pass with budget/CommonJS warnings. Backend3408 pass/18 skipped/1 unchanged `regionalFocalService.test.js` failure expecting a removed local debug focal mock; reproduced on pristine dev6eae29a (15 pass/1 failure). Frontend audit fixtures were integrated with current dev document discovery; no production behavior was weakened for tests. Normal commit hooks passed. Isolated authenticated Chrome re-proved both sources, filters/viewer navigation, independent copy save/v2/reload/original isolation and retained-component Year/role gates; two screenshots attached to ticket1535931/frontend PR.

Owned temporary worktrees/previews/tabs cleaned. No auto-complete, merge, deployment, shared business writes, real workflow starts or preparation/backfill. Coordinate all three releases and retain previous compatible artifacts; existing Administration projects still need separately approved explicit preparation. Related: [[M6 Operations and Testing]], [[M6 Project Workflows]].

## Processing CRA synchronization clarification — 2026-11-15

Owner confirms that edits to original CRA during processing-processing must continue to synchronize into linked FMAP through existing field action outcomes. PR111218 does not remove those update payloads: ordinary control-risk content outcomes now require createdFrom != fm-reassessment, so original/missing/null-source records retain the project/actionPlanId-scoped forward sync. The discriminator is record provenance, not project phase.

Ordinary content forwarding is disabled for every Reassessment copy because Accept content is independent and other visible actions are edited directly in live FMAP. Reverse FMAP content outcomes exclude only independent Reassessment Accept targets, retaining original/non-Accept propagation. The mitigation-type outcome is special: it is suppressed only while the Reassessment copy remains Accept; non-Accept promotion retains the update path, with companion backend ownership validation.

Risk: an original Processing CRA incorrectly tagged createdFrom=fm-reassessment would be blocked regardless of phase. No such data issue was established in this clarification. Existing real-rule regression cases cover original missing/null/FMA provenance and project/link scoping. Source inspection only in this clarification; no application/PR changes or runtime data writes. Related: [[M6 Project Workflows]].

## Heading bug1552678 — 2026-11-16

Reproduced the old `Overall Control Risk Rating` on the actual local Angular page with isolated read fixtures. Corrected the heading/section title to `Overall Control Risk Assessment for All Agencies Covered` and its collapse accessible name, following explicit ticket wording; the attached Figma crop includes an extra `FM`. The separate rating input label and all rating/confirmation/data logic remain unchanged. Browser after-proof passes heading/title, no overflow and collapse/re-expand with zero writes; production build passes with budget/CommonJS warnings. Isolated current-dev worktree preserves user changes; publication will be recorded after read-back. Related: [[M6 Operations and Testing]].

Heading publication: Active/non-draft dev [PR111237](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111237), exact commit `ff51de4e31d8e909c45d1d580db2a30271b1a6c4`; ADO verifies1552678 linkage and one-template scope. Before/after screenshots attached, normal hooks pass; no merge/deployment. User also requested1552872 (Mitigate/Monitor to Accept must hide and not require Setup Details); that functional bug is separate work.

## Accept transition setup bug1552872 — 2026-11-16

Exact QA project E-056216-001 reproduced Accept And Document with visible Setup Details, without business writes. Root cause: section visibility was unconditional, and entity validation evaluates required setup fields regardless of rendered sections, blocking the mitigation-type save. Guarded the section and eight applicable required-field/date rules only for Accept FMAP; retained stored values, FC/FMC/FSMA and basic-field requirements. The FMAP detail Complete Setup button/handler are inapplicable for Accept; migration-list completion and backend production code are unchanged. Original Processing CRA action outcomes are untouched.

The real-rule19-case suite fails9/passes10 against pristine reference4dc82a1 and passes19 against the fix;69 existing synchronization cases also pass. Full frontend2945 pass/17 skipped, build/scoped lint/format pass with budget/CommonJS warnings. Independent code/coverage reviews approve with no mandatory findings. Authenticated local Angular with exact metadata/Core/role fixtures passes Monitor/Mitigate→Accept autosave, hidden section/quick-nav/completion, committed setupv4/copyv2 with one counterpart/cleared intent, reload preservation, and restored required setup when switching back. No actual business persistence/deployed-metadata claim. Deploy reference metadata + frontend together; Functions change is logic regression coverage only. Related: [[M6 Project Workflows]], [[M6 Operations and Testing]].

### Verified publication for1552872

Published Active/non-draft dev [frontend111247](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111247), [reference111248](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/111248) and [Functions tests111249](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111249). Read-back verifies1552872 association, companion links and exact2/9/1-file scopes. Exact source commits:15a4a9626193d5a02338d968883c86e88b2cccdb,7a9c7be4b2b1ca9a717d45dc7246184656ba99fc,30ea33313f1604abb309a948f77e5c1465b5324f. No local configuration or backend runtime edits.

Screenshots attach to the ticket/frontend PR; normal hooks complete, with test-only paths explicitly linted/formatted/tested outside the backend hook glob. Full backend3433 pass/18 skipped/1 unchanged regionalFocalService debug-mock failure remains disclosed. Runtime rollout needs frontend + refreshed reference metadata; Functions PR is tests only and requires matching sibling reference checkout. Owned worktrees/previews/tabs/downloads cleaned, original workspace preserved; no assistant-triggered merge/deploy/data writes. Heading PR111237 is subsequently observed Completed on dev at2026-11-16T02:01:01.743Z.

## Five QA fixes and missing annual-data hold — 2026-11-16

Implemented1551892/1552063/1552486/1552487/1551313 in isolated current-dev worktrees; original local configuration/changes remain untouched. Detailed code flow and verification are in repository `tasks/1535931/code-flow.md` section19.

- Remarks now select the latest valid **planned** completion calendar date before today, bounded by selected year; project/setup links remain strict. REG E-054172-002 shows2025 `its complied` rather than not-yet-due2026 `complied 26`. This supersedes the prior BA-deferred/exact-year selector; already-due current-year quarters remain eligible and blank latest text is not replaced with older text.
- Overall Inherent requiredness is real control behavior without blocking date/methodology autosaves. The local FM Action Plan extras wrapper now matches navigation width.
- Administration source choices omit original PAM, without deleting its master value, changing original Processing outcomes or losing stored PAM display. An exact known excluded selection renders hidden/disabled; unknown IDs do not become options. Cold ruleset initialization matters when certifying the UI: late async option evaluations can race independently of this fix.
- One active FM Reassessment Report per project uses the **real report document** canonical key, project partition, concrete ETags and conditional type-transition batches. No slot/container/UUID filename scheme. Generic POST reserves the namespace; fresh reads are project/type bounded; overlapping read/write responses reconcile authoritatively. The UI adopts transitioned IDs without file moves/deletes. Stage files before switching metadata; retain previous/staged SharePoint files and original duplicate-name behavior. Existing duplicate reports stay visible/editable/removable; ambiguous replacement requires explicit cleanup. Alias references to one physical historical file are not automatically repaired.

Verification: frontend2975 passed/17 skipped; production build and scoped lint/syntax/format pass, with existing bundle/CSS/CommonJS warnings. Backend3472 passed/18 skipped/1 unchanged regionalFocalService debug-mock expectation failure, not all-green. Code/security findings were corrected; focused closure reviews have no remaining demonstrated blocker. Authenticated Chrome with local candidate assets and isolated external APIs/roles/SharePoint fixtures exercises Remarks, required/independent saves, matching200px nav cards, FMAP source choices/legacy display, native report file selection/replacement, failed upload and stale recovery. Actual helper execution outside Jest with isolated Cosmos storage proves race/CAS/atomic promotion/rollback/demotion/tombstone/query-policy behavior. No shared business writes, real workflow, live Cosmos/SharePoint persistence or deployed-auth proof is claimed.

**1552911 is not a completed code fix.** Readonly DEV E-053291-001 has only2024 FMA records: annual `5356a2c2-d6f3-4d1c-9539-dfb4c2833f46` has raw/published substantial and confirmed true; original `be4f2f8f-9d6a-4d69-a7d6-5d9c3caa9d39` is also2024. Exact2026 queries return empty. Listing reads project/latest-across-years, while Reassessment correctly requires selected2026. Obtain authorized annual preparation/data-team handling; do not relabel2024 as confirmed2026 or bootstrap through GET.

Rollout requires compatible Functions/frontend plus refreshed source metadata; no merge/deployment is authorized by these checks. Rollback must pause report mutations, restore compatible previous artifacts and preserve report/retired references, annual data and SharePoint files—not use hard deletion as compensation. Related: [[M6 Operations and Testing]], [[M6 Project Workflows]].

### Verified dev PRs for the five QA fixes

Published/read back Active/non-draft dev [frontend111275](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111275), [Functions111273](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111273) and [reference111272](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/111272): exact19/5/2-file scopes and source commits `ab5222507c9f07f562cc803a5936c4ef877c5c7b`, `1e2624eb8ee9c0f5804c61def0200dd391f3e510`, `4cb5151e86f493f98ce2a2c75547111541316d48`. Intended bug links/companion links verified;1552911 is excluded from code-resolution links.

Frontend rebased over two intervening unrelated dev demo-color templates, then full2975/17 and production build re-pass. Normal hooks complete; backend test-only paths checked separately. Three scoped screenshots attach to four QA tickets and frontend PR. Owned worktrees/preview/tabs/downloads/disposable scripts cleaned; original workspace, localhost services and shared QA Chrome profile preserved. Evidence `/tmp/m6-six-qa-results.json`; no autocomplete, merge, deployment or data repair. Owner decision on1552911 remains pending.

### 1552911 evidence boundary and lifecycle clarification

Clarification requested by owner: the observed queries exclude deleted records, so the proven finding is no active2026 FMA returned—not proof that2026 was never created. The two2024 records have different source roles (original FMA versus Reassessment), not duplicate annual snapshots. Listing uses project/latest-across-years semantics; it need not read the same document as the selected-year page. Readonly open does not initialize data; lazy creation on user edit is separate from published-value carry-forward. Missing2026 explains the blank page, but migration responsibility, preparation/rollover execution and deletion history have not been traced. Do not attribute fault or perform a shared-data repair without authorization.

## 1552911 owner-approved current-year Listing correction — 2026-11-16

This supersedes the earlier pending annual-data decision. The owner chose a **code-only Listing policy**, not a data repair: live FM Risk Rating uses only the current calendar-year Reassessment snapshot (2026 now), with no project-global, prior/future-year or yearless substitution. Missing values retain the standard No Data/no-indicator presentation. Existing published/legacy-root semantics are unchanged. Original Pre-Mitigation FMA and immutable Q2 2026 historical-source selection remain independent.

Implementation carries three lookup maps using existing APIs. One additional parallel current-year request is made per Listing fetch, not per project; the pre-existing all-year historical read remains. Review identified a Q2 regression from reusing the annual map; the corrected source separation and real-helper combined tests close it. Focused75 pass, including a2027 clock and old/future/yearless/timestamp boundaries, original FMA and historical Q2 retention when annual data is missing. Code/security/coverage closure reports no demonstrated mandatory blockers.

Final native Chrome evidence with candidate assets and **actual DEV data** on E-053291-001 shows live FM Risk No Data, original Pre-Mitigation Substantial and historical Q2 Substantial. An explicitly **isolated HTTP fixture** shows2026 published Moderate versus draftHigh, original Substantial and Q2 High stored on2023; the same smoke passes after currentdev integration. These are not shared-data updates; business writes were blocked. Screenshots attach to1552911; evidence `/tmp/m6-1552911-current-year/`.

Published/read back Active/non-draft [dev PR111322](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111322), exact `8c5035996cb29b67418a30bb330327cf86acb5fc`, five files,1552911 association and no autocomplete. PR111275 was already Completed with its source branch deleted, so it was not reopened. No backend/reference/container/auth/dependency change, migration or midnight refresh timer is part of this follow-up.

Final integrated frontend2975 passed/17 skipped; production build/scoped lint/format/hooks and rebased native smoke pass, with existing budget/CSS/CommonJS warnings. The confirmed Listing resolution and two labeled screenshots are on1552911 (comment20290898). Preserve original local changes and the upstream APFS function-key correction. Rollback is frontend-commit revert/redeploy only, with no data/schema/file rollback; no assistant merge/deployment/data repair. See repository flow section20 and [[M6 Operations and Testing]].

## 1551997 reopened Cancel-upload enhancement — 2026-11-16

Latest QA comment20287335 reports selecting a new file then Cancel still creates it in SharePoint. This is separate from the explicit saved-document deletion already fixed/verified in111177; preserve that history and deletion path.

Only Reassessment enables deferred mode on the existing shared upload widget. The existing local picker holds a File reference until Save; Cancel/Close/Escape/pre-Save navigation do not upload or persist metadata. Other shared consumers retain immediate upload. Save uses existing folder/create-only conflict configuration, then Core metadata, locking editing/dismissal while pending. A successful upload URL is reused after metadata failure. Never delete previous/failed-Save files as compensation for an ambiguous metadata outcome.

The rendered native-file-input/external-store regression was RED1/15, then focused86 pass with eight behavior cases, including policy-aware conflicts and source/removal/reselection/default-mode transitions. Full frontend2983/17, production build/scoped lint/format and specialist closure pass; existing budget/CSS/CommonJS warnings remain.

Actual REG1005706 MKL was inspected read-only. Local-candidate native DEV10014924 F9K proof seeds unchanged form controls and isolates Graph/Core HTTP state: Cancel/Close/Escape each close with zero writes and prior report retained; explicit Save makes one create-only PUT then one reference. No live SharePoint/Core mutation, auth/schema/backend/reference change or deployment. Evidence `/tmp/m6-1551997-cancel-upload/`; repository flow section21. Related: [[M6 Operations and Testing]].

Follow-up [dev PR111342](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111342) is Active/non-draft, source3523fc4d2b09bff1b43da7f9cdc0170a73e81852; readback confirms exact six-file scope,1551997 link, complete description and no autocomplete. Both fixture-labeled screenshots and ticket comment20291647 attached. Normal hooks passed; current dev required no rebase change. No merge/deploy; ticket stays Active for review and deployed QA retest.

Owner requested excluding the README addition. Follow-up dd6f0c33b53c842f2f327aaa3348c89f7860f09f removes only those eight documentation lines; PR111342 readback now contains five implementation/template/test files and no README diff. Pre-existing README content and all behavior/tests remain unchanged; Markdown formatting passes. No behavioral test rerun for this documentation-only revision.

## 1551313 latest underline follow-up — 2026-11-16

Latest QA comment20291794 asks to remove the FM Action Plan link underline. The page-local `.related-links a` rule explicitly enabled it; only `text-decoration` changes to `none`. Blue color, semantic RouterLink, native focus outline, earlier CRA grouping/divider/white-card width and shared links are unchanged. No README, template, TypeScript, test or backend changes.

Native local-candidate Angular app on DEV origin with isolated Core fixtures was RED before fix, GREEN for normal/actual pointer hover/keyboard-focus/mobile states. Pointer hit-test waits until the global overlay clears; responsive projected/fallback template focus is synchronized before native Enter, which reaches the same project's FMAP. No page errors or business writes. Production build/Prettier and normal hooks pass; existing budget/CSS/CommonJS warnings remain. No new UI unit tests or unrelated suite rerun. REG SSO was completed, but1005706 showed empty original-FMA context; candidate evidence is not deployed REG certification.

Published Active/non-draft [dev PR111353](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111353), sourcef8e111ed074a1db5136ff056a6b04cd3085b6be5; exact one-CSS-file scope,1551313 link, full description and no autocomplete verified. Screenshot and ticket comment20292098 attached. No merge/deploy; Active for deployed QA retest. Evidence `/tmp/1551313-navigation-evidence.json`. Related: [[M6 Operations and Testing]].

## Four QA source/initialization tickets — 2026-11-16

| Ticket | Finding and delivery |
| --- | --- |
|1553595|First Reassessment construction from original FMA now omits dateOfFma/scopeMethodology/conclusionSummary. Official ratings/confirmation, existing edited destinations and prior-annual rollover are preserved. No destructive repair/backfill. Functions PR111369,78345c8c4c12cc25e125162b9cbb04584356bc2f.|
|1553272|Actual REG1005706 original FMA has no inherent overrides in core root/publication; its UI uses assessment/project defaults. Reassessment now loads latest matching entityDescription/entityRiskRating and overall-description/overall-value, preserving published override/gate policy, indicators and reporting-year independence. Frontend commit13b868fd70a8f4eb3f7cd08c4dc91f32f84bfd43.|
|1551456|Shared valid CRA projection supplies existing-description choices from independent Accept copies and eligible live FMAP, isolated by project/EA-IA/category with Show All semantics. Creation/detail clear stale loads and reject stale/context/draft/permission changes; detail receives the real list contract. Frontend commit4d1635a2c.|
|1552488|Fresh REG reload initially verified setup31ca4e41 only under Yerevan Municipality, not Ministry/CNCO. Current FM Setup responsible remains authoritative; agencyIds are separate Responsibility chips. Regression5b326ad95 covers async save then reload, not the separate kept-open-tab flow corrected below.|

Frontend [dev PR111370](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111370) is Active/non-draft, exact10files,1551456/1553272/1552488 linked. Functions [dev PR111369](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111369) is Active/non-draft, exact2files,1553595 linked. Full descriptions/companion links/source commits/no autocomplete read back; comments20292692/20292693/20292695/20292696 and three correctly labeled native screenshots attached. No README/auth/schema/dependency/reference edits, merge/deploy or shared business writes.

Verification: backend entrypoint/publication RED2/9 then GREEN11; frontend semantic RED8/84, focused101 before deleting one forwarding-only detail test, final full2998pass/17existing skips. Production build/scoped lint/format/normal hooks pass with existing budget/CSS/CommonJS warnings. Full Functions3475pass/18skip/one unchanged regional-focal local-debug mock mismatch; clean reference sibling resolves cross-repository fixtures. Code/security approve; coverage closure approved after deleting the wiring-only test, without claiming separately exercised detail persistence.

Native local-candidate proof uses DEV origin with isolated Core/M3 agency transport and captured QA inherent values. Blank Date/Scope/Summary assertions wait for real constructor-output record ID/ETag hydration, avoiding a false pass on unloaded controls. Parent→New Action→native agency/category/radio selection displays both content sources and applies only a local draft before Save. Inherent Entity Substantial/Project Moderate descriptions and dots match captured FMA defaults. Actual REG reads confirm source shape and already-correct reassignment; not a deployment certification. Evidence `/tmp/m6-qa-four/publication-evidence.json`. Related: [[M6 Operations and Testing]].

## 1554227 Accept-and-document primary links — 2026-11-16

Latest QA requires Accept mitigation actions to be plain text, superseding the earlier primary detail-link presentation. Actual authenticated/read-only REG1005708 reproduction found6 Accept rows with6 primary anchors. The narrow component change gates by canonical ACCEPT_AND_DOCUMENT_MITIGATION_TYPE, preserves text/em-dash fallback and normal FMAP href/query/new-tab safety for other types. Separate source-transition recovery controls, records, permissions, ratings and global routes remain unchanged.

Native candidate with isolated Core/agency transport confirms no Accept anchor/link-focus target and an inert native click; Monitor retains its expected FMAP/year/user/target/rel. No page errors/business writes. Full frontend2998pass/17existing skips, production build/scoped TS/template lint/format and normal hooks pass; existing budget/CSS/CommonJS warnings remain. No new UI tests or README change.

Published/read back Active/non-draft [dev PR111377](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111377), source58c26f8aa8c742b715cf5ffa62cb31a336b88951, exactly2component files,1554227 linkage/full description/no autocomplete. Comment20293028 and labeled candidate screenshot attached/read back. Based on current dev415af9cf8, which includes the owner-merged111370. No assistant merge/deployment or data repair. Evidence `/tmp/1554227-evidence.json`. Related: [[M6 Operations and Testing]].

## 1554254 completed Accept eligibility and1552488 tab-return freshness — 2026-11-16

1554254: the existing field-save path commits the independent Accept copy correctly, but FMAP Setup previously included its completed Accept source. The collection now excludes canonical Accept records only for FMAP setup, retaining valid pending transition intents for recovery. No retirement flags, soft deletion, new containers or source/history rewrites; PAP monitoring and inactive non-Accept behavior remain unchanged.

1552488: earlier fresh-reload evidence did not cover keeping Reassessment open while editing a source in another tab. Native Chrome reproduced persisted EA/IA changing A→B with no source reread and stale placement under A. A component-scoped window-focus event now delegates through the facade to a dual-source refresh, replacing category rawTableData only. Annual snapshots, ETags, drafts, publication/confirmation and saving locks remain independent; this path does not initialize workflows or call save endpoints.

Review identified two concurrency interactions and both were reproduced before correction: a failed rating write could restore old category rows after a successful refresh, and a rating write started during refresh could invalidate its shared annual-read generation. Rollback now captures rating fields only; source freshness uses context identity/project/year/Show All plus request cancellation, not the annual writer's loadRequestVersion. The six order/outcome cases cover writer-first/refresh-first with200/412/503; same-context supersession and previous-context rejection are also guarded.

Verification: original Accept regressions were RED4; concurrency extension was RED5, then focused159 pass and final frontend3012 passed/17 existing skips. Production build and scoped ESLint/Prettier pass with existing bundle/CSS/CommonJS warnings. Code, security and coverage specialists closed all required findings. No README changes.

Actual REG1005706 MKL was inspected read-only after hydration (three agency cards, seven setup sources and seven independent Accept sources). Native candidate proof uses DEV assets with isolated Core/M3 transport: A→B moves after actual tab return with exactly two source GETs and no annual reads/writes; native Monitor→Accept triggers the existing five-write transition, one independent copy, empty FMAP Setup and retained CRA content. This is not deployed REG certification or real shared persistence. Evidence and labeled screenshots: `/tmp/m6-reassessment-followup/1552488-browser-candidate.json`, `1552488-candidate-agency.png`, `1554254-native.json`, `1554254-fmap-candidate.png`.

Regional Focal overlap: existing Functions PR111383 independently merged into dev4a1583f7 during this work, so no duplicate backend fix is published. A local HTTP probe executed that actual merged invalidator on a real three-node Redis Cluster: old MULTI failed with EXECABORT, direct single-key invalidation returned200, removed target regional keys and preserved Country Focal/other keys. This does not recover the missing original DEV exception text or certify a post-rollout Settings Save; the owned probe cluster was stopped. Related: [[M6 Regional Focal Resolution]] and [[M6 Operations and Testing]].

Published/read back Active/non-draft [dev PR111394](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111394): commits `af5a68b7978ede3417eefe40ed448e1ea8be8eaf` (1554254) and `e9348df3f2d448b4c180df2ced441ce25b60527b` (1552488), exactly eight source/test files, both work-item associations, complete description/screenshots and no autocomplete. Normal hooks pass. An explicit inverted eligibility predicate killed all four transition regressions; the exact original predicate was restored before committing.

Ticket comments20293287/20293288 and their distinct isolated-candidate screenshots were read back with the PR associations. Both tickets remain New for review/deployed QA retest; no assistant merge or deployment. Rollback instructions in the PR revert the two frontend commits in reverse order without altering stored data. Final publication evidence: `/tmp/m6-reassessment-followup/publication-evidence.json`.

Owned candidate preview, two QA tabs, four worktrees and disposable Redis scripts were removed after publication. Original dirty checkouts, user localhost4200/7071 services and shared QA Chrome were not modified or stopped; evidence files/screenshots remain outside the repositories.

## Action Progress FM Reassessment destination — 2026-11-18

Reported QA URL: `https://dev.m6.sovops.adb.org/projects/E-048414-006/action-plans/fmap/monitoring/d7c08fb6-53a8-4db3-ad96-0c8c630f1d01`. Both the sidebar anchor and its parent mat-list-item independently hard-coded the legacy `/fm-reassessment` route. The monitoring component now reuses Action Setup's `reassessmentPageCommands` computed value on both handlers and preserves query parameters, opening `/projects/:projectNumber/financial-management-assessment/reassessment`. The legacy route remains unchanged; no backend, data, permission or workflow change.

Verification: production Angular build and scoped ESLint/Prettier pass. A disposable ChromeHeadless smoke rendered the actual monitoring template with the real Angular Router and exercised both anchor and outer-row clicks, preserving the project plus year/user query parameters (2/2 pass); no permanent UI/wiring test was added. The supplied DEV URL currently stops at ADB Go SSO. This is isolated rendered-navigation evidence, not authenticated/deployed QA acceptance. Build warnings remain for initial/CSS budgets and moment CommonJS imports. Related: [[M6 Operations and Testing]].

Published/read back Active/non-draft [dev PR111808](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111808), source `74ca5118670191bdfcbf7298e4f5e8f76e8fcf11` on `fix/fmap-progress-reassessment-link`: exactly the monitoring TS/HTML files, full description/SSO limitation and no autocomplete. Normal hooks pass. Rollback is a frontend revert through dev plus redeployment; no data repair is required. No merge/deployment or shared business-data writes.

## Complete production promotion — 2026-11-18

User requests the complete FM Reassessment feature and all related bug fixes, including the standalone migration utility. Explicitly confirmed targets: **m6/m6-functions/m6-reference → prd; sovops-m6-default → main**. Worker pipeline deploys production from main; prd lacks some restored Reassessment workflow/mail foundations. This request authorizes PR preparation, not merge, deployment or production migration.

| Repository | Missing completed source PRs |
| --- | --- |
| m6 | 109498, 111003, 111095, 111094, 111132, 111177, 111189, 111194, 111195, 111196, 111219, 111237, 111247, 111275, 111322, 111342, 111353, 111370, 111377, 111394, 111808 |
| m6-functions | 110417, 111051, 111217, 111249, 111273, 111369 |
| m6-reference | 110415, 111218, 111248, 111272 |
| sovops-m6-default | 110416 |

Scoped source patches are applied on fresh production baselines, never by merging dev or replacing entire shared files. Older patch-equivalent changes already in production remain in place (notably stale-confirm110024 via110025). Abandoned111096 is not revived; approved dual-source CRA replaces that proposal. Unrelated FM Activity, FA, Regional Focal, notification and SharePoint utility changes are excluded. Production shell UCSR/external-panel behavior is retained; no README, environment, dependency/lockfile or generated-output changes.

Independent code/security/coverage review identified and closed additional feature-path defects carried by the source: worker first-seed1553595 parity; migration server-side ETag predicate with a corrected storage fake; rejection of generic Reassessment document DELETE to preserve versioned tombstones; point-loaded FMAP origin ETag forwarded and compared before source-transition writes. Existing snapshot edits and rollover are preserved. Source-rule tests reuse M6_REFERENCE_ROOT instead of overwriting the existing unrelated /tmp/m6-reference fixture.

Final observed suites: frontend2776pass/21inherited skips, Functions3434pass/18skips, worker1076pass/7skips, reference8067pass. Frontend/worker production builds, internal e2e-tool typecheck/build and scoped lint/format pass with existing budget/CommonJS/worker advisory warnings. New failures were proved before fixing (migration1, document2, stale-origin2); final focused backend102/frontend32 pass. Actual HTTP migration dispatcher/runner/planner dry-run plans2 synthetic targets with zero writes and verifies400/403/503; actual compiled worker service exercises first seed, published category baseline, preserved annual edits, repeated seed and missing-category CAS. External stores/actor/cache/SignalR boundaries are isolated; no real production data apply or cloud certification is implied.

**Deployment remains NO-GO without operator release gates:** inherited Critical/High dependency advisories require triage/risk decision; gateway/origin must verify JWT and LOCAL stay unset; canonical data readiness/backups and existing-project preparation need approval; reference metadata (including retired rules) and API/worker/frontend artifacts must be coordinated. Rollback before canonical writes can restore prior compatible artifacts; after migration/user edits, freeze affected writers/jobs and reconcile journal/post-ETag state rather than restoring obsolete raw FMAP ratings. SharePoint recovery is exact-item recycle-bin restoration plus reviewed metadata repair, never folder cleanup. Related: [[M6 Operations and Testing]], [[M6 Project Workflows]], [[M6 FM Reassessment Confirm Button State]].

Full provenance/review/check artifacts: `/tmp/m6-reassessment-production/`. This complete promotion inventory supersedes the earlier explicitly scoped ten-PR snapshot, not its historical evidence.

### Published coordinated production PRs

| Repository | Target | PR | Source commit | Verified files |
| --- | --- | --- | --- | --- |
| m6 | prd | [111833](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111833) | d189802a91cab4fe972c65693c603ad669f13f22 | 118 |
| m6-functions | prd | [111831](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111831) | 0e3ab26e7326906d2c010009ed1d490eccbdbfef | 44 |
| m6-reference | prd | [111832](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/111832) | 0a8359315e92534ff0207d474a47869309663427 | 38 |
| sovops-m6-default | main | [111830](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/111830) | 7bac0571c4c245f2542f251259c81679d6b518f8 | 6 |

All are Active/non-draft, cross-linked, associated with1535931 (worker also1553595), without autocomplete. Exact descriptions, frozen production bases and every paginated changed-file entry were read back; reference includes all six new definitions. Normal commits/hooks/pushes pass. Existing unrelated source checkouts remain untouched. Publication manifest `/tmp/m6-reassessment-production/published-release.json`; complete source PR metadata, all three specialist reports and ticket-association readback remain alongside it. No merge, pipeline deployment, production scan/apply or business-data mutation was performed. Deployment NO-GO gates above remain explicit in every PR.

## 1553595 reopened — missing Temporal DEV writer correction, 2026-11-23

QA comment20325113 (2026-11-20) reports copied Date/Scope/Executive Summary on REG project1005958-000. The Functions fix111369 was completed into dev on2026-11-16, but the current worker dev source12316d80 still allowed all four original FMA plain fields in `src/services/fm-reassessment-snapshots.ts`. The publication path therefore copied `dateOfFma`, `scopeMethodology` and `conclusionSummary` independently of the corrected Functions constructor. Current frontend inputs hydrate the annual snapshot rather than falling back to original-FMA narrative fields.

The worker fix already exists in the still-open production [PR111830→main](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/111830), source7bac0571c4c245f2542f251259c81679d6b518f8. Its published file was read directly: `FMA_FIELDS = ['overallInherentRiskRating']`. Do not recreate the production promotion or merge dev wholesale.

The isolated worker dev branch `fix/1553595-first-reassessment-seed` applies the same allowlist correction. Reworked the existing snapshot regression to require all three manual fields absent on first seed while preserving Inherent/official Control/Pre-mitigation ratings and confirmation. Extended the existing-destination check to protect edited Date, Scope and Summary together. Original source records, existing annual content, publication idempotence, category snapshots and Functions annual-rollover behavior remain unchanged. Exactly two worker files; no README, workflow commands, platform, dependency, auth or schema changes.

Verification: existing stateful snapshot suite RED1fail/14pass before the code change, GREEN15pass afterward. Full worker1,135pass/12existing skips across118passed/4skipped suites; TypeScript build and scoped ESLint/Prettier pass. Actual compiled `FmReassessmentSnapshotsService` with network forbidden creates the new blank manual fields with official ratings/confirmation, leaves original FMA untouched, preserves existing annual edits on reseed, and makes zero network connection attempts. Disposable script removed; evidence `output/1553595-worker-seed-smoke.json`, RED `artifact://295`, GREEN/full/build `artifact://299`.

Live-data boundary: both protected read-only REG attempts ended at ADB Modern Authentication/ADFS; the second allowed identity traffic. Browser relay was unavailable. No live annual record or audit provenance was obtained, so this confirms a source-code writer defect, not the origin of project1005958-000's existing values. **Do not auto-clear existing annual records or hide their saved values in the UI**: they may contain legitimate edits. No data repair or deployment was performed.

Build provenance: worker build452574 (2026-11-19, dev source12316d80) is Partially succeeded, with an existing Snyk SAST error and deploy-variable warnings. This report does not certify REG stage deployment. Source/build/access evidence is under `output/1553595-worker-build-*.json` and `output/1553595-reg-*.json`.

### Published missed-writer follow-up

[Worker DEV PR112353](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/112353), source `4edd79866c95080fed76640660b446682a035bf9`, is Active/non-draft, target `dev`, mergeStatus3/Succeeded, ticket1553595 linked across projects and no auto-complete. Complete remote scope is exactly the snapshot service and its existing regression file; no README. Normal commit hooks pass. Existing [production PR111830→main](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/111830) remains Active/clean at7bac0571 and already contains the same allowlist; it was not modified or duplicated.

QA discussion updated with comment20332723, explicitly separating the confirmed worker source defect from the unverified persisted REG record. Final source/PR/test/access/build manifest: `output/1553595-worker-publication.json`. The temporary constructor script and owned browser tab are removed. Existing user Functions changes in `financialAccounting.js` and `apfsAefsUtil.js` remain untouched. No target merge, deployment or data repair.

## Notification destination audit — 2026-11-23

See [[M6 FM Reassessment Notification Destinations]] for the complete app/mail/reminder producer and consumer inventory, canonical-route correction, native click/render proof, immutable historical-email boundary and publication evidence. Coordinated DEV PRs: frontend112370, worker112369 and Functions112368. The Functions PR is deliberately Draft because repository-wide CI coverage remains below unchanged thresholds, although all functional tests pass. Existing production promotions and legacy manual routes remain untouched; no merge/deployment or notification-data repair.

## Production notification and My Task routing follow-up — 2026-11-23

The subsequent explicit production-PR request is complete: existing frontend PRD111833 now includes fd3dfd3fc; worker MAIN111830 includes2751d8b3; Functions PRD111831 includes21092a0f. No replacement PRs, README, auto-complete, merge or deployment. Full source/file-list/description/target/work-item readback and current production-source native/mail verification are recorded in [[M6 FM Reassessment Notification Destinations]] and `output/reassessment-production-route-publication.json`. All functional suites pass; Functions standard CI remains coverage-blocked against unchanged global gates, explicitly disclosed in its existing PR. Reference111832 unchanged. This supersedes the initial-audit statement that production promotions were untouched.

## Production action-table integration follow-up — 2026-11-24

Existing [frontend PRD111833](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/111833) now includes `3d3e8cfc9a76fbb8b7a59f417290e295d49afb77`, preserving the earlier `fd3dfd3fc` notification/My Task routing work. Personalized column freezing was already present; the latest six-file sticky-header follow-up completes action-plan table behavior in this promotion. No new PR or full-dev merge. Two-page Azure readback confirms133whole-release files, original target/work items, Active/non-draft and successful merge preview; auto-complete remains off.

Current frontend verification supersedes the previous all-green count:11focused pass,2,793full-suite pass/1fail/21skips; the sole failure is the same UCSR computed-style assertion independently reproduced on unchanged production. Build, hooks and real four-mode/dialog/drag/reload/scroll native-component smoke pass with local synthetic external dependencies. The PR body and informational thread642097 include the explicit failure, proof/screenshots and unchanged release warnings. All coordinated links and the entire existing security/data-cutover/rollback section are preserved. Other production PRs, target merges, deployment and production data are untouched here; standalone action-plan PR112600 remains separate. Details: [[M6 Reassessment Sources and Frozen Action Tables 1554921 1556152]].

