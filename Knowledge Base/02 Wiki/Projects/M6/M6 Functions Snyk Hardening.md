---
type: technical-note
status: active
created: 2026-08-14
updated: 2026-08-14
tags:
  - m6
  - m6-functions
  - security
---

# M6 Functions Snyk Hardening

## Summary

The [[Knowledge Base/02 Wiki/Projects/M6/M6 Architecture Overview|m6-functions]] Snyk remediation pass hardened SQL-like Cosmos queries, mail-template rendering inputs, developer Redis cache deletion, and logging format strings without changing workflow semantics.

## Decisions

- Prefer Cosmos `ARRAY_CONTAINS(@param, c.field)` with array parameters over dynamically generated `IN (@p0, @p1, ...)` query text for request-derived lists.
- Keep query text constant where feasible, including local hard-delete paths and covenant notification duplicate cleanup.
- Centralize small security helpers in `m6-functions/src/utils/security.js` for HTML escaping, recursive string sanitization, string-list normalization, and bounded identifier validation.
- Validate externally supplied Redis cache keys and route identifiers before passing them to scan/delete or downstream notification creation.
- Use constant first arguments for `console.log` when logging externally influenced values to avoid externally controlled format-string findings.
- Sanitize workflow mail `from` and `inputs` data before HTML template rendering in `updateTaskResponse`.
- Remove unused `xlsx` dependency and Excel-specific extraction helper code from `m6-functions` when spreadsheet parsing is not an active runtime requirement.

## Related Pages

- [[Knowledge Base/02 Wiki/Projects/M6/M6 Project Workflows]]
- [[Knowledge Base/02 Wiki/Projects/M6/M6 Operations and Testing]]
