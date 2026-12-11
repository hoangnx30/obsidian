---
name: m6-e2e-cosmos-export
description: E2E export requires backend utils/get-data with Cosmos SDK reads
type: project
modified: 2026-12-11
---

The user requires the Cosmos export to include a backend `POST /utils/get-data` operation, not only a React view calling `migration/get-data`. **Why:** the requested Utils feature must include its own Functions operation; the initial React-only PR was explicitly rejected. **How to apply:** send JSON `{ db, container }` to the Utils operation with the environment's `utilsFunctionsKey` and saved bearer token. Keep `assertInternalDevUser` before JSON parsing and Cosmos access, validate non-empty string names, and reuse existing Cosmos connection helpers. Read raw documents through the SDK for exports; `getRecords` strips underscore-prefixed metadata and is unsuitable for an export promising full Cosmos metadata. Empty containers return `[]`; failures are not empty exports. Verify the actual backend handler and real SDK against a disposable Cosmos emulator, then drive the React download through that handler. A fixture-only UI smoke does not prove the requested backend exists. Full-container buffering remains a documented diagnostic limit. See [[M6 E2E Cosmos Data Export]].
