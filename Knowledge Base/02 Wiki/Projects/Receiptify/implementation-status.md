---
project: Receiptify
type: verification
status: local-verified-live-pending
created: 2026-09-28
updated: 2026-10-04
tags: [receiptify, implementation, verification]
---
# Implementation and verification status

The user requested incremental-implementation auto after planning. Local source/dependencies/tests were implemented in verified slices. This is not a deployed or fully live-verified release.

## Implemented locally

React SPA/TypeScript/Vite, Tailwind/shadcn primitives/tokens, Biome, React Hook Form/Zod, Zustand, TanStack Query and Supabase SDK. Manual/itemized entries, discount metrics, revision edits, Trash/restore, server audit snapshots/settings, monthly/merchant/tag/item views, receipt inbox/review, browser compression and private image display.

Supabase migrations implement access grants, personal/group RLS, protected RPC writes, private image policies, durable jobs/leases/retries, raw extraction runs, revision-bound acknowledgment, image publication/cleanup and Discord linking/routes. Edge code implements JWT/access checks, bounded image inputs, Gemini structured-output validation, signed Discord ingestion, one-use linking, persistent archive creation and worker-secret protection. Operator scripts cover provisioning, command registration and Vault-backed scheduling; they are not live setup evidence.

## Observed evidence

- Clean scripts-disabled npm ci, TypeScript/build and Biome checks passed.
- 21 unit/component tests passed: accounting, valid/manual edits, schema, image guards, extraction and signatures.
- 21 real PostgreSQL migration/RLS/RPC tests passed in PGlite; test auth/storage schemas are equivalents, not a substitute for service testing.
- Direct tests against isolated local Supabase API/Storage passed owner/Member/Admin/outsider access, private images/signed URLs, privileged-RPC denial, shared lifecycle, authenticated Edge upload and cross-user upload denial.
- Deno checked all six Edge entry points; three runtime tests and lint passed.
- Chrome passed manual create/tag/edit/Trash/restore/logout at mobile/desktop widths, synthetic long-image compression and synthetic extraction through actual local Edge confirmation/image download. Synthetic extraction is not a Gemini evaluation.
- Native npm audit reported zero known vulnerabilities.
- Clean pinned installation passed; registry signature audit verified 192 signatures and 104 attestations. Provenance is evidence, not a blanket security guarantee.

Failed-before-fixed regressions included immutable metadata in edit forms, a stuck expired final worker attempt and insufficient SQL payload-shape checks. Storage unauthorized DELETE may return an empty success; tests verify the file remains intact. The receipt E2E initially hit origin-specific CORS; configuring the isolated test origin fixed it without opening production CORS.

On 2026-10-01, a reported regression showed September data after selecting October 2026. The root cause was inconsistent use of the shared month state: Transactions/Trash and Purchased items ignored it, while By tag derived visible tag rows from every month. These views now filter `occurred_on` by the selected month before search or row derivation. Three failing-before-fixed component regressions passed afterward, along with TypeScript, Biome, all 46 unit/component tests and the production build. Authenticated browser replay was intentionally skipped because the running loopback project was the clean real-local stack and its rules prohibit fixture-generating sample E2E commands.

On 2026-10-01, the user selected a static-only Vercel SPA and explicitly accepted ordinary browser session persistence. Supabase browser PKCE now persists/refreshes identity; app-owned auth handlers, cookies, Vite middleware, Pages Functions and their secrets/config were removed. `vercel.json` adds the documented SPA rewrite plus security headers. Failing-before-fixed tests cover persistence options, obsolete middleware/config removal and Vercel config. TypeScript, Biome, 41 tests, 12 local config tests, production build and isolated Chrome PKCE/reload/retry/global-logout/storage-clearing flow passed. Sensitive configured values and obsolete auth markers were absent from `dist`. Hosted Vercel/Google/deep-link/header behavior remains unverified.

Live Discord configuration reached successful account linking, but `/receipt` still returned the generic rejection even after route/actor database checks. The ingress now emits `discord_request_failed` with a response-visible correlation UUID, bounded stage/error code and duration, while excluding IDs, URLs, receipt/link/provider/database details and credentials. The first live reference isolated Discord's slash-command `/ephemeral-attachments/` CDN path, which the prior SSRF allowlist rejected. The guard now accepts that exact path family alongside `/attachments/` without widening hosts/protocol/credentials/ports. The failing-before-fixed URL regression, Deno check/lint, TypeScript, Biome, 43 tests and production build passed; deployment and live retry remain pending.

On 2026-10-03, three hosted `receipt-confirm` attempts reproducibly returned HTTP 400 with generic `request_failed`. Invocation evidence ruled out CORS, missing authentication and image-size limits. A read-only production query showed `branch_alias_conflict` on both current drafts. Source inspection tied this to `private.learn_confirmed_catalog_alias`: when a branch was selected, the trigger learned `printed_merchant` as a branch alias, so the same merchant-level printed label conflicted across different branches. Migration `0021` now preserves merchant scope for canonical merchant labels and known merchant aliases, removes redundant legacy branch mappings, and retains distinct branch-specific alias learning. The regression failed with `catalog_alias_conflict` before the migration and now passes; focused access tests are 24/24, the full isolated database suite is 31/31, and the project check passes 19 test files/43 tests plus TypeScript, Biome and production build. No hosted migration/deployment was performed.

On 2026-10-04, a hosted extraction job reached the five-attempt limit with `persist_failed`. Private diagnostics and structured function logs showed persistence-stage `catalog_value_unavailable` on every attempt, with no Gemini provider failure. Read-only counts found pending values in the same workspace owned by other drafts: one merchant, two branches and nine tags. Migration `0022` now allows cross-draft reuse of the same normalized pending value while preserving the first proposal as provenance; only explicit confirmation or validated manual Save activates it. The regression failed before the migration and now passes; access tests are 25/25, the full isolated database suite is 32/32, and the project check passes 19 files/43 tests plus TypeScript, Biome and production build. No hosted deployment or live job reset was performed.

## Pending and deferred

Live Google OAuth, actual Gemini free project/model/accuracy, real Discord bot/channel/deadline/archive and hosted cron remain unconfigured/unverified. No deployment, live command registration or real family receipt processing was performed. Representative user-device readability remains a check.

Migration 0012 persists received original metadata before Discord archive creation; the initial local application timed out, but the stack subsequently recovered and 0012 applied successfully. Migration 0013 now changes future generated receipt labels to English. Hosted Discord persistence/archive still needs real provider testing.

The app now uses English and runs with real local test accounts/sample spaces through npm run dev:local. Updated evidence is in [[02 Wiki/Projects/Receiptify/local-development|Local development]]: 22 unit/component and 21 PostgreSQL tests, English browser journeys, guarded local sign-in/privacy test, types/Biome/build and production credential-exclusion check. No live provider configuration was added.

Storage growth management and database/image backup remain [[02 Wiki/Projects/Receiptify/technical-debt|TD-001/TD-002]]; budgets/refunds remain deferred. No ambiguous orphan expiry is enabled. Authentication now persists in browser storage under ADR-005; the documented XSS/shared-device tradeoff remains an accepted risk rather than a verified security guarantee.

Git initialization was rejected by automatic approval review because AGENTS.md required explicit Git authorization. No repository/commits were created; do not claim the incremental commit checklist passed. Future work must obtain explicit authorization rather than bypass this rejection.

## Sources and navigation

User auto request and tag clarification 2026-09-28; repository docs/verification/release.md, docs/setup.md, tasks/todo.md and test outputs. [[02 Wiki/Projects/Receiptify/index|Index]] · [[02 Wiki/Projects/Receiptify/implementation-plan|Plan]] · [[02 Wiki/Projects/Receiptify/security-and-access|Security]] · [[02 Wiki/Projects/Receiptify/open-questions|Remaining gates]].
