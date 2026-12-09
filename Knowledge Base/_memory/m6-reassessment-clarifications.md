---
name: m6-reassessment-clarifications
description: Confirmed CRA rules implemented on one review branch; verification and baseline limits recorded.
type: project
modified: 2026-12-09T06:44:25.019Z
---

**Implementation update, 2026-12-09.** The user subsequently authorized implementation of1535931/1563212/1563397/1563424. All final code and later fixes use `feat/1535931-reassessment-updates` in each of `m6`, `m6-functions`, `m6-reference`; canonical review worktrees are under `.worktrees/fm-reassessment-updates-1535931/`. Four detached writers were integrated, not published as separate branches. Implemented one selected-PAP state, seven-column CRA, Reassessment-only creation/validation with existing setup UI, FMAP overdue visibility/date edits, and owned Accept-copy soft deletion with retained audit history. Annual ratings, APFS/AEFS Review creation and worker remain unchanged.

Current verification is3471 frontend tests, production build,8567 reference tests, and actual Core loopback authorization/ETag/deletion smoke. Final backend suite has4175 pass/18 existing skips and one preexisting `patchData.test.js` Invalid Cosmos URL import failure, reproduced on unchanged dev. Native authenticated4200 proves viewer locks, enabled Year/Show-All, seven headers, horizontal scroll and real setup navigation. DEV Functions rejects4201 CORS; use4200. Current account lacks FM-Team edit permission on examined projects, so no live creation/deletion/completion or deployed reference updates are claimed.

An experimental server-owned generation journal was removed after review exposed cross-generation and recovery-entrypoint risks. Shared Core, Complete Setup and synchronization stay exactly at dev baseline. Track **GEN-BASELINE-01**, existing nontransactional generation/partial-failure recovery, rather than claiming a retry guarantee or redesigning shared FMAP/FSMA lifecycle in this feature. Dated discussion-only statements below describe earlier sessions, not current implementation status.

Eden answered the seven questions in20392636v3 through comment **20408790v1** on ticket1535931 at2026-12-03T10:13:35.983Z. The full ADO reply was read and verified.

**Due-today selection is now confirmed.** Eden **20439518v1**, created2026-12-09T04:15:05.963Z on1535931, says “I agree with your proposal. Please include today.” The user acknowledged the agreement. Follow-up20433503 was updated to **version3** with one Quarterly mitigation action and multiple monitoring items. Hypothetical30-Jun-2026UTC selects Q2 due today, not Q1 due31-Mar; an outstanding Q2 is overdue only from01-Jul00:00UTC. Full saved content and Eden Person mention were verified after observed HTML quote escaping. Stop treating question7 as pending or asking Eden to confirm it again. The example documents expected behavior, not an implementation claim.

- 1: display latest Q2, not older overdue Q1. Do not infer an unrequested hard block on complying Q2 from Eden's user-process explanation.
- 2: if the selected year has no monitoring items, use the latest earlier-year item only if Not Complied. Specific Dates shares the selected-year boundary. First-future-item fallback within the selected year is approved.
- 3: Save requires mandatory Basic Information; Complete Setup requires mandatory Setup Details. Do not treat this as removing conditional Mitigate/Monitor requirements.
- 4: cross-year planned-date edits are allowed; CRA year follows Planned Completion Date, not annualTargetYear.
- 5: keep APFS/AEFS Review and other FMAP creation-source behavior unchanged.
- 6: Accept and Document with blank Mitigation Action cannot be updated; users create a new CRA item. Eden's deletion follow-up is a technical enhancement proposal, not another unanswered BA requirement. The user considers deletion acceptable in principle and asks about Audit Trail. This is not an implementation instruction and does not extend deletion to other mitigation types or the blank-action update restriction to all Accept items.
- 7: include due-today Planned Completion Dates in latest-past selection using UTC calendar dates, confirmed by Eden20439518v1. Selection is separate from overdue classification. Preserve the end-of-due-day rule from20408790v1 and do not overwrite Complied/Cancelled statuses.

No implementation or project-data change was performed. The due-today BA concern is resolved. For Accept deletion, recommend soft-deleting only the Reassessment copy and preserving one Delete event with actor, timestamp, agency/category and before-delete content. The earlier read-only actual-processor smoke showed Reassessment omitting `/deleted=true` events despite rendering Create/Update; source tracing also showed active-only risk IDs would lose deleted-item history after reload. Track AD-AUDIT-01/02 in the feature note before implementing. FMA's processor has a soft-delete presentation pattern to reuse. Do not alter annual agency/category ratings or cascade into nonexistent FMAP/PAP records.

At the user's request, replied to Eden item6 in new English HTML comment **20409271v1** on1535931 at2026-12-03T13:10:11.300Z. It proposes the soft-delete/audit behavior above and explicitly says audit support is not yet implemented. Fresh ADO readback verified exact text and the Eden Person mention. Original20392636v3 remains unchanged; no application or project-data writes.

Item5 was initially closed too broadly, then corrected after the user identified APFS/AEFS Review creation. Each review has a + New Risk Item dialog, saves drafts to E.5 review.actionPlans and promotes eligible non-Accept and Document actions to core:fm-setup at completion. Dialog prefixes are apfs-review/aefs-review, separate from fm-reassessment, with shared downstream dependencies. Eden20408790v1 now explicitly confirms preserving existing behavior in other creation sources. There is no standalone FMAP-list creation route, but that is not proof of a single creation source. Local UI creation was not exercised because SSO blocked access.

For item8 the user clarifies that the first Figma link is the create-risk/action screen and the second is the latest main Reassessment UI. Withdraw the concern that these are conflicting screen versions. The user approves items9,10,11: retain External Audit instead of the duplicated mockup label; make monitoring date/status/remarks/link use the same selected PAP; keep overdue uncomplied items visible in Active without reactivating Complied/Cancelled. These approvals are not an implementation claim.

For item6 preserve the user's legacy context when asking BA. Accept and Document has no FMAP item, and Risk Description historically displays as plain text rather than an FMAP hyperlink. Do not invent an FMAP navigation target for that source.

**Why:** distinguish confirmed BA rules, outstanding details and implemented behavior. **How to apply:** use Eden comment20408790 for the answers to20392636v3, keep the original item numbers, and retain the creation/main-screen distinction. Related: [[m6-reassessment-utc]], [[M6 FM Reassessment Revamp Ticket 1535931]].
