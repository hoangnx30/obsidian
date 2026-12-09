# M6 Cleanup Data E2E Temporal Controls

## Purpose

The internal `m6-functions/internal/e2e-app` Cleanup Data screen supports both bulk cleanup and targeted Temporal workflow termination for developer testing and repair.

## Targeted workflow contract

- Selecting **Temporal Workflow Cancel/Terminate** reveals an optional **Workflow ID** input.
- A non-empty workflow ID takes precedence over the bulk workflow type, dry-run, eOps-only, and bulk termination controls.
- The form posts `{ workflowId }` to `/utils/cancelTemporalWorkflow`.
- Despite the endpoint name, the backend helper force-terminates the selected execution; the screen therefore labels the action and confirmation as termination.
- Leaving Workflow ID blank preserves the existing `/utils/cancelAllRunningTemporalWorkflows` behavior.

This destructive developer operation is related to [[M6 APFS Monitoring Developer Actions]] and the broader [[M6 Project Workflows]] runtime model.

## Verification

On 2026-09-08, the E2E app typecheck and production build passed. Local browser verification confirmed the labeled input, disabled bulk controls when an ID is entered, and the `Terminate Workflow by ID` submit label. No workflow was submitted or terminated during verification.
