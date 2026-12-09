# M6 FMAP FSMA Setup Notification Links

## Context

Azure work item `1476193` reported that clicking overdue notifications for [[M6 Project Workflows|FM Action Plan Setup]] or Financial Sustainability Mitigation Action Setup navigated to a `null` URL and downloaded `null.htm`.

## Diagnosis

The overdue reminder path comes from `m6-functions/src/functions/job/daily-notification.js`, which starts the generic `sendFyiNotifications` workflow with definition and subject metadata, but no item-specific URL. The Angular notification layer therefore has to synthesize the navigation target from `workflowCode` and `meta.subject`.

`m6/src/app/layout/notification/services/notification.service.ts` already regenerates links through `workflowSubjectHelper`, but `fmap-setup` was missing from the handled workflow codes. Persisted overdue FYA notifications with `url: null` therefore stayed null through deserialize and `open(null)` delegated to the external link opener, causing the browser to download `null.htm`.

The worker-side `sovops-m6-default/src/utils/subject-link.ts` also lacked a `fmap-setup` path, so workflow-generated links for this definition could fall back to the app root instead of the action-plan setup route.

## Fix

- Frontend notification deserialize now maps `fmap-setup` to `/projects/{projectNumber}/action-plans/fmap`, or `/setup/{fmSetupId}` when item metadata exists.
- FSMA setup notifications are recognized from `taskTitle` or notification title and map to `/projects/{projectNumber}/action-plans/fsma` when item metadata is absent.
- Worker subject-link utility now maps `fmap-setup` to `action-plans/fmap/setup` for new workflow-side links.

## Related

- [[M6 FA Setup Due Reminder Notifications]]
- [[M6 Project Workflows]]
- [[M6 FM Setup Test Controls]]
