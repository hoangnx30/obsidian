---
type: note
status: active
created: 2026-08-21
updated: 2026-08-21
tags:
  - m6
  - ucsr
  - workflow
  - debugging
---

# M6 UCSR Monitoring ResponseV2 Task Id Encoding

## Summary

Live REG debugging of project `10014973-000` on [[M6 Country and Reporting Flows]] found that UCSR Monitoring autosave persisted the `core:country-system` field change successfully, but the follow-up `responseV2` call used a task id that was decoded by the route before backend task lookup.

The saved task id returned by `GET /api/workflow/task?$filter=workflowInstanceId eq '10014973-000:use-of-country-systems-reporting-monitoring:2026'` contains literal encoded separators in the workflow instance portion:

```text
workflow-task:10014973-000%3Ause-of-country-systems-reporting-monitoring%3A2026:monitoring:<userId>
```

When Angular interpolated that value directly into `/api/task/{id}/responseV2`, Azure route decoding turned `%3A` into `:`, so [[M6 Project Workflows]] task lookup received a different id:

```text
workflow-task:10014973-000:use-of-country-systems-reporting-monitoring:2026:monitoring:<userId>
```

The backend therefore returned:

```json
{"errors":[{"detail":"Invalid Task Id: workflow-task:10014973-000:use-of-country-systems-reporting-monitoring:2026:monitoring:<userId>"}]}
```

## Fix Direction

Encode the task id as a URL path segment at the Angular API boundary before posting task responses. This preserves literal `%3A` values as `%253A` through the HTTP route decode step.

The local fix is in `m6/src/app/core/services/api.service.ts`:

- `updateTaskResponseV1`
- `updateTaskResponseV2`

A focused unit test in `m6/src/app/core/services/api.service.spec.ts` covers the UCSR Monitoring task id shape.

## Evidence

- `PATCH /api/core/country-system/country-system:0cd9e130585b329dfb1c1d49` returned `200` and persisted `/monitoringByYear/2026/activeRemarks`.
- `POST /api/task/.../responseV2?wait=true` returned `400` with `Invalid Task Id`.
- Console warning: `Failed to mark FM setup task in progress`.

## Related

- [[M6 UCSR Monitoring Storage Metadata]]
- [[M6 UCSR Setup Administration Active Edit Gating]]
- [[M6 Project Workflows]]
