# M6 E2E Cosmos Data Export

## Goal and delivery

Export all documents from a user-selected Cosmos database and container through a backend Utils operation and the internal e2e app.

- Repository: `m6-functions`.
- [DEV PR 115239](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/115239).
- Source branch: `feat/e2e-cosmos-export`.
- Corrected head: `449c2aa364ab5871c75eeddd0678778803ee2091`.
- PR readback confirmed Active, non-draft, target `dev`, exactly six changed files, and no auto-complete enabled.
- No merge, deployment, or tenant read/write was performed. Synthetic documents were created only inside a disposable local Cosmos emulator.

## Usage

1. Deploy the updated Functions `utils` handler to the selected environment.
2. Open **Utils** and select **Export Cosmos Data**.
3. Select the source environment under **Connection settings**.
4. Choose a database suggestion or enter its exact name. Enter the exact container name.
5. Save an allowed internal developer's bearer token in **Access Tokens** for deployed environments.
6. Click **Export Cosmos Data** and review the source and document count.
7. Click **Save JSON**.

The download is a JSON array of raw documents with Cosmos metadata, including soft-deleted documents. Empty containers export `[]`. API failures do not produce a download. Existing default tool selection remains **Sync Redis Cache**.

## Backend contract

`POST /api/utils/get-data` accepts JSON `{ "db": "core", "container": "project" }`.

The operation in `src/functions/internal-dev/utils.js` runs the existing `assertInternalDevUser` before parsing or Cosmos access. It validates non-empty string names and reuses `getDatabase` and `getContainer` for the existing Cosmos connection. A raw SDK `SELECT * FROM c` and `fetchAll()` preserve complete document fields.

Success returns `{ success: true, db, container, count, records }`. Invalid JSON or invalid scope returns HTTP400. Existing caller checks return401/403. Cosmos failures return500 rather than a successful empty export. The operation does not create databases/containers, mutate documents, or refresh Redis.

The e2e adapter posts JSON to `/utils/get-data` with the selected environment's server-side `utilsFunctionsKey`. It does not use `migrationFunctionsKey` for this export. No dependency or Cosmos credentials are added to the React app.

See [[M6 E2E App Shared Access Tokens]], [[M6 Cosmos Usage Notes]], and [[M6 Upsert Data E2E]].

## Correction history

The initial head `9afd8d6b` added only React tooling and reused `migration/get-data`. The user explicitly required a backend Utils operation, so that implementation did not meet the request. Its fixture-only browser smoke did not prove the requested backend existed. The metadata claim was also unsupported because migration's `getRecords` helper strips underscore-prefixed metadata.

The corrected head adds the requested operation, changes its only export caller and function key, and retains focused handler tests. The existing migration operation remains unchanged for its other callers. This supersedes the earlier migration-based design and memory.

## Verification

- New handler tests failed before implementation. Valid scope returned400 instead of200 records, and malformed JSON escaped as a SyntaxError.
- All27 internal Utils handler suites passed,150tests, including13new get-data cases.
- Scoped ESLint and Prettier checks passed.
- E2E app tests passed,50tests. Typecheck and build passed.
- An actual-source HTTP bridge loaded the real handler, real authorization helper, real Cosmos connection helpers, and real Cosmos SDK against disposable emulator `vnext-EN20261123`. Unrelated integrations were isolated by the driver; the full Azure Functions host was not started.
- Native checks covered full metadata, invalid scope/JSON,401/403, empty and selected containers, missing-container failure, and unchanged documents after reads.
- The built React app called that bridge using its Utils key. A deliberately wrong migration key and no migration endpoint caught regressions to the old route.
- Downloaded JSON matched direct SDK results, including Cosmos-generated `_rid`, `_etag`, `_ts`, nested/falsy values, Unicode, and a soft-deleted document. Empty download was `[]`; switching containers exported the other container; missing-container failure removed Save JSON.
- The PR contains `cosmos-export-emulator.png`; uploaded attachment bytes were downloaded and compared exactly.
- The owned browser and smoke services were stopped. The disposable emulator container was stopped and auto-removed, including its synthetic dataset.

## Limits

The backend and browser buffer the full container. Large containers can exceed memory, response-size, or timeout limits. Concurrent writes mean this is not a transactionally consistent backup. Exported files can contain sensitive data and must not be committed.

The local toolchain warned that Node22.14.0 is below React Router's required22.22.0 and that `envFile` is deprecated. Commands passed despite those warnings. Tenant SSO, full Functions-host operation, deployment, and PR CI were not certified.
