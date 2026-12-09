---
type: fix-note
status: active
created: 2026-08-17
updated: 2026-08-17
tags:
  - knowledge-base/projects
  - m6
  - apfs
  - workflow
  - audit-trail
---

# M6 APFS Deferment Workflow Audit Trail

## Finding

Azure work item 1459940 reported that the APFS deferment workflow was not reflected in the APFS detail audit trail. The APFS audit dialog queried `core:apfs-monitoring` and `core:ref-doc` audit rows, but deferment workflow actions such as deferment upload and approval live on workflow task `trail` entries rather than in the core audit containers.

## Fix

The APFS submission review monitoring page now converts workflow task trail entries for the current `apfsMonitoringId` into supplemental audit rows when opening the audit trail dialog. These rows are marked with `source: workflow-task-trail`, rendered through the existing APFS monitoring audit processor, and displayed under `Workflow / Workflow Action`.

The shared audit trail table accepts typed supplemental records and merges them with fetched audit records before transformation. This keeps normal audit dialogs unchanged while allowing APFS workflow history to appear in the same audit table.

## Validation Notes

The Angular production build passed. Focused Karma specs were added for the APFS processor, APFS dialog config, and supplemental audit record merge behavior, but local Karma execution hit an esbuild service deadlock before specs ran in this environment.

## Related

- [[Knowledge Base/02 Wiki/Projects/M6/M6 APFS Deferment Approval Authorization]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 APFS Task Actor Mapping]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows]]
