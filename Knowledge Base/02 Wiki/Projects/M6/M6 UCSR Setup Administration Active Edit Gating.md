---
type: diagnosis
status: active
created: 2026-08-21
updated: 2026-08-21
tags:
  - m6
  - ucsr
  - workflow
  - frontend
---

# M6 UCSR Setup Administration Active Edit Gating

## Summary

On the UCSR setup route, setup fields can render as disabled for a new-project active setup task when the project is already `Administration / Active`.

Observed case:

- Route: `/projects/10014973-000/fm-setup/use-of-country-system-reporting?user=BZK`
- Project state: `Administration / Active`
- UCSR setup workflow: `use-of-country-systems-reporting`
- Workflow instance stage/status: `qa-review / Not Started`
- Current task is assigned to the impersonated FM team member (`BZK` maps to the task recipient id).
- DOM shows setup radio buttons, selects, and text inputs as disabled/read-only.

## Root Cause

The UCSR component binds setup fields to `canEdit()`:

- `country-system:country-system-used`
- `country-system:planned-extent-of-use`
- `country-system:remarks`

Before the fix, `canEdit()` required `isSetupEditableProjectState()`, which is backed by `SETUP_EDITABLE_PROJECT_STATES`.

As of this diagnosis, the setup editable states include:

- `processing::processing`
- `processing::submitted for approval`
- `processing::approval`
- `administration::signed`

They intentionally do not include `administration::active` for migrated projects. Migrated projects follow the project state matrix:

- Processing / Processing: setup enabled, monitoring disabled
- Processing / Submitted for Approval: setup enabled, monitoring disabled
- Processing / Approval: setup enabled, monitoring disabled
- Administration / Signed: setup enabled, monitoring disabled
- Administration / Active: setup disabled, monitoring enabled

New projects should not use that project-state matrix for setup editability. They should follow the active setup workflow task. Because UCSR setup tasks are due after effectivity, a new-project setup task can legitimately be active while the project is already `Administration / Active`; in that state the old UI logic locked all setup fields before the user could make the first edit.

The lifecycle has `ensureWorkflowTaskInProgressIfNeeded()`, but it runs from `onModelChanged()`. Since fields are already disabled, the user cannot trigger the first model change that would send the workflow `start` action.

## Fix

UCSR setup editability now separates the two paths:

- Migrated projects continue to use the project stage/status matrix.
- New projects use the setup lifecycle `canComplete()` signal, which reflects the active setup workflow task and assignee.

Focused Angular coverage was added for:

- New project `Administration / Active` setup fields becoming editable when the setup workflow task can complete.
- Migrated project stage/status matrix preserving the previous setup/monitoring split.

## Related Pages

- [[M6 Country and Reporting Flows]]
- [[M6 Project Workflows]]
- [[M6 UCSR Agency Selection and Reopen Plan]]
- [[M6 UCSR Country System Duplicate Rows]]
