---
project: Receiptify
type: development
status: locally-verified
created: 2026-09-28
updated: 2026-10-01
tags: [receiptify, development, english-ui]
---
# Local development and English UI

The user requested an English application and a running environment for hands-on testing. Application labels, forms, validation/warnings, receipt review, generated system text and Discord responses now use English. Original printed/user-entered facts are not translated. VND currency and Asia/Ho_Chi_Minh calendar-month reporting remain unchanged.

## Start and use

Current session/retry upgrade: both real and sample modes use Supabase browser PKCE/session persistence. Sign in once and the SDK restores the account after reload from browser storage. No `SESSION_SECRET`, app callback, Vite auth middleware or hosted auth Function remains. The Google callback still targets Supabase Auth on API port 54331 locally; the React root is the allowed app redirect.

An isolated Chrome fixture covers PKCE, browser-storage reload persistence, global logout/storage clearing, retry states and four widths. Static configuration tests cover Vercel SPA fallback/security headers and rejection of obsolete cookie flags. Interactive Google login and hosted Vercel behavior remain pending. See [[02 Wiki/Projects/Receiptify/sessions-and-retry|Sessions and retry UX]].

Current user-selected setup is the clean real local flow: `npm run dev:real:local`. The previous local sample/Auth/Storage data was explicitly deleted and recreated with all 13 migrations; runtime verification showed zero users/workspaces/transactions before first local login. The command starts actual Docker Auth/Postgres/Storage, Edge handlers, React and serial extraction/cleanup dispatch. Google/Gemini stay cloud services. Do not run sample startup or fixture-producing API/E2E tests if keeping this database clean.

Google credentials live only in root .env; public frontend env now points to API 54331 with its local public key, sample login disabled and upload enabled. The user explicitly supplied two intended Google identities/roles; server-only operator allowlist provisioning requires matching confirmed email and verified Google identity before creating Personal/Household spaces and granting Admin/Member access. Real emails are not documented here. No fake accounts or outsider grants. First sign-in may need one sign-out/in after the next provision tick.

Verified current wiring: Auth advertises Google, authorize redirects to Google using callback http://127.0.0.1:54331/auth/v1/callback, actual served frontend targets local API and contains no provider secrets. Google Console callback registration and actual login/receipt extraction still need user verification. Six config/runtime tests, 22 unit/component tests, 22 isolated PostgreSQL tests (including verified-identity allowlist/idempotency/privacy) and build/types/Biome passed. Ctrl+C stops app/functions/dispatcher but retains Supabase services/data.

The following sample-mode instructions and seed inventory describe the separate synthetic mode and prior inspection, not the current selected database contents.

From the repository, run `npm run dev:local` with Docker running. Open http://127.0.0.1:5173, choose Household admin or Household member, and click Sign in locally. Both access Demo household; each has an isolated Personal workspace. Sample income, expense and item/tag data is synthetic. Test manual entry/edit, monthly/tag/item views, Trash/restoration and role/privacy behavior.

`npm run dev:prepare` applies migrations and prepares accounts/data without starting Vite. Startup reuses the isolated Receiptify API at 54331/database at 54332 or starts it when needed. Seed version/fixture ownership prevent overwriting unrelated accounts or repeatedly resetting sample edits. Existing records are retained; no production data is seeded or deleted.

## Sample definitions and actual persistence

The dashboard is not backed by mocked API responses. Synthetic templates are in scripts/local/dev.mjs; synthetic account definitions are in shared/development-accounts.json. Startup saves the records into actual local PostgreSQL through user-scoped save_transaction RPCs, producing ordinary transactions/audit. Items, tags and merchant facts are inside transaction data JSONB.

Default seed is 12 household transactions plus two personal entries, with two Auth fixtures and three workspaces. Read-only inspection found 14 marked sample rows/two fixture accounts. Seed version 1 in the admin fixture's app metadata prevents resetting data on normal restart; edits persist. Random API/E2E fixtures also live in the local stack but are not automatically household members. PGlite tests use a separate in-memory database.

PostgreSQL persists in Docker named volume supabase_db_receiptify; receipt bytes in supabase_storage_receiptify. These are Docker-managed Linux paths, not frontend files or browser caches. See repository docs/local-data.md and [[02 Wiki/Projects/Receiptify/database-schema|Database schema]] for the verified locations and safe read-only inspection.

## Local sign-in guards

Convenience password sign-in is available only with a development build, explicit local flag, loopback application and HTTP loopback Supabase API on port 54331. It uses real local Supabase Auth and existing access grants/RLS, never mock authorization. Production remains Google-only. Only public URL/anon config is supplied to Vite; service keys stay in preparation code. Production bundles were checked and contain no synthetic test-account password or emails.

Gemini/Discord/scheduler configuration remains separate in sample mode. Sample startup leaves receipt upload disabled; it does not simulate successful AI processing. Sample sessions use the same browser persistence and must be signed out when switching users or using a shared device.

## Real integration mode

The user requested local Google login, real upload and Gemini extraction using production flows. `npm run dev:real` is now separate from `dev:local`: public config in ignored .env.real.local, Google-only sign-in, receipt uploads enabled, no sample seeding or automatic access grants. It validates public key/origin, rejects unsupported VITE variables and privileged keys, checks Google provider availability and fixes port 5173. `dev:real:check` is offline public-config validation, not proof of backend integration.

Earlier recommendation was local React against a separate hosted development backend for Cron/runtime parity. The user subsequently selected clean Docker development with automatic local dispatch through dev:real:local. The same business handlers/queue run locally, but hosted uptime/quotas/Cron still require separate production checks. No hosted data was reset or seeded.

The repository guide docs/real-development.md lists where every public key/provider secret/ID comes from and where it belongs. Google callback points to Supabase Auth; the app redirect and APP_ORIGIN point to React. First-time Google Auth identities still require trusted app grants/workspace provisioning; no client self-provisioning is added. Web upload/extraction can be configured before Discord. Real extraction requires a dispatcher, not merely an enabled upload button.

User Edge handlers retain getUser/active-grant authorization with gateway verify_jwt=false for modern Supabase signing keys. Discord retains signature validation and workers retain dispatcher-secret validation. Provider credentials, receipt contents and tokens are never recorded in this wiki. See [[02 Wiki/Projects/Receiptify/real-integration-setup|Real integration setup]].

New verification: three test-first configuration cases passed, existing 22 unit/component tests passed, build/types/Biome passed, and three Deno auth/CORS/worker tests passed. Unconfigured real startup fails closed. Google, Gemini, hosted Cron and Discord live checks remain pending; no external deployment/provisioning was performed.

## Evidence

Build, types, Biome, 22 unit/component tests and 21 PostgreSQL tests passed. English browser journeys cover manual lifecycle, long-receipt compression and synthetic extraction/real Edge confirmation. The added local-login browser test passes account switching, private-entry isolation and Member denial of household settings. Longer English labels exposed 320px header overflow; wrapping fixed it and the responsive regression passed. Current local login/dashboard were inspected with no console errors.

The local stack recovered and migrations 0012/0013 applied successfully. The prior pending-0012 note is historical; hosted provider validation is still pending.

## Sources and related pages

User English/local-environment request 2026-09-28; repository README.md, docs/setup.md, docs/spec.md, scripts/local/dev.mjs, auth local guard, migration 0013 and test outputs. [[02 Wiki/Projects/Receiptify/index|Index]] · [[02 Wiki/Projects/Receiptify/frontend-design-system|Frontend]] · [[02 Wiki/Projects/Receiptify/security-and-access|Security]] · [[02 Wiki/Projects/Receiptify/implementation-status|Verification]].
