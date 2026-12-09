# M6 Cosmos Nested Patch Paths

## Nested array field updates

Confirmed by source inspection on 2026-10-20: `m6-functions/src/utils/cosmos.js:173` passes patch operations unchanged to Cosmos SDK. Local mode wraps them in `{ operations }`; deployed mode passes the operations array. `src/functions/internal-dev/patchData.js` also preserves the operations array.

A `set` operation with path `/agencies/0/rows/6/value` targets `document.agencies[0].rows[6].value`: the first agency and seventh row. Parent arrays and the target row object must exist. `set` can add the leaf property if missing; it does not recursively create missing parents. Indices select current array positions, not business IDs. An object supplied as the leaf value replaces that leaf object rather than merging its properties.

## Evidence and limits

- Source: `m6-functions/src/utils/cosmos.js:173-187`.
- Source: `m6-functions/src/functions/internal-dev/patchData.js:74-79`.
- Microsoft documentation: https://learn.microsoft.com/en-us/azure/cosmos-db/partial-document-update
- This check inspected code and official API semantics; no live document was patched.

Related: [[M6 Architecture Overview]], [[M6 Upsert Data E2E]].
