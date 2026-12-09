# M6 APFS FY2022 Migrated Auditor Opinion Display Diagnosis

## Confirmed cause — 2026-10-22

Local E-046122-003 APFS Monitoring, user MOQ, Ministry of Tourism and Environment FY2022 displays Auditor’s Opinion as `—` although monitoring record `56f14ba5-3e98-4286-a533-d7d5ee875c71` stores `auditorOpinionApfs: apfs-review-response:unqualified` and `properties.migrated: true`.

Targeted temporary runtime logging confirmed the exact transition: before workflow data arrives, `useDirectFields: true` maps the stored opinion to `Unqualified`; after workflow loads, `hasWorkflowTask: true` makes `useDirectFields: false`. The component then reads completed APFS review subsection `C.3.i` instead. `reviewCount: 0`, empty reviewResponse and `isApfsReviewCompleted: false` produce `—`.

This is a source-selection issue, not missing persisted data or a lookup-label problem. The recent actual-submission-date correction only adds a migrated fallback for dates and intentionally did not change opinion/review/status mapping. A corresponding migrated-opinion fallback would require preserving review-response precedence and the deferred-submission rule. Temporary diagnosis logging was removed before implementation.

## Related

- [[M6 Monitoring Actual Submission Date Formatting]]
- [[M6 E-046122-003 APFS Historical Delete Diagnosis]]
- [[M6 APFS AEFS Monitoring Delete Action]]

## Implemented fallback — 2026-10-22

APFS and AEFS now share `resolveMonitoringAuditorOpinion`: a non-empty completed review response remains preferred; if absent, the stored opinion label is used only for records with `properties.migrated === true`. Native M6 records, even within migrated projects, do not revive stored opinions. Existing direct-field paths and APFS Deferred behavior are preserved. An empty result still uses the existing Not submitted / em-dash rule based on workflow review completion.

Regression tests first reproduced both missing-opinion cases (2 failed, 75 passed); after the fix all 77 monitoring mapping tests and the Angular development build passed. Live APFS FY2022 displayed Unqualified and AEFS FY2022 displayed Qualified. Source commit: `0fb841721`. Related: [[M6 Monitoring Actual Submission Date Formatting]].
