# M6 Temporal Replay and AEFS Patch Timeline

Related: [[M6 AEFS Documents Upload Temporal Replay Patch]], [[M6 AEFS Running Replay Population Audit]], [[M6 AEFS Replay Repair Deployment Checklist]].

## What replay restores

Temporal Service durably records Workflow Event History. Worker executes workflow code and keeps execution state in memory. When that state is unavailable, SDK runs workflow code from the beginning against recorded events to rebuild it. Already-completed Activity calls are matched to recorded scheduled/completed events and their stored results are returned; replay does not repeat their database/mail side effects. Incomplete or retrying Activities still follow normal execution/retry rules.

A new Workflow Task is scheduled for events such as signals, Updates, Activity/child completion, timers or retry after task failure. A new task does not necessarily require full replay: sticky cached workflow state lets the same Worker consume incremental events. Full restoration is needed when another/new Worker processes the execution, the process restarts/crashes, cache eviction occurs, or task retry requires rebuilding invalidated state. Deploy/restart creates the opportunity for replay on the next task; it does not immediately activate every idle Running workflow. Explicit local SDK replay tests also replay supplied histories, with no production connection.

Viewing Cloud Event History reads recorded events from the Service; it is distinct from Worker/SDK replay.

## Four AEFS code versions

The specific reply being compared is `stage=documents-upload`, `action=complete`. The earlier `complete-aefs` reply is a separate action and must not be conflated with it.

1. Original A: hidden `complete` skips the upload handler, then actor lookups and applyTaskResponse. Neither upload patch marker exists.
2. Intermediate B (`8fac8ca`): hidden `complete` runs upsertAefsMonitoring → calculateAefsTaskDueDate → actor lookups → applyTaskResponse. The older due-date marker D (`aefs-documents-upload-due-date-v2`) was added in the same revision and recorded by the preceding complete-aefs action. The hidden handler has no H marker yet.
3. Guard C (`dfef6c3`): H (`aefs-documents-upload-complete-handler-v1`) protects original A by selecting actor-only replay when H is absent. It incorrectly treats B as A because B also lacks H. It therefore emits actor lookup at a point where B history expects upsert, causing reverse TMPRL1100. The earlier introduction of B without a dedicated handler guard could conversely break A histories.
4. Repair D: check H first; if false, check earlier D. H present selects the modern handler; H absent/D known selects intermediate handler; both absent at the relevant replay position preserve original actor-only behavior. Same handler is selected by two compatibility branches, and caller invokes the selected function once. No Run ID or deployment-date allowlist is needed.

These rules describe replay at the historical code position. patched is not a timeless workflow-level feature flag. At a new, non-replaying point it returns true and records the marker; an old-started execution can adopt new behavior for an action that has not happened yet. A later marker does not retroactively change earlier legacy completions. Keep evaluation order and the original due-date marker position.

## Actual E-059111-001 timeline

Run01a0f185-cafb-7ac6-861f-60199c594d63 recorded older marker51 after complete-aefs signal35 on2026-10-02. Hidden completion signal89 then produced upsert93, date calculation99, actor lookups105/106 and applyTaskResponse114. On2026-10-09 verify-review signal138 was recorded; WorkflowTaskFailed141 reflects mismatch against the old upload upsert93 while reconstructing history. The pending verify action is blocked because restoration stops in the earlier upload sequence. The precise cache-loss/deployment cause of that particular replay is not established from these events alone.

Twenty-four actual SDK replays verify the repaired code against seventeen intermediate, four modern and three original-legacy exports. All fixed replays pass; the original guard fails the seventeen intermediate histories and passes all seven controls.

Sources: workspace recovery/audit notes and decoded history (kept temporary); [Temporal tasks](https://docs.temporal.io/tasks), [workflow cache glossary](https://docs.temporal.io/glossary#workflow-cache), [worker deployment/cache](https://docs.temporal.io/best-practices/worker), [patched API](https://typescript.temporal.io/api/namespaces/workflow#patched).

## Legacy business-data clarification — 2026-10-13

See [[M6 AEFS Legacy Replay Versus Business Data Correctness]]. The original complete-aefs already ran upsert/calculate before hidden completion, while three legacy history snapshots show the upload deadline replaced by the review deadline. Current records remain unverified; replay compatibility does not repair historical task metadata, so full data-readiness requires a separate read-only audit and reconciliation plan.

## Detailed E-059111-001 replay walk-through — 2026-10-13

Aliases: D=due-date-v2; H=complete-handler-v1. Original visible complete-aefs already upserts/calculates; original hidden complete is actor-only. Intermediate code preserves upload deadline on visible completion under D, then runs the hidden handler to transport review deadline.

On2026-10-02, complete-aefs signal35 → upsert39/completed41 → calculation45/completed47 → markerD51. Hidden complete signal89 → upsert93/completed95 → calculation99/completed101 → actors105/106 → applyTaskResponse114/completed116. The original monitoring deadline is1790726400 (2026-09-30); calculation result is1795737600 (2026-11-27). Apply result updatedTask keeps both upload deadline fields atSep30. result.newTasks[0].from.inputs.dueDate isNov27; its rootdueDate isabsent. result.instance.from.inputs.dueDate remainsSep30 because the instance tracks initial submission context, not the current review task deadline.

The H-only guard correctly preserves original actor-only histories but maps intermediate H-absent histories to that same branch. At replay of signal89, getOnTaskReplyHandler returnsundefined; the outer onTaskReply skips the upload hook and requests getFmTeamMemberIdByProjectNumber. The recorded next Activity type isupsertAefsMonitoring at93, so SDK fails before it can restore state needed to process verify signal138 (2026-10-09). Failure141 is the resulting Workflow Task failure.

The repair probesH first. For this history H=false and D isalreadyknown from51, so fallback returns the upload handler. Returning the function doesnot invoke it; caller awaits it once. Reusing the alreadyrecognized D patch doesnot append a duplicate marker. Replay matches upsert93 and takes its completed result95, matches calculation99 and uses result101 (Nov27), then matches actors and apply114/result116. Completed Activities do not execute external I/O again. After reconstructing the recorded state, a real worker can continue the pending business action; local SDK replay doesnot execute its new downstream Activities.

Both-markers-absent historical completion retains original actor-only behavior; modern H-present histories retain the H path. A new non-replay completion can use H=true even on an old-started run. Historical business-data discrepancies in the separate original-legacy cohort remain a reconciliation concern, not solved by replay.

The exact 24-history SDK batch passes repaired code, while H-only code fails all seventeen intermediate histories and passes all seven controls. Current source formatting/comments have changed from the exact originallyhashedsource; the explanation concerns the tested guard logic. Release artifact verification remains required as recorded in [[M6 AEFS Replay Repair Deployment Checklist]].
