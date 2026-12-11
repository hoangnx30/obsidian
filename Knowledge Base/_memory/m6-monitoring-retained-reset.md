---
name: m6-monitoring-retained-reset
description: Keep-mode resets 13 fields and atomically refreshes existing cache.
type: project
modified: 2026-12-11
---

Monitoring cleanup `keepMonitoringItems: true` must preserve the record and monitoring audit history while removing exactly 13 requested top-level fields: submissionType, auditorOpinionApfs, submissionStatus, reviewedStatus, disbReconD7, ineligibleMisuseFraudCorruptionD8, auditLetterUrl, dateUploaded, actualSubmissionDate, acceptanceDate, rejectionDate, isUploadCompleted, reminderLetterUrl. **Why:** retained monitoring must be reusable without previous submission state, and collection reads trust any nonempty Redis hash. **How to apply:** use FINANCIAL_STATEMENT_MONITORING_RESET_FIELDS and the shared cleanup helper. Atomically refresh an existing monitoring hash after reset; leave an absent hash cold for complete Cosmos fallback. Never HDEL a retained monitoring entry. The 2026-12-11 fix uses `setCacheSafe(..., { onlyIfExists: true })`; ordinary cache-write callers retain their default behavior. Do not also remove AEFS auditorOpinion unless requested. False/omitted keep flags still delete monitoring. Test warm and cold cached lists after cleanup, not only Cosmos retention. See [[M6 Monitoring Cleanup Preserve Item Option]].

Published DEV PR [111939](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111939) and PRD PR [111940](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111940), Active/non-draft, exactly two changed files. Target-based full suites passed 3579/3112 tests with 18 skipped each using the existing worktree reference fixture; 16 actual-source in-memory scenarios and scoped lint/format passed per target. No merge, deployment or live cleanup.

The cache-consistency correction is published as [DEV115228](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/115228), head7ea9f727, Active/non-draft with four files and no auto-complete.48focused checks and8real-Redis scenarios pass; target-based full suite retains rule/import failures and low-coverage gates. No merge/deployment or historical cache repair.
