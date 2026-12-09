---
name: m6-monitoring-audit-legacy-scope
description: APFS audit needs project lifecycle scope and scoped legacy IDs
type: project
modified: 2026-11-27T04:30:00Z
---

REG project `1005709-000` stores completed APFS DELETE events, but its APFS-specific frontend audit branch filters by surviving monitoring IDs and omits lookup context. The same branch hides deletions and shows agency UUIDs on CREATE rows. **Why:** deleted IDs are absent from current records, while CREATE snapshots have agencyId but no agencyName. **How to apply:** use the shared APFS/AEFS accounting audit path, including its unchanged agency context.

A project-only audit query omits five existing Update rows whose `projectNumber` is absent. Preserve those rows with `container AND (projectNumber = selectedProject OR (empty(projectNumber) AND itemId IN IDs fetched for the exact selected project/container))`. Backend `empty()` covers null/undefined, not empty string. Never broaden the fallback to all audit rows or use financial-accounting IDs for monitoring. Audits lacking both project attribution and any surviving source identity cannot be reconstructed by this query; do not fabricate a backfill.

See [[M6 APFS AEFS Audited Core Deletion Feasibility]] and [[m6-audit-query-uri-identities]].

Release [PR113318](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/113318) targets `release/prd-26-nov-v1` at user request, source `cb063a61`. Four frontend files, no README/backend/data changes. Full release2393/dev3092 tests and production builds passed. Actual source-generated REG read returns all9 rows; compiled Angular APFS/AEFS control replay resolves names. Matching compatibility dev commitd6c492e remains local; no second PR, merge or deploy was requested.
