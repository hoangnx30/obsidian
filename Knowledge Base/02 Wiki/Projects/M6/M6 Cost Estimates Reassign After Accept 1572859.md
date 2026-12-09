# M6 Cost Estimates Reassign After Accept 1572859

## Goal and reported behavior

[Bug1572859](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1572859) reports that the QA Review Manager loses Reassign after a reassigned QA Reviewer accepts Cost Estimates. Expected behavior retains reassignment throughout active review. The ticket names DEV project10014995-000 and has no comments at inspection.

Related context is [[M6 Cost Estimates Requirements Review 1560863]] and [[M6 Project Workflows]].

## Root cause

Three layers matter. Functions `src/utils/costEstimates.js` restricted canReassign to awaitingAcceptance, which excludes stage review. Reference `workflow/definition/cost-estimates.json` omitted reassign-review from review.actions. Angular `CostEstimatesWorkflowStrategy.currentTaskActions` filtered saved task.actions, so fixing the first two layers alone would not expose Reassign on tasks created before the definition update.

The actual permissions probe returned canReassign=false for the manager after acceptance. The actual reference definition listed only cancel/return/approve. Test-first regressions reproduced both failures and the legacy snapshot UI failure.

## Local correction on2026-12-08

The API grants canReassign to the live FM Review Manager throughout active reviewing, preserving closure, applicability, financing and deletion protections. Decline remains acceptance-only.

The review definition reuses the existing review-manager-only reassign-review action with next=reassigned. The replacement reviewer must accept before Return or Approve. The worker revalidates live context and preserves the submitted preparer, due date, evidence/version and audit trail.

Angular derives a missing presentation action from server canReassign only when a current task exists. It does not duplicate role or stage rules. Existing historical-selection, loading, busy, pending and closure guards remain. A task migration and extra API definition reads were rejected as unnecessary.

An initial suspicion about worker rejection of stale action snapshots was refuted. WorkflowService.applyTaskResponse uses an AND guard: a live definition action remains valid even when absent from task.actions. Context synchronization does not refresh action snapshots, so it is not a UI recovery mechanism. No worker production code or Temporal orchestration changes were needed.

## Verification

| Scope | Passing checks |
| --- | --- |
| Frontend Cost Estimates suite | 121 |
| Functions Cost Estimates suites | 134 |
| Worker Cost Estimates suites | 189 |
| Reference Cost Estimates workflow | 12 |

Frontend development build, worker build and scoped ESLint passed. Actual-module smoke executed CostEstimatesService, WorkflowService, the canonical reference definition and the real API permissions function with fixture external ports and blocked external HTTP. It passed legacy accepted-review reassignment, replacement acceptance, approval, prior-reviewer denial and preservation assertions.

Seven offline Chromium scenarios consumed emitted worker/API views and rendered the actual Cost component template and strategy. The existing Reassign dialog dispatch excluded the primary, alternate and manager. Shell siblings/tables and external I/O were fixtures. Two independent correctness reviewers passed. The comment reviewer found no scoped issues.

## Artifact and release boundary

Nine source/test files are changed in isolated worktrees under `.audit/cost-reassign-1572859/`. Each repository has local branch fix/cost-reassign-after-accept-1572859. Original dirty checkouts remain untouched. Evidence includes verification.md, browser-proof.json, browser-dispatch.json, proof-views.json and legacy-manager-reassign.png. Temporary smoke scripts and browser entry changes were removed; preview server and tab were closed.

The initial implementation run did not publish. The user subsequently requested DEV PRs, documented below. Release frontend, Functions and the live Cost definition together. Worker repository changes are regression coverage and the synchronized definition fixture only. Live SSO/DEV behavior, real scheduling and provider delivery remain unverified. Source publication is not live incident closure.

## Authorized DEV PR publication

Created four ready PRs from fix/cost-reassign-after-accept-1572859 with test-first commits. Deslop added no changes.

- Frontend [114610](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114610), head3a4ef8c4, contains exactly two strategy/spec files.
- Functions [114608](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/114608), head2b5f5471, contains exactly three permission/regression files.
- Reference [114607](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-reference/pullrequest/114607), heade2a5baca, contains exactly two definition/lifecycle files.
- Worker [114609](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_git/sovops-m6-default/pullrequest/114609), head735ab72c, contains exactly two test/fixture files.

Frontend rebased onto current deva7bdce73 without conflict. Its121 Cost checks and development build passed again. API/reference/worker dev bases remained unchanged.

Azure readback verifies all four PRs Active/non-draft targeting dev, successful merge previews, exact scoped file lists and matching source heads. All PR workItemRefs and all four durable bug ArtifactLink relations exist. Bug state remains New and comment count0. Descriptions are cross-linked. Frontend screenshot upload/download matches exactly68561bytes and is linked in its description. Auto-complete was not set.

At PR publication, no merge, deployment, workflow reset, CI-green or authenticated acceptance was claimed. That snapshot is preserved in `.audit/cost-reassign-1572859/publication.json` and verification.md. The later authorized deployment is below.

## Authorized DEV and REG deployment

The user requested deployment of dev to DEV and REG. All four PRs were observed Completed before queueing, and each dev head matched its PR merge commit. No merge was performed by this deployment run.

| Component | Pipeline run | Pinned dev revision | DEV | REG |
| --- | --- | --- | --- | --- |
| Reference | [462785](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=462785) | d805e879 | succeeded | succeeded |
| Functions | [462794](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=462794) | 87429efd | succeeded | succeeded |
| Frontend | [462795](https://dev.azure.com/asiandevbank/itd-sovops/_build/results?buildId=462795) | 8ccd9ed8 | succeeded | succeeded |
| Worker | [462786](https://dev.azure.com/asiandevbank/standard-task-execution-pattern/_build/results?buildId=462786) | e345d03e | succeeded | succeeded |

Only DEV and REG were enabled. Reference ran plan=false/test=true and completed both APPLY-mode cost-estimates updates before Functions/frontend were queued. Source checkout logs match the pinned revisions. All eight selected deployment stages succeeded.

Full pipeline checks observed reference8559 passed, frontend3315 SUCCESS and worker1652 passed/12 skipped. Actual Functions test and coverage commands were condition-skipped. Aggregate results are succeeded, but frontend and worker SAST stages are succeededWithIssues: OSS reports26 high/0 critical and108 high/6 critical respectively. These runs are not security-green.

Worker ARM confirms image462786-20261208-01 on Running DEV0000452 and REG0000531 revisions, with latest equal to latestReady. Exact Functions OneDeploy records show status4/complete/active. Those ARM responses append an HTML Runtime Error after the valid JSON deployment object, so clean management-response health is not certified. App Insights annotation403 did not block deployment.

Public DEV/REG frontend shells return200 with fresh03:33:36/03:33:28GMT Last-Modified values and new served main script names. Unauthenticated Cost endpoints return401. These are delivery/reachability observations, not SSO or reassignment proof. Direct Cosmos definition readback is blocked by both account firewalls; successful pipeline APPLY logs are the definition-deployment evidence. No firewall, permission or authentication changes were made.

Final evidence and all limitations are recorded in `.audit/cost-reassign-1572859/deployment-summary.md` and its linked JSON artifacts. No ticket update, workflow reset or authenticated incident closure.
