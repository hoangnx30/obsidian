# M6 Internal Dev Caller Authorization Helpers

## Summary

`assertInternalDevUser` and `isAllowedInternalDevCaller` use the same `INTERNAL_DEV_ALLOWED_USER_IDS` allowlist and inspect the real bearer-token `oid`, ignoring `x-as-user` impersonation. They have different contracts and are used at different authorization boundaries.

## `assertInternalDevUser`

- Shared enforcement helper in `m6-functions/src/utils/common.js`.
- Intended for endpoints that are exclusively restricted to internal-development users, including migration, import-test-data, and hard-delete operations.
- Returns `null` when access is allowed.
- Returns a complete HTTP error response when access is denied: `401` for a missing or invalid bearer token and `403` for an authenticated caller outside the allowlist.
- Allows local execution when `process.env.LOCAL` is set.
- Supports an endpoint-specific `forbiddenMessage`.

## `isAllowedInternalDevCaller`

- Local predicate in `m6-functions/src/functions/job/timerSyncM3Data.js`.
- Intended as an alternative authorization path for manually triggering M3 cache sync: the caller may have the required role **or** be an allowlisted internal-development caller.
- Returns only `true` or `false`; token parsing failures collapse to `false`.
- Does not produce an HTTP response, distinguish `401` from `403`, customize an error message, or contain a `LOCAL` bypass.

## Design Note

The allowlist lookup is duplicated even though the allowlist itself is shared. If more endpoints need the boolean form, extract a shared predicate such as `isInternalDevUser(request)` and implement `assertInternalDevUser` on top of it while retaining the assertion helper's richer `401`/`403` behavior. See [[M6 Functions NestJS Migration Architecture]] for the wider Functions boundary context.

## Internal Utils Dispatcher Tests

The root `m6-functions/src/functions/internal-dev/utils.js` handler now calls `assertInternalDevUser` before parsing the request body or dispatching a utility operation. Shared unit-test fixtures mock this helper to return `null` by default so operation-specific tests reach their intended branch instead of failing early with a synthetic 401.

A focused authorization test verifies that a helper-provided forbidden response is returned unchanged and `request.json()` is not called, while an allowed request continues into the selected utility. This separates authorization contract coverage from individual utility behavior tests.
