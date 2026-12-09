# M6 E-057176-001 FA Complete Assignment Mismatch

## Production diagnosis — 2026-10-19

Read-only inspection of existing Chrome profile ADB and native DevTools Network responses on the requested production FA Setup URL.

## Confirmed evidence

- Instance `E-057176-001:fa-reporting-auditing-setup:1792377182457`, run `01a15201-591b-7a33-b09b-91c84cc18878`: stage qa-review, Not Started, completed=false, internal=true, migrated=true.
- Its only current task is `d831fd30-db05-4450-9019-086002a248d9`, qa-review, Not Started, empty trail, to=[486872], recipient=486872. Complete is exposed in the task actions.
- Instance context/from inputs and task from.inputs all store fmTeamMemberId=486872 and qaId=486872. Alternate is a57506d4-2b4d-4b35-a34f-c545a460da2e.
- No unlock task is returned; no dueDate appears in the inspected instance/task input payload. This instance is not currently blocked by a Regional Focal unlock.
- Production reference/user identifies Dulguun Byambatsoo as caf2d38e-ff68-4771-a985-0d3f78c6ffe5, sAMAccountName BZK. DevTools Find for 486872 in that response returned 0 results.
- Production core/fm-team contains an active nominated primary Dulguun record 349a826e-fe2b-4bf2-989b-043188586259 with user=caf2d38e-ff68-4771-a985-0d3f78c6ffe5, startDate=2026-10-16. An older migrated Dulguun record is inactive at top level, with a stale active publish snapshot, but uses the same correct Entra user ID.
- Header displays Dulguun as Project FM Team Member, yet workflow task assignment is separately persisted as 486872.

## Diagnosis and repair implications

The workflow assignment does not match Dulguun's production identity and has no reference-user mapping. The local lifecycle completion gate matches task.to against effective user IDs and user-map aliases. Therefore Dulguun's project membership/header display alone does not satisfy task completion authorization. The numeric value's original source/type was not established; do not label it a staff ID without further evidence.

Replacement reset preserves existing instance fmTeamMemberId and qaId, so resetting this same instance can reproduce the invalid assignment. Repair should reconcile task and instance inputs to the authoritative current primary, using the supported workflow reassignment path where possible, and ensure replacement reset resolves/normalizes the current primary. No data repair or production mutation was authorized/performed during diagnosis.

## Limits

The current Chrome session fetched notifications for a different logged-in user; no Dulguun login/impersonation was performed. No Complete request was submitted, so no actual backend 403 was reproduced. Live API payload mismatch and matching source authorization logic establish the assignment defect; additional field validation may apply after assignment repair.

## Related

[[M6 FA Setup Reset Assignment]]
[[M6 FA Setup Complete Alternate Eligibility]]
[[M6 Dulguun Byambatsoo Production App Roles]]
[[M6 FA Setup Reset Alternate Resolution]]
