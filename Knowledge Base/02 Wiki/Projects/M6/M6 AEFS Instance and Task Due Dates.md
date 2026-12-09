# M6 AEFS Instance and Task Due Dates

## Meaning and storage

Verified against the local checkout on 2026-10-09. The Temporal AEFS start reads `core/aefs-monitoring.dueDate` and initializes both `submissionDueDate` and `dueDate` in workflow inputs. The instance stores these under `context.inputs` and `from.inputs`; its standard creation path does not set a root `instance.dueDate`. These instance values describe the initial submission deadline, not an automatically changing current-task deadline or a deadline for completion of the entire workflow.

Normal task transitions patch instance stage/status/currentTasks, while downstream due dates travel through task reply inputs and the next task's `from.inputs`. Thus instance input due dates and current task due dates can legitimately differ.

## Stage rules

- Documents Upload: submission deadline from the AEFS monitoring record. The stage definition populates both root `task.dueDate` and `task.from.inputs.dueDate` from `submissionDueDate`.
- Audited Financial Statements Review: actual submission date plus 8 weeks. The upload-completion handler persists actual submission date from the workflow clock and calculates this deadline. The patched visible `complete-aefs` action preserves the upload deadline; the hidden completion action transitions to review.
- Audit Letter Review: financial statements review completion date plus 2 weeks.
- Send Audit Letter: audit letter review completion date plus 1 week.
- Overdue Follow-up Letter Review: submission deadline plus 5 months and 3 weeks; Follow-up Letter Sent to EA/IA: submission deadline plus 6 months. Definition reset rules later move them to plus 11 months and 3 weeks / plus 12 months.

The utility normalizes calendar dates to UTC midnight and emits Unix seconds. The normal monitoring creation rule is agency fiscal-year end plus 12 months. Resubmission can create a new monitoring record with an explicitly selected deadline, so the initial formula does not describe every record.

## Historical task preservation

When an action transitions to a next stage, the generic worker engine forwards the reply due date to the next task while retaining both deadline fields on the completed source task. When an action has no next stage, an explicit reply due date can update that same task. These rules explain why a later task deadline must not be treated as the old task's historical deadline.

## Source anchors

- `sovops-m6-default/src/workflows/aefs.ts`: start inputs and completion handlers.
- `sovops-m6-default/src/utils/aefs-due-date.ts`: stage deadline calculation.
- `sovops-m6-default/src/services/workflow-service.ts`: instance creation, transition state and source-task preservation.
- `m6-reference/workflow/definition/aefs.json`: Documents Upload and overdue follow-up dates.
- `m6-functions/src/services/aefs/aefsService.js`: normal monitoring creation with 12-month offset.

## Related notes

- [[M6 Project Workflows]]
- [[M6 APFS AEFS Monitoring Due Dates]]
- [[M6 AEFS Documents Upload Temporal Replay Patch]]

## Manual due-date patch payload generator

On 2026-10-09, the workspace-root `index.js` was extended to generate three `patchData` request bodies, each wrapped in `{ records: [...] }`: `core/aefs-monitoring`, `workflow/instance`, and `workflow/task`. The existing fiscal-year-ended October 31 calculation is retained for this specific repair; it is not the general monitoring creation rule. Instance/task values come from those newly calculated monitoring patch values, joined by `context.inputs.aefsMonitoringId` or `from.inputs.aefsMonitoringId`, rather than the old fixture deadlines.

Monitoring records use `projectNumber` as partition key; workflow instances/tasks use their document `id`. The generator patches an existing root `dueDate` and existing `dueDate`/`submissionDueDate` fields in `context.inputs`, `context.from.inputs`, and `from.inputs`. It does not add a root instance deadline, alter trails, or mutate fixtures. Missing/invalid referenced monitoring dates stop generation before output.

The supplied tasks are Documents Upload tasks. This repair synchronizes their submission deadlines; the stage-specific rules above still apply to review and follow-up tasks. The script prints payloads and makes no database requests. Validation: `node --test index.test.js` (4 passing tests), `node --check index.js`, and `node index.js`.

Related: [[M6 Project Workflows]], [[M6 APFS AEFS Monitoring Due Dates]].
