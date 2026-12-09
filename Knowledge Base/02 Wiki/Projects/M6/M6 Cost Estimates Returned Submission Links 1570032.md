# M6 Cost Estimates returned submission links 1570032

Fix [bug 1570032](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1570032) so returned Cost Estimates notifications and tasks open the corresponding Submission Details panel with the reviewer's comments.

Local implementation and verification completed on 2026-12-07. The user then requested the DEV PR recorded below. Related [[M6 Cost Estimates Requirements Review 1560863]], [[M6 Project Workflows]], [[M6 Operations and Testing]], and [[M6 Cost Estimates Document Bug Fixes 1570563 1570135 1570559]]. The earlier document-bug PRs 114485 and 114486 are unchanged.

## Cause

`NotificationService.see()` and `ProjectTaskComponent.getTaskQueryParams()` emitted only `instanceId`. The Cost page used that ID for batch selection but did not connect the shared workflow auto-open behavior already used by PPRA, FMA, and FA.

Native Chrome reproduced both entry paths with the actual Angular Cost component, real Cost workflow strategy, actual notification and task URL methods, and the Submission Details template. Both selected the intended returned batch and already had the reviewer's comment. Both reported `opened=false` and `visible=false`. Missing comment data was not the cause.

The investigation read the Cost route history at root HEAD `4950b762d`. The recorded commits do not explain why auto-open integration was omitted. The diagnosis comes from source and runtime evidence, not an inferred regression attribution.

## URL and state ownership

`instanceId` remains the persistent Cost batch selection. The two click handlers now also emit the existing house fields `wfAutoOpen=1` and `wfInstanceId` with the same workflow instance ID. Notification metadata prefers the canonical ID over legacy metadata. Task metadata prefers `context.workflowInstanceId` over the table row ID.

`CostEstimatesComponent` uses `subscribeWorkflowAutoOpenQueryParams()` and `setupWorkflowAutoOpenEffect()` without changing the shared helper. It waits for rows from the routed project's view, resolves the target, selects it, expands Workflow and Submission, and opens the sidebar. The existing `DestroyRef` unsubscribes the query subscription.

The helper removes only the two `wf` fields through merged `replaceUrl` navigation. It retains `instanceId` and other query parameters. Closing the panel survives subsequent data refreshes. Another explicit click can reopen the same batch on the reused component. Ordinary navigation does not open the panel. Missing targets and Not Started targets consume the one-shot intent without opening another batch or starting a workflow task.

A local implicit `instanceId` tracker was rejected because it would duplicate the existing helper and conflate durable batch selection with one-shot opening intent. No endpoint, worker, schema, function signature, or permission changed.

## Verification

- Notification routing, project task, and Cost strategy suites passed with `TOTAL: 112 SUCCESS`.
- `npm run build` passed. It emitted initial-bundle and existing CSS-budget warnings, plus `moment` and `moment-timezone` CommonJS warnings.
- Scoped ESLint passed for all five changed frontend source and spec files.
- Twelve native browser checks passed. They covered delayed data, notification opening with comments, task ID precedence, historical batch selection, manual close followed by refresh, repeated notification clicks, ordinary navigation, missing targets, Not Started targets, consumed intent, and stale versus matching project views.
- The decisive after state for both click paths was `opened=true`, `visible=true`, with the same returned batch selected and its reviewer comment displayed. Browser page errors were empty.

The focused command was `npm test -- --include=src/app/layout/notification/services/notification.service.spec.ts --include=src/app/features/task/project-task/project-task.component.spec.ts --include=src/app/features/project/project-detail/cost-estimation/cost-estimates-workflow.strategy.spec.ts`.

The old task test that only compared the literal query-return object was removed rather than re-pinned to another implementation shape. The browser check exercised the actual generated URL and verified the selected batch and visible panel. No permanent UI test was added.

Native proof used fixture data and local boundary providers, not the tenant API or a signed-in application session. The driver used Angular's official `angularJitApplicationTransform` so source signal inputs bound correctly. The first raw-esbuild attempt did not bind those inputs and was corrected before the decisive before-and-after run.

Session artifacts are `local://cost-returned-panel-1570032-proof.json` and the rerunnable driver under `local://cost-returned-panel-1570032-driver/`. The driver takes the frontend checkout path and uses port 4288. Its browser state checks are exposed through `window.proof`. Temporary scripts and generated output were removed from the workspace after verification.

## Published DEV PR

The user subsequently requested a PR to `dev`. The five-file patch was isolated on branch `fix/cost-estimates-returned-panel-1570032` from current DEV `b371d6ac08050de7f816936ab003d150d904f5e9`. Other root changes were not copied.

The isolated target passed 106 focused checks, the production build, scoped ESLint, twelve native browser checks, and an independent correctness review with no actionable findings. The earlier 112-check result belongs to the root feature checkout, not this DEV artifact. The scoped deslop pass required no code changes.

[Frontend PR114502](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/114502) publishes commit `481a4311801127c0e83430c651829d5c5fdfd8b1` to `refs/heads/dev`. Azure readback verified Active, non-draft status, auto-complete disabled, the exact five-file scope, source and target commits, and a successful merge preview. Both PR work-item references and bug1570032's durable ArtifactLink point to this PR. The bug readback state was Active; no explicit state or comment API write was made.

The PR includes the [opened native panel screenshot](https://dev.azure.com/asiandevbank/4937404d-a405-46e8-9b30-9c545d9dc5e8/_apis/git/repositories/d5462a83-1b54-4210-ba57-a236cf576fa8/pullRequests/114502/attachments/cost-estimates-returned-panel.png). Download readback matched all 167,048 uploaded PNG bytes. The image shows fixture data, not an authenticated tenant session.

No PR merge-ref or source-branch validation builds were found. Azure policy-evaluation and PR-status lists were empty, and no review threads were present at readback. This is not a CI-green claim. No merge or deployment was performed.

Publication evidence is in `.audit/cost-returned-panel-dev/publication.json`; the target's native evidence is retained as `local://cost-returned-panel-dev-native-proof.json`. The exact committed delta matched the reviewed and exercised patch. Temporary UI scripts and their generated bundle were removed after verification.

## Limits

Authenticated DEV navigation and live notification delivery were not exercised in this conversation. Other sessions' reviewer, document, environment, and workflow changes were preserved. PR114502 is separate from the previously published document-bug PRs.
