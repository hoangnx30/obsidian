---
project: Receiptify
type: setup
status: implemented-live-configuration-pending
created: 2026-09-28
updated: 2026-09-28
tags: [receiptify, development, oauth, integrations]
---
# Real integration setup

## Selected full local main flow

The user clarified that React, Auth, database, Storage, Edge Functions and dispatcher should all run locally against a clean database, with production business logic rather than sample/mock flows. This supersedes the earlier hosted-dev recommendation as the selected development environment. Google OAuth and Gemini necessarily remain cloud providers; Discord public ingress remains separate.

Run npm run dev:real:local. The command applies local migrations without reset/seed, obtains the local public key without logging it, starts actual functions/React and serially dispatches the persistent queue and safe cleanup. Root .env holds Google credentials and the two operator-configured email/role mappings; root .env.real.local holds public config only; backend provider/worker values remain in supabase/.env.real.local. No real email/secret values are included in this wiki.

The user explicitly authorized local data deletion and supplied the two intended Google identities. Old local DB/Auth/Storage volumes were wiped; recreated schema and runtime counts showed zero users/workspaces/transactions before first sign-in. Provisioning requires confirmed Auth email plus a matching verified Google identity, grants only configured emails, is idempotent and preserves personal RLS even for group Admin. No client self-provisioning or fake-account seeding.

Current runtime checks passed: local Google availability, Google authorization redirect with local callback, served local frontend config/no provider secrets. Tests passed: six runtime/config, 22 unit/component, 22 isolated PostgreSQL plus build/types/Biome. Actual Google Console callback/login, Gemini receipt quality and Discord public ingress remain pending; startup wiring is not a claim of a live receipt extraction benchmark.

Ctrl+C stops React/functions/dispatcher and retains Supabase services/data. To stop Docker services safely use npm exec -- supabase stop. No hosted database or production deployment is used by this local launcher. The existing dev:real command still supports separately configured frontends/backends.

Local React can use production business logic with real Google OAuth and receipt extraction. The new real-mode launcher never seeds synthetic accounts, provisions access or deploys services. Prefer a separate hosted Supabase development project for Auth/Storage/Edge/Cron parity; Docker is supported through explicit provider/function configuration and trusted dispatch. Do not mix family production records with test fixtures.

## Configuration ownership

- Browser: Supabase API origin/public publishable key only, from project Connect or Settings → API Keys. Root .env.real.local is ignored; all provider/service secrets remain server-only.
- Google OAuth: create a Web application client in Google Auth Platform Clients, then store ID/secret in Supabase's Google provider. Google redirect URI is the Supabase callback; Supabase's app redirect is exactly the local React origin. Docker Auth uses this project's port 54331, not the tutorial default.
- Gemini: AI Studio API key from a dedicated free-tier project; supported vision/JSON model configured in the backend. Check actual Free plan/quota and terms before receipt upload; no paid fallback.
- Worker: generate a cryptographically random secret and store the same value in Edge secrets and scheduler Vault. Upload merely queues work until a dispatcher invokes extraction-worker.
- Discord: Developer Portal application ID/public key/bot token; server/channel IDs via Developer Mode. Configure a verified household route and one-use account linking after web extraction works. Localhost cannot receive Discord interactions without a controlled HTTPS tunnel.
- Supabase runtime: the current adapter uses platform-injected URL/anon/service-role variables; never expose privileged keys to React. CLI credentials are operator-only, not app environment.

## Setup and verification

### Gemini unavailable diagnosis

Subsequent 400 diagnosis (2026-09-28): user supplied an attempt-five failure with HTTP 400 / INVALID_ARGUMENT. Metadata for the source image showed JPEG within app size/dimension limits; no personal image was resent. Bounded synthetic text probes with both minimal and full receipt schemas returned 503, so they did not isolate the original 400 cause. A generated blank PNG with the receipt schema then returned HTTP 402 / RESOURCE_EXHAUSTED explaining depleted prepayment credits. This later billing response must not be represented as proven explanation for the earlier 400.

Stop further probes/retries until the owner checks the API key's project tier in AI Studio. The product remains free-tier-only: do not purchase credits, enable paid billing, change model or disable unrelated project billing automatically. Prefer an explicitly verified Free-tier project/key; metadata availability alone does not prove inference is free. [Gemini billing guidance](https://ai.google.dev/gemini-api/docs/billing) documents depleted Prepay credit response 402 and switching between project keys; checked 2026-09-28. No secret, project ID or receipt content retained in this note; no source/provider configuration was changed during diagnosis.

On 2026-09-28 the user reported gemini_unavailable after a real web upload. A metadata-only check for configured gemini-3.1-flash-lite returned HTTP 200 and generateContent support. A tiny synthetic text request using the app's exact extraction JSON schema reproduced HTTP 503 / UNAVAILABLE with a provider high-demand explanation; no personal receipt was resent for diagnosis. This is evidence of current provider overload, not proof that every original generic error has the same HTTP cause.

The observed local job was queued after two attempts with gemini_unavailable. Existing queue backoff waits 60 × 2^attempts seconds (capped at one hour), up to five attempts; the dispatcher may poll frequently but cannot bypass next_attempt_at. Keep the local runner active, wait for retry, and use authorized UI Retry if attempts are exhausted. Do not upload duplicate receipts or enable paid fallback. At diagnosis time the adapter collapsed non-429 errors; the subsequent user-requested observability implementation below supersedes that limitation.

Evidence: user report, model metadata/synthetic-schema response and read-only local queue inspection; adapter and migration 0004. [Google retry guidance](https://ai.google.dev/gemini-api/docs/troubleshooting), accessed 2026-09-28. Secrets, original JSON/image contents and account identifiers are not recorded here.

Authoritative step-by-step instructions: repository docs/real-development.md. Review/apply migrations to the intended dev project, configure OAuth origins and identity registration, provision verified Google UUIDs through trusted SQL, configure backend secrets/functions, then Vault/Cron. Authentication alone never grants app access.

Real mode forces sample login off and uploads on, checks public config and Google availability, and refuses silent port changes. Public configuration checks are not a guarantee that deployed functions, grants or Gemini scheduling work. User handlers authenticate internally with getUser/active grants even when legacy gateway verification is disabled; Discord and workers use signature/secret checks.

Verified locally: three new configuration tests, 22 existing unit/component tests, build/types/Biome and three Deno authentication/CORS/worker tests. Real Google login, representative Gemini extraction, hosted schedule and Discord archive remain unverified pending owner configuration. No cloud project, deployment or live bot registration was performed.

## Sources and related pages

## Local logs and private failure history

The user requested visible local logs and more specific persisted errors. npm run dev:logs now follows allowlisted worker JSON events from the previous five minutes onward; after one runner restart, dev:real:local also forwards safe events in the main terminal. Startup failure events identify stage/port conflict without printing raw CLI errors.

Events correlate request_id, job_id, attempt, stage, model, HTTP/provider status and duration. Gemini errors distinguish HTTP request/auth/access/model/quota/availability plus network/timeout/output failures. Messages are canonical app-authored explanations, never raw provider text. Secret/provider bodies, prompts, names/emails, image/receipt text, URLs and stacks are excluded. CLI intentionally omits free-text messages; private SQL diagnostics retain canonical explanations.

Migration 0014 applied locally with data retained: private.extraction_errors stores per-failure request/attempt/history; extraction_jobs.error_details keeps the latest snapshot. Current processing lease controls writes, stale/replayed requests do not duplicate history, unknown fields are rejected and clients cannot read/write history. Existing retries/backoff are unchanged; retryable is a hint only. Legacy errors cannot be retroactively enriched.

Repository docs/local-logs.md contains exact log commands and SQL queries. Tests passed: 24 unit/component, 23 isolated PostgreSQL, seven Node config/runtime/log-filter and four Deno including actual adapter simulated 503, plus build/types/Biome and Deno checks. Read-only local inspection verified migration and privileges. No sample records inserted into the user's DB, no personal receipt resent or provider configuration changed; history was empty until a subsequent actual failed attempt. Hosted deployment remains separate.

Related: [[02 Wiki/Projects/Receiptify/database-schema|Database diagnostics schema]]. Source: user request 2026-09-28, repository spec/diagnostic code/migration 0014, docs/local-logs.md and verification outputs.

User request 2026-09-28; repository docs/spec.md, docs/real-development.md, scripts/local/real.mjs, scripts/local/real-config.mjs/tests, supabase/config.toml and verification outputs.

Official sources accessed 2026-09-28: [Supabase API keys](https://supabase.com/docs/guides/getting-started/api-keys), [Google OAuth](https://supabase.com/docs/guides/auth/social-login/auth-google), [Edge secrets](https://supabase.com/docs/guides/functions/secrets), [Gemini keys](https://ai.google.dev/gemini-api/docs/api-key), [Gemini billing](https://ai.google.dev/gemini-api/docs/billing), [Discord setup](https://docs.discord.com/developers/quick-start/getting-started).

[[02 Wiki/Projects/Receiptify/index|Index]] · [[02 Wiki/Projects/Receiptify/local-development|Local development]] · [[02 Wiki/Projects/Receiptify/security-and-access|Security]] · [[02 Wiki/Projects/Receiptify/receipt-pipeline|Receipt pipeline]].
