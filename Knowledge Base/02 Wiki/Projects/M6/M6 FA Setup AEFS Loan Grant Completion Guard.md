# M6 FA Setup AEFS Loan Grant Completion Guard

## Summary

Ticket 1480161 fixed an FM setup validation gap where [[M6 Project Workflows|Financial Accounting, Reporting and Auditing Setup]] could be completed for a migrated project when `aefsRequired` was true but `loanGrantNumbers` was empty.

## Behavior

- `Complete Setup` is disabled whenever `completionErrors()` contains missing conditionally required setup fields.
- APFS-required rows already required `loanGrantNumbers`.
- AEFS-required rows now also require `loanGrantNumbers`, alongside AEFS auditor type, accounting standard, and auditing standard.

## Source Anchors

- `m6/src/app/features/project/project-detail/fm-setup/financial-accounting-reporting-auditing/components/financial-accounting-setup/financial-accounting-setup.component.ts`
- `m6/src/app/features/project/project-detail/fm-setup/financial-accounting-reporting-auditing/components/financial-accounting-setup/financial-accounting-setup.component.spec.ts`

## Related

- [[M6 FA Setup Edit Gating]]
- [[M6 FA Setup Country FM Standard Defaults]]
- [[M6 APFS AEFS Monitoring Due Dates]]

## Field-rule inconsistency confirmed — 2026-10-20

The user recalled that Loan/Grant Number is required only for APFS. This matches the repository field rule `m6-reference/rule/field/financial-accounting:loan-grant-numbers.json`: `required` is exactly `field('financial-accounting:apfs-required') == true`, with no AEFS condition.

However, Angular `FinancialAccountingSetupComponent.getCompletionErrors` independently requires `loanGrantNumbers` when either APFS or AEFS is required. The AEFS check is committed in local prd HEAD, not introduced by current uncommitted edits. Git blame identifies commit `14a3b094c5` dated 2026-08-27, `fix(fa-setup): require loan grant for AEFS completion`, `Refs #1480161`. A component test explicitly asserts this AEFS-only completion error.

Therefore field requiredness and Complete Setup validation are inconsistent in the checked-out code. The field rule supports the user's recollection; the completion guard explains the earlier AEFS warning. No business-rule change is authorized by this inspection, and no code was modified. Deployed production bundle equivalence remains unverified. See [[M6 E-052045-001 Complete Setup Session Diagnosis]].
