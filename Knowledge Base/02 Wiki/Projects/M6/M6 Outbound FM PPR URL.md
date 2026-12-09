# M6 Outbound FM PPR URL

## Context

Azure work item `1475930` reported that the M3/My Projects and All Projects `PPR for Financial Management` link redirected users to the legacy SFA page (`sa-econ-fin-analysis`) instead of the M6 [[M6 eOps FM PPR Ratings|FM PPR]] page.

## Contract

`m6-functions/src/services/outbound/ppr.js` owns the outbound FM PPR payload consumed by integrations. The payload should include a labeled `url` field that points to:

```text
{M6 host}/projects/{projectNumber}/fm-ppr
```

For production, `getTaskUrlHost()` resolves the host to `https://fm.sovops.adb.org`. When the caller passes a `user` query parameter, the outbound FM PPR URL preserves it as `?user={id}` so M3 impersonation links continue to open under the intended user context.

## Validation

Regression coverage lives in `m6-functions/__test__/services/outbound/outboundPprService.test.js` and asserts the production URL shape for project `10014867-000` with `user=I74`.

## Related

- [[M6 eOps FM PPR Ratings]]
- [[M6 Project Workflows]]
