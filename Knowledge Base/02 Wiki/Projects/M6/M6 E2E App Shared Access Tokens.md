# M6 E2E App Shared Access Tokens

## Decision

The `m6-functions/internal/e2e-app` uses one root-level access-token store instead of separate token inputs on every screen. The shared `AccessTokenProvider` keeps one token per environment id in browser `localStorage` under `m6-e2e-access-tokens-v1`.

The navigation area exposes the single **Access Tokens** panel. Testers paste each environment token there once, can temporarily reveal token values, and can clear all saved tokens from the browser.

## Form contract

Each route still sends its selected `environmentId` to its React Router server action. `AccessTokenInput` resolves the saved token for that environment and adds it as a hidden `token` form field, preserving the existing server-side action contracts and Authorization-header construction.

Multi-form screens such as Status, Start FM Workflows, and Utils include the shared hidden input in every independent form/fetcher submission. The Migration production-backup operation maps the token stored for environment `prd` to its separate `prdAccessToken` field.

Connection panels retain the per-screen environment selector but replace editable token fields with a Saved/Not set status. This makes it visible which environment token will be used without duplicating credential entry controls.

## Persistence and security

Tokens survive route navigation and browser reloads but remain local to the current browser profile. They are not placed in URLs or loader query strings. Because `localStorage` is persistent browser storage, testers should use **Clear all** on shared machines or browser profiles.

The shared token panel and hidden inputs are client-side only; Azure Function keys remain server-side in the environment presets.

## 401 troubleshooting

An isolated browser-to-mock-API diagnostic verified both relevant boundaries: React Router form submissions include the saved `token` field, and route actions forward it downstream as `Authorization: Bearer <token>`. The `legacy-apfs-aefs-workflows` Utils submission was also captured with its token and environment id intact.

When a deployed environment still returns 401, first confirm the screen's selected environment matches the environment where the token was saved. Then check token expiry/audience and the endpoint-specific Azure Function key. Internal role/allowlist rejection inside the Functions handler normally returns 403, while a 401 more often originates before the handler from the Functions host or an upstream authentication layer.

Related: [[M6 Functions NestJS Migration Architecture]], [[M6 Legacy APFS AEFS Workflow Backfill Utility]].
