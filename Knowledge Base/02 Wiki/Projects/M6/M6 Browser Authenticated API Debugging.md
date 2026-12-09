# M6 Browser-Authenticated API Debugging

## Purpose

Use the authenticated Chrome session to query a deployed M6 environment when direct shell access is unavailable, checked-in Function keys are stale, or Easy Auth blocks direct navigation. This is a read-only debugging workflow unless the requested endpoint and HTTP method explicitly perform a mutation.

This runbook complements [[M6 E2E App Shared Access Tokens]] and Temporal Cloud history inspection.

## Obtain the current credentials

1. Open the affected M6 page in the correct environment and user context.
2. Open Chrome DevTools and select **Network**. Enable **Preserve log** if a reload or navigation is required.
3. Find a successful application API request. In **Request Headers**, copy the value after `Bearer ` from the `Authorization` header. Keep it only in the DevTools Console session; never save it in source, shell history, screenshots, chat, or the wiki.
4. Find the successful `/api/keys` request. Its response is an array containing logical function names and keys. Select the entry whose `name` matches the endpoint, such as `core` or `getWorkflow`. Never persist or print the key.
5. Retain `x-as-user` when debugging an impersonated URL such as `?user=WF1`; otherwise the API may evaluate a different identity from the page.

Prefer credentials from requests already issued by the page. They prove the correct environment host, current browser authentication, and current key set. Values in a local environment file may be stale.

## Read-only Console pattern

Run the request in the DevTools Console attached to the M6 page:

```js
const functionHost = 'https://<environment-function-host>'
const accessToken = '<current token from a successful Network request>'
const functionKey = '<matching key from the /api/keys response>'

const filter = `projectNumber eq 'E-055261-001'`
const response = await fetch(
  `${functionHost}/api/core/apfs-monitoring?$filter=${encodeURIComponent(filter)}`,
  {
    headers: {
      Authorization: `Bearer ${accessToken}`,
      'x-functions-key': functionKey,
      'x-as-user': 'WF1',
    },
  },
)

const rows = await response.json()
console.table(
  rows.map(({ id, agencyId, fiscalYearEnded, dueDate, deleted, _ts }) => ({
    id,
    agencyId,
    fiscalYearEnded,
    dueDate,
    deleted,
    _ts,
  })),
)
```

Remove `x-as-user` when the page is not impersonating. Change only the endpoint, logical function key, filter, and minimal projection needed for the investigation.

For a suspected partial Redis miss, query both the collection and the known item ID:

```js
await fetch(`${functionHost}/api/core/apfs-monitoring/<monitoring-id>`, {
  headers: {
    Authorization: `Bearer ${accessToken}`,
    'x-functions-key': functionKey,
    'x-as-user': 'WF1',
  },
}).then((r) => ({ status: r.status, body: r.json() }))
```

The collection endpoint can trust a non-empty Redis hash even when individual fields are missing. The by-ID endpoint falls back to Cosmos on a Redis miss and can therefore distinguish “missing from cache” from “missing from Cosmos.” Be aware that the fallback may backfill that item into Redis.

## Temporal correlation

1. Open the correct Temporal Cloud namespace.
2. Filter with `WorkflowId starts with <project-number>`.
3. Inspect the latest setup workflow and its `createApfsAefsMonitoring` child.
4. Open the `createFaMonitoringRecords` activity result to obtain monitoring IDs.
5. Open child-start failure events to check workflow ID reuse policy and failure cause.
6. If an earlier APFS/AEFS workflow exists, inspect `getApfsMonitoring` or `getAefsMonitoring`; the configured codec decodes the authoritative record snapshot, including fiscal year and due date.

Correlate by monitoring ID and timestamp. Do not infer the monitoring year from the workflow ID alone.

## Safety and evidence hygiene

- Default to GET requests. Do not run POST, PATCH, DELETE, reset, cleanup, or workflow-start calls without explicit authorization.
- Never paste access tokens or Function keys into source files, terminal commands, notes, tickets, screenshots, or chat.
- Print only relevant fields; avoid dumping whole user, project, or workflow payloads.
- Record the environment, project number, endpoint, HTTP status, and observation time, but not credentials.
- Treat a collection response as a cache-backed view, not automatically as proof that Cosmos lacks a record.

## Related

- [[M6 FA Monitoring Workflow Start Selection]]
- [[M6 E2E App Shared Access Tokens]]
- [[M6 Project Workflows]]
