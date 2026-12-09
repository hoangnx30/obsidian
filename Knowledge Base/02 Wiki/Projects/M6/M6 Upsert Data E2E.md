# M6 Upsert Data E2E

## Purpose

The internal E2E app's Upsert Data screen is a manual harness for the `m6-functions` `POST /utils/upsert-data` operation. It creates or replaces Cosmos records by `id` and refreshes the container's Redis cache.

## Input contract

- The endpoint accepts `records` as either one record object or an array of record objects.
- The E2E screen accepts one object or an array pasted into the JSON textarea.
- JSON file upload remains supported and retains its existing array-of-records format.
- When both textarea JSON and a file are supplied, the uploaded file takes precedence.
- Records without an `id` receive a generated UUID; Cosmos-reserved underscore properties are removed before persistence.

## Existing records

Cosmos Upsert replaces the complete stored document when both `id` and partition-key value match; it does not merge individual fields. Fields omitted from the submitted record therefore disappear from the stored document. A matching `id` with a different partition-key value may identify a separate item instead. After persistence, the Redis cache entry is overwritten with the returned record.

## Validation

Backend unit coverage verifies normalization of single-object and array payloads. The E2E React Router app is verified through TypeScript typecheck and production build.

## Related

- [[M6 E2E App Shared Access Tokens]]
- [[M6 Internal Dev Caller Authorization Helpers]]
