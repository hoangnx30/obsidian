# M6 AEFS Replay Repair Deployment Checklist

Related: [[M6 AEFS Running Replay Population Audit]], [[M6 AEFS Documents Upload Temporal Replay Patch]], [[M6 Project Workflows]].

## Readiness decision

Code/replay is ready as a release candidate: 24/24 actual SDK history replays pass (17 intermediate, 4 modern, 3 original legacy); baseline fails all seventeen intermediate histories and passes seven controls. Build and 973 tests pass. Changes remain in the local working tree, so commit/PR/CI artifact approval and production rollout configuration are still release gates. No deploy or production mutation was performed.

## Repo-grounded release gates

`sovops-m6-default/pipeline.yml` triggers main and delegates to `pipelines/app.yml@pipelines`, with app sovops, service m6, queue default. `deploy_to_prd` defaults false. The shared template is outside this checkout; actual image/revision/routing must be confirmed by Platform. Local bootstrap creates Worker with namespace from TEMPORAL_NAMESPACE and default task queue, registers SIGTERM/SIGINT worker.shutdown, and does not explicitly configure Worker Deployment Version/build ID. Actual production runtime may differ. HTTP traffic percentages do not prove Temporal worker task routing.

Pin the reviewed commit and artifact, verify SDK/dependencies/source hashes against replay evidence, replay the release artifact with registration/interceptor configuration when build or bundle differs, and confirm graceful shutdown/termination grace for in-flight Activities. Confirm old incompatible workers stop polling after handover. Default queue is shared across workflow types; observe more than AEFS during the rollout.

## Read-only recovery evidence

Record fresh T0 and effective T_handover, worker Identity-to-image mapping, per-run last event ID, target signal/update/taskId and M6 task/instance state. For five blocked runs require a post-handover WorkflowTaskCompleted on a mapped new worker plus matching applyTaskResponse ActivityTaskCompleted (or completed successful Update) and correct business state. Running status, an increased event count, or absence of a new failure is insufficient. Old failure events remain in history.

Twelve previously unfailed executions may be legitimately idle while waiting for people, timers or Activities. Read-only inspection cannot create the trigger needed to prove production continuation. Mark WAITING_NORMAL until a natural trigger and successful Workflow Task provide evidence. AEFS need not reach WorkflowExecutionCompleted to be healthy. New handler markers need not be backfilled into intermediate histories, so the metadata cohort need not disappear after the repair.

Suggested observation checkpoints are T+5 minutes for workers/queue, T+15 for blocked replies, T+60 for errors/downstream behavior; these are observation points, not guarantees about Activity completion time. Downstream Activity errors after replay must be distinguished from the original nondeterminism issue.

## Incident and rollback boundary

Stop expanding rollout and involve release owner/Platform for nondeterminism on a verified new worker, cross-workflow queue failures, or abnormal data/letter/notification duplication. Preserve identity, timestamp, event IDs and sanitized logs. A blind rollback to the original guard is known unsafe for seventeen histories. Any fallback/hotfix must replay the recorded post-deploy histories too. Reset/resubmit is not routine recovery for this compatibility change.

Observers only read histories, pending task/activity state, worker/log/metrics and M6 state; they do not send signals/Updates, call getInstance Update, reset or trigger business actions. Release writes belong to an authorized owner. The checklist is a plan, not a post-deploy verification result.

Workspace deliverable: `artifacts/aefs-deploy-checklist-2026-10-12.md`, with the seventeen-run tracking table. Audit: `artifacts/aefs-running-replay-audit-2026-10-12.md`.

Sources: repository pipeline/registration/bootstrap/workflow files; [Temporal task lifecycle](https://docs.temporal.io/tasks), [Workflow Task errors](https://docs.temporal.io/references/workflow-task-errors), [worker deployment/shutdown](https://docs.temporal.io/best-practices/worker).

## Legacy business-data clarification — 2026-10-13

See [[M6 AEFS Legacy Replay Versus Business Data Correctness]]. The original complete-aefs already ran upsert/calculate before hidden completion, while three legacy history snapshots show the upload deadline replaced by the review deadline. Current records remain unverified; replay compatibility does not repair historical task metadata, so full data-readiness requires a separate read-only audit and reconciliation plan.
