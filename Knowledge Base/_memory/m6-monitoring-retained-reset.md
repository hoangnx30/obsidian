---
name: m6-monitoring-retained-reset
description: Keep-mode resets 13 fields and atomically refreshes existing cache.
type: project
modified: 2026-12-11
---

Monitoring cleanup `keepMonitoringItems: true` must preserve the record and monitoring audit history while removing exactly 13 requested top-level fields: submissionType, auditorOpinionApfs, submissionStatus, reviewedStatus, disbReconD7, ineligibleMisuseFraudCorruptionD8, auditLetterUrl, dateUploaded, actualSubmissionDate, acceptanceDate, rejectionDate, isUploadCompleted, reminderLetterUrl. **Why:** retained monitoring must be reusable without previous submission state, and collection reads trust any nonempty Redis hash. **How to apply:** use FINANCIAL_STATEMENT_MONITORING_RESET_FIELDS and the shared cleanup helper. Atomically refresh an existing monitoring hash after reset; leave an absent hash cold for complete Cosmos fallback. Never HDEL a retained monitoring entry. The 2026-12-11 fix uses `setCacheSafe(..., { onlyIfExists: true })`; ordinary cache-write callers retain their default behavior. Do not also remove AEFS auditorOpinion unless requested. False/omitted keep flags still delete monitoring. Test warm and cold cached lists after cleanup, not only Cosmos retention. See [[M6 Monitoring Cleanup Preserve Item Option]].

Published DEV PR [111939](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111939) and PRD PR [111940](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/111940), Active/non-draft, exactly two changed files. Target-based full suites passed 3579/3112 tests with 18 skipped each using the existing worktree reference fixture; 16 actual-source in-memory scenarios and scoped lint/format passed per target. No merge, deployment or live cleanup.

The cache-consistency correction's [DEV115228](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/115228) is observed Completed as171f77ce. [PRD115235](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/115235), head22e36b14 from PRD4279d911, is Active/non-draft with four files and no auto-complete.48focused checks/lint pass per target; the identical implementation passed8real-Redis scenarios. Full PRD validation has3,579pass/21skip/1Redis-readiness timeout and low-coverage gates. No PRD merge/deployment or historical cache repair.
