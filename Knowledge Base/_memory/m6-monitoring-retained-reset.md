---
name: m6-monitoring-retained-reset
description: Keep-mode clears 13 submission fields and invalidates cache.
type: project
modified: 2026-11-19T00:00:00+07:00
---

Monitoring cleanup `keepMonitoringItems: true` must preserve the record and monitoring audit history while removing exactly 13 requested top-level fields: submissionType, auditorOpinionApfs, submissionStatus, reviewedStatus, disbReconD7, ineligibleMisuseFraudCorruptionD8, auditLetterUrl, dateUploaded, actualSubmissionDate, acceptanceDate, rejectionDate, isUploadCompleted, reminderLetterUrl. **Why:** retained monitoring must be reusable without previous submission state. **How to apply:** use FINANCIAL_STATEMENT_MONITORING_RESET_FIELDS from m6-functions/src/constants/financialAccounting.js and the shared cleanup helper; invalidate changed monitoring cache entries. Do not also remove AEFS auditorOpinion unless requested. False/omitted keep flag retains deletion behavior. Initial actual-source 16-scenario in-memory smoke passed; initial full suite had 55 unrelated sibling-reference rule failures. See [[M6 Monitoring Cleanup Preserve Item Option]].

Published DEV PR [111939](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111939) and PRD PR [111940](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111940), Active/non-draft, exactly two changed files. Target-based full suites passed 3579/3112 tests with 18 skipped each using the existing worktree reference fixture; 16 actual-source in-memory scenarios and scoped lint/format passed per target. No merge, deployment or live cleanup.
