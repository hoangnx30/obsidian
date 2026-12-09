# M6 Cost Estimates Administration Active Trigger

## Conclusion

Yes. Cost Estimates can be initialized when a project is in `Administration` + `Active` (`administration-active`). This pair is explicitly supported by both the Angular eligibility check and the Functions backend eligibility list.

## Supported stage/status pairs

Cost Estimates initialization accepts these five combinations:

| Stage | Status |
|---|---|
| Processing | Processing |
| Processing | Submitted for Approval |
| Processing | Approved |
| Administration | Signed |
| Administration | Active |

The project reaching one of these pairs makes it eligible for the stage/status portion of the check; it does not by itself guarantee that a new workflow is started immediately.

## Trigger conditions

`administration-active` is necessary but not sufficient. Initialization also requires:

- a Loan/Grant financing instrument;
- no actual `Loan Closed` milestone;
- Cost Estimates not explicitly marked Not Required;
- exactly one effective, published, nominated primary Financial Management Team Member;
- no existing Cost Estimates lifecycle for the project.

The frontend bootstrap calls the authorized `ensure` endpoint only after these checks. The backend repeats the eligibility checks before starting the Temporal `costEstimates` workflow, so the backend remains authoritative.

## Runtime path

The backend starts the Temporal workflow with an instance ID such as `{projectNumber}:cost-estimates:initial`. The worker then runs the Cost Estimates initialization activity and keeps task/stage transitions definition-driven from `cost-estimates.json`.

Related: [[M6 Project Workflows]] and [[M6 Cost Estimates Requirements Review 1560863]].

## Source evidence

- `m6/src/app/features/project/project-detail/cost-estimation/cost-estimates.utils.ts`: supported stage/status pairs include `administration|active`.
- `m6-functions/src/constants/costEstimates.js`: backend group list includes `administration-active`.
- `m6-functions/src/services/costEstimatesService.js`: `ensure()` rejects ineligible projects before `startCycle()`.
- `sovops-m6-default/src/workflows/cost-estimates.ts`: Temporal worker initializes the lifecycle through an activity.

## Real local verification for E-043197-013

The actual project has stage Administration, status Active, financing instrument code `ln`, and an effective published primary FMS. An absent Cost Estimates setup record defaults to Required for Loan or Grant.

The existing eligibility lists initially rejected M3 short codes despite the header showing Loan. Angular, Functions and worker predicates now accept `ln` and `grnt` alongside their existing names. Failing-before regressions pass after the correction.

Opening the authenticated4200 project page automatically called ensure and created `E-043197-013:cost-estimates:initial`. UI status is Not Started. Temporal namespace is `m6-default`, task queue is `default`, and run is `01a21a8c-f57a-747c-9e2d-6c27dc48204f`. Reload retained one batch and did not send another ensure request.

Use `?user=UBK` for the actual preparer, Bernard Kera. New Document / Link is enabled. Use `?user=ANB` for reviewer Akmal Nartayev. Review actions are not available before submission. Do not use Initiate Processing to create Cost Estimates.

Missing Fact Finding Mission End planned completion date leaves the task without a due date but does not stop initialization. A later sidebar correction exercised actual local Submit, review entry and Return on this project. Approve remains untested. Entering the page now leaves the workflow sidebar closed, even with instanceId; Task Flow opens it explicitly. See [[M6 Cost Estimates Requirements Review 1560863]] for the latest verification.

