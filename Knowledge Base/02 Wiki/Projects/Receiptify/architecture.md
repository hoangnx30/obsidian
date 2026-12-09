---
project: Receiptify
type: architecture
status: implemented-local-live-pending
created: 2026-09-28
updated: 2026-11-15
tags: [receiptify, architecture]
---
# Receiptify architecture

Cloud-only: Discord slash command or web/PWA → Supabase backend → Gemini API free tier → Postgres draft → web review/confirmation → reports.

| Component | Role |
| --- | --- |
| React SPA/TypeScript/Vite | Responsive web application and installable PWA |
| Tailwind/shadcn/ui | Custom design-system foundation |
| Biome | Linting and formatting |
| React Hook Form + Zod | Forms and validation |
| Zustand | Shared client/UI state; no mirrored server data |
| TanStack Query + supabase-js | Server-state caching and Data/Auth/Storage/Functions requests |
| Supabase Auth | Google login; authentication does not itself grant app access |
| Postgres + RLS | Workspaces, receipts/items, transactions, jobs and audit records |
| Private Storage | Temporary originals pending review; confirmed receipts are data-only |
| Edge Functions | Discord, extraction, confirmation and cleanup; no large-image compression |
| Gemini free tier | Image → structured JSON with a configurable model |
| Vercel | Static SPA with deep-link rewrite and security headers; no app-owned auth function |

## Design constraints

Slash commands avoid a continuously connected Gateway server. Postgres jobs, idempotency keys, leases, bounded backoff and failed-state recovery are implemented/tested locally. Operator Vault/cron scheduling scripts exist; actual hosted extension/runtime configuration remains unverified. Jobs do not depend solely on in-memory background tasks.

Do not invoke a paid fallback on quota exhaustion. Dependencies are pinned, source and local checks have evidence. Configurable default Gemini model is not a live benchmark result. Secrets stay on backend. Reload authentication now uses Supabase browser PKCE with SDK-managed persistent storage; ADR-005 documents the accepted XSS/shared-device risk. See [[02 Wiki/Projects/Receiptify/sessions-and-retry|Session architecture]] and [[02 Wiki/Projects/Receiptify/implementation-status|Implementation status]]; Vercel and live provider verification remain pending.

## Sources and related pages

Conversation 2026-09-27–28; `docs/spec.md` sections 3–4, 16 (Draft). [[02 Wiki/Projects/Receiptify/index|Index]] · [[02 Wiki/Projects/Receiptify/receipt-pipeline|Pipeline]] · [[02 Wiki/Projects/Receiptify/security-and-access|Security]].
