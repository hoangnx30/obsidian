# M6 E2E Cosmos Data Export

## Goal and delivery

Export all documents from a user-selected Cosmos database and container through the internal e2e app.

- Repository: `m6-functions`.
- [DEV PR 115239](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/115239).
- Source branch: `feat/e2e-cosmos-export`.
- Commit: `9afd8d6b4e6f15f8b75925f18b8bef2874087540`.
- PR readback confirmed Active, non-draft, target `dev`, and exactly four files under `internal/e2e-app`.
- No merge, deployment, production read, or data mutation was performed.

## Usage

1. Open **Utils** and select **Export Cosmos Data**.
2. Select the source environment under **Connection settings**.
3. Choose a database suggestion or enter its exact name. Enter the exact container name.
4. Save the environment's bearer token in **Access Tokens** when required.
5. Click **Export Cosmos Data** and review the source and document count.
6. Click **Save JSON**.

The download is a JSON array of raw documents with Cosmos metadata. Empty containers export `[]`. API failures or malformed responses do not produce a download. Existing default tool selection remains **Sync Redis Cache**.

## Implementation

`app/routes/utils/export-cosmos-data.tsx` owns the request adapter, fields, result, and Blob download. `app/routes/utils.tsx` registers the tool and action. Logic tests and usage instructions are in `tests/export-cosmos-data.test.mjs` and the existing README.

The adapter reuses `POST /migration/get-data?db=...&container=...`. Existing server-side environment presets supply the migration function key. The browser's shared token provider supplies the bearer token. No new endpoint, dependency, Cosmos credentials, or connection configuration is introduced. Database/container values use `URLSearchParams`.

See [[M6 E2E App Shared Access Tokens]], [[M6 Cosmos Usage Notes]], and [[M6 Upsert Data E2E]].

## Verification

- `node --test tests/*.test.mjs`: 50 passed, including three export boundary tests.
- `npm run typecheck`: passed.
- `npm run build`: passed.
- Built-app browser smoke used a local HTTP fixture, not a real tenant. Downloaded JSON bytes preserved Unicode, nested objects, false/zero/null values, metadata, and every fixture document.
- Empty export downloaded `[]`. HTTP 403 and malformed API responses displayed errors and removed Save JSON.
- Server-side observations confirmed encoded database/container values and the selected environment's migration key and bearer token.
- The final build retained the existing default tool and exported a second selected database/container.
- The PR contains a screenshot. Attachment bytes were downloaded and compared with the original PNG.
- Temporary smoke services and the owned browser tab were stopped. The smoke server script was removed.

## Limits

The existing API and browser buffer the full container. Large containers can exceed memory, response-size, or timeout limits. Concurrent writes mean this is not a transactionally consistent backup. Exported files can contain sensitive data and must not be committed.

The local toolchain warned that Node 22.14.0 is below React Router's required 22.22.0 and that `envFile` is deprecated. Commands passed despite those warnings. Live Cosmos export, SSO acceptance, and PR CI were not certified.
