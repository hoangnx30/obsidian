---
name: m6-readiness-preapproval-editing
description: Incident 1556033 readiness status gate and preserved locks
type: project
modified: 2026-11-20T00:00:00Z
---

FM Readiness RRP editing must include Processing | Submitted for Approval, not just Processing | Processing. **Why:** incident 1556033 (E-060157-001) reported the premature status gate also hiding evidence upload. **How to apply:** use `coreProjectStatusTextMap[CORE_PROJECT_STATUS.SUBMITTED_FOR_APPROVAL]` at the component's existing stage/status gate; preserve Project Setup UPDATE authorization and `DueDiligenceLockService.isLocked(CORE_MILESTONE.APPROVED, 'fmReadiness')`. Approved status, Administration stage, and unrelated statuses remain read-only. This frontend correction does not alter approver assignment or workflow transitions. Local regression failed before/passed after, and an isolated browser smoke opened the actual evidence dialog; no production upload or data mutation occurred. See [[M6 FM Readiness Preapproval Editing Incident 1556033]].

Published DEV [PR112002](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112002), commit `c73750394`, from current dev in `.worktrees/m6-1556033-dev`. Target-based full suite3,079passed/17skipped and build/lint/format passed. API read-back confirmed Active/non-draft, linked1556033 and exactly2files; no merge/autocomplete/deployment.

PRD backport compatibility: `origin/prd` at `1308ccf73` has only `DueDiligenceLockService.isLocked(milestoneId)` and no DEV FM Activity Setup integration. Preserve that production API; adapt the DEV activity-lock regression to PRD's real completed-approval-milestone lock rather than importing DEV-only code. DEV PR112002 is now completed (merge `a1638d448`), confirmed by API read-back on2026-11-20.

Published PRD [PR112161](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/112161), commit `9f454f734`, from `prd` base `1308ccf73` in `.worktrees/m6-1556033-prd`. PRD suite: 2,236 passed / 21 skipped; build, scoped lint/format, hooks and fresh isolated actual evidence-dialog/lock-transition browser smoke passed. Read-back confirms Active/non-draft, target prd, linked1556033 and exactly two files. No production merge/autocomplete/deployment.
