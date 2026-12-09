---
type: fix-note
status: active
created: 2026-08-17
updated: 2026-08-17
tags:
  - m6
  - apfs
  - disbursement-reconciliation
---

# M6 APFS Disbursement Reconciliation Header Agency

Azure work item `1469466` reported that the Disbursement Reconciliation review header did not list the agency.

The APFS shared page header displays `Executing/Implementing Agency` from its `agencyId` input, resolving the name through `FinancialAccountingSetupService.agencies()`. Other APFS review pages already pass this value from the loaded `apfs-monitoring` record.

The Disbursement Reconciliation page also loads `apfs-monitoring` by `monitoringId`, but it did not bind the record's `agencyId` into `<m6-apfs-page-header>`.

There are two similarly named routes/components:

- `apfs/disbursement-reconciliation/:monitoringId` -> `DisbursementReconcilationComponent` (legacy, misspelled folder)
- `apfs/disbursement-recon/:monitoringId` -> `DisbursementReconComponent` (active route used by [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows|APFS Review]])

The active route already loads `apfs-monitoring` for due date, submission date, and setup-scoped loan/grant data. The required fix is to expose `monitoringAgencyId` from that loaded record and pass it to the shared APFS page header. PR 97527 fixed the legacy component; follow-up PR 97544 fixes the active route.

## FM Review Complete Header

Azure work item `1476605` reported that the Disbursement Reconciliation header should auto-populate `FM Review Complete` after FMS verification.

Both Disbursement Reconciliation components should mirror [[M6 Project Workflows|APFS Review]] behavior:

- load the APFS workflow instance scoped to the current monitoring id, using `rootApfsMonitoringId` when present;
- load that instance's workflow tasks;
- find the `audited-financial-statements-review` task;
- display `deriveFmReviewCompletedDate(...)` in `<m6-apfs-page-header [fmReviewComplete]>`.

This keeps the header tied to the completed APFS review task rather than the later Audit Letter or Disbursement Reconciliation task.

Related pages: [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows]], [[Knowledge Base/02 Wiki/Projects/M6/M6 APFS Task Actor Mapping]].
