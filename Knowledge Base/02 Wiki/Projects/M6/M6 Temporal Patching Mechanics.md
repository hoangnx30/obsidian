---
type: explanation
created: 2026-10-12
updated: 2026-10-12
tags: [m6, temporal, versioning, replay]
---

# M6 Temporal Patching Mechanics

## Purpose and replay

Temporal rebuilds workflow state by replaying workflow code against Event History. Recorded activity results are consumed during replay rather than re-executing completed activities. Replacing or reordering command-producing operations can make new code incompatible with an existing history.

`patched(patchId)` lets one workflow bundle preserve old command sequences while enabling a new branch. The marker records compatibility information in Temporal Event History; it does not update Cosmos records or backfill old business data.

## Branch selection

- Replaying the historical decision without a matching marker: false, preserve the legacy branch.
- Replaying a history with the matching marker: true, preserve the new branch.
- Executing new work outside replay: true, record the marker and use the new branch.

The workflow start date alone does not decide the branch. An execution started before deployment can first reach the patch location in new work after deployment and use the new branch. Place the guard at the decision point before changed commands. In the TypeScript SDK used by the repository guidance, false results are not memoized; for coordinated decisions at several locations, capture the result once if one consistent selection is required.

## Lifecycle

1. Deploy `if (patched('change-id')) { new behavior } else { old behavior }`.
2. After legacy histories requiring the old branch have drained, replace the branch with `deprecatePatch('change-id')` followed by new behavior. Consider retained closed histories that must still support queries, replay or reset; official TypeScript guidance recommends waiting for pre-patch executions to leave retention. Remove incompatible old workers as well.
3. Remove the deprecated call once histories requiring the ordinary patch marker have drained. The deprecated marker can be skipped by final code; an ordinary patch marker cannot simply be omitted.

Use a distinct stable ID for each incompatible change. Test actual histories from all deployed intermediate versions, not only the oldest and newest code. Patching is a compatibility mechanism; it does not force historical decisions onto the new branch or repair data retroactively.

## M6 AEFS example

Current `sovops-m6-default/src/workflows/aefs.ts`, at the Documents Upload + Complete handler decision, checks `aefs-documents-upload-complete-handler-v1` first. If false, it checks `aefs-documents-upload-due-date-v2` to support intermediate histories that already scheduled the monitoring upsert before the newer marker existed. Original histories with neither marker preserve the legacy actor lookup path.

Related: [[M6 AEFS Documents Upload Temporal Replay Patch]], [[M6 AEFS Running Replay Population Audit]], [[M6 Temporal Advanced Knowledge Catalog]].

## Fixing a buggy inline workflow block

A patch can guard an inline block; it does not require activities or functions. The important distinction is whether the correction remains compatible with recorded commands, not whether the old block is logically correct.

- A deterministic calculation/null-check correction may be deployed directly if replay remains compatible with every recorded command. Pure code can still affect downstream branching, so pure does not automatically mean replay-safe. Changing activity arguments does not necessarily fail replay, but cannot rewrite an already scheduled activity's input or its historical result.
- If a correction changes the historical activity/timer/child-command sequence, retain the legacy branch behind `patched()` during replay. This preserves historical decisions even if the legacy business behavior was wrong. New execution work can use the corrected branch.
- A typical uncaught TypeScript runtime Error in workflow code fails the Workflow Task, which is retried; a compatible fixed deployment can unblock a still-open execution. A workflow that has actually closed does not resume merely because code was deployed. Distinguish Workflow Task failure from Workflow Execution failure.
- Do not assume a patch fixes a crash: if evaluated in historical replay without its marker, it can still select the buggy old branch. A compatible direct correction can be preferable. Verify against the exact history.
- For an incorrect decision already committed, add an explicit deterministic recovery step at a future processing point, driven by a recorded Signal/Update when suitable, and use idempotent compensating/repair activities for external data. If the old path cannot reach that point, a targeted reset before the decision can be considered; it creates a new run and may re-drive activities, so inspect side effects and reset signal/update handling first. Backfill can correct external data independently.

Sources: https://docs.temporal.io/workflow-definition ; https://docs.temporal.io/develop/typescript/workflows/timeouts ; TypeScript versioning/API links below.

## Sources

- https://docs.temporal.io/develop/typescript/workflows/versioning
- https://typescript.temporal.io/api/namespaces/workflow#patched
- https://typescript.temporal.io/api/namespaces/workflow#deprecatePatch
- Repository Temporal skill: `.codex/skills/temporal/references/versioning.md`
- Repository code: `sovops-m6-default/src/workflows/aefs.ts` (read 2026-10-12)
