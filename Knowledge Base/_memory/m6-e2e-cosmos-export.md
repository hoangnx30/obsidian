---
name: m6-e2e-cosmos-export
description: E2E Cosmos export reuses the migration read endpoint
type: project
modified: 2026-12-11T00:00:00Z
---

The e2e app's generic Cosmos export belongs under Utils and reuses `POST /migration/get-data?db=...&container=...` with the selected environment's `migrationFunctionsKey` and saved bearer token. **Why:** this endpoint already reads all documents from arbitrary databases and containers; a direct SDK client would duplicate credentials and connection setup. **How to apply:** keep function keys server-side, preserve raw documents and Cosmos metadata in a downloadable JSON array, reject malformed API responses, and allow empty containers to export `[]`. The existing API and browser buffer the full container; this is diagnostic tooling, not a streaming or transactionally consistent backup. See [[M6 E2E Cosmos Data Export]].
