---
project: Receiptify
type: workflow
status: implemented-local-live-pending
created: 2026-09-28
updated: 2026-11-15
tags: [receiptify, receipts, pwa]
---
# Receipt and image pipeline

1. Receive a shared Discord upload or a web upload into an authorized workspace; store the private original and job.
2. Gemini reads the clear image and returns versioned-schema JSON; backend validates and stores raw extraction plus a draft.
   Preserve printed item discounts and additional transaction vouchers separately, including before/after amounts and printed discount summaries. Flag ambiguous scope or unreadable values; never subtract an already-net line or aggregate discount summary twice.
3. The user opens the web/PWA review screen; browser loads the original image into memory for confirmation.
4. Edit data and inspect the receipt image; confirmation publishes data without uploading a candidate image.
   If totals still differ after known discounts/fees, correct the data or explicitly acknowledge the mismatch warning. The backend must validate acknowledgment against the current revision; retain discrepancy and audit evidence.
5. Backend validates permissions; commit data and clear the image reference in Postgres.
6. Delete the original only after a successful commit; cleanup failures must be retryable.

Keep the original if upload/extraction/confirmation fails or the web page has not been opened. Review is browser-based and does not run a local model or require an always-on computer.

Local evidence: authenticated original upload, private Storage rules and synthetic extraction → original preview → actual Edge publication → data-only confirmation passed in the database suite. Queue/lease/publication/cleanup-selection SQL is tested. Real Gemini/Discord and scheduled cleanup fault tests remain pending.

Approved catalog-aware extraction behavior is implemented locally: keep the merchant exactly as printed, then separately select an active canonical merchant, optional branch belonging to that merchant and active tags from only the receipt's authorized workspace. When no suitable match exists, Gemini may propose a new merchant, branch or tag; backend validation stores it as pending with visible AI provenance, and only user confirmation promotes a selected candidate to active autocomplete use. An explicit user correction can approve the printed value as a workspace alias of an existing merchant/branch, preventing repeat duplicates without editing source. The extraction instruction is packaged at `supabase/functions/extraction-worker/receipt-extraction.md` through Supabase `static_files` and loaded with `Deno.readTextFile`; text import attributes are unsupported by the Edge runtime. Active catalog and aliases are injected dynamically. Prompt/catalog/alias/receipt contents remain excluded from diagnostics.

The extraction prompt now requires item tags at every useful, evidenced level instead of stopping at one broad label: for example, corn can receive both `vegetable` and `corn`, while toothpaste can receive `personal-care`, `hygiene`, `toiletries` and `toothpaste`. Existing catalog labels remain exact; concise lowercase kebab-case proposals are allowed only when no catalog value fits. Brand, barcode, pack size, price and promotion text are not tags by themselves.

Promotion arithmetic is explicit. If an item row shows the discounted net and its attached promotion row shows the original amount and reduction—for example, `69,000` followed by `@99,000 -30,000`—the extraction is item gross `99,000`, item discount `30,000` and net cross-check `69,000`. The model must verify quantity and arithmetic, associate the promotion only when layout supports it, and warn with nullable uncertain values rather than treating the net as gross and subtracting the discount twice.

The worker records the downloaded original before creating its Discord archive, allowing retry from private Storage. Migration 0012 has PostgreSQL/type-check evidence and is now applied locally after the stack recovered. Hosted provider checks remain pending. Generated UI/warnings/receipt placeholder text now use English; printed/user facts are retained.

## Storage and quality

Confirmed receipts do not retain a receipt image. Pending originals may accumulate until confirmation without age-based expiry; successful confirmation safely removes the original after publishing the structured data. No compressed candidate is uploaded or retained. Orphan cleanup rules remain unresolved; storage pressure does not authorize automatic deletion of pending user data or paid upgrades.

Storage and Postgres do not share a transaction: publish first, then clean up. Never delete the sole usable image. Use versioned object paths and verify existence/type/size before switching references.

## Discord references

Confirmed family policy: retain receipt messages, with no manual deletion intended and no app-triggered deletion during confirmation, Storage cleanup or transaction soft deletion. This policy does not verify the integration by itself: the slash-command flow must still create a real accessible message with a usable image/reference.

Store guild/channel/message/attachment IDs as strings, message URL and the historical attachment URL; provide a button to open the original Discord message. Attachment URLs may expire; the Supabase compressed image is the application's retained copy. Deleting the Storage original does not delete the Discord attachment.

Slash-command attachments do not automatically supply a normal source-message ID. Code creates a separate persistent image-bearing bot message and records its real reference before AI completion; never fabricate IDs or delete family messages. Signature tests/Deno checks pass, but actual archive/deadline/post-message crash-window behavior still needs the configured bot/channel. No live Discord integration success is claimed.

After live `/link` succeeded but `/receipt` returned a generic rejection despite valid route/actor queries, the ingress handler gained privacy-safe structured diagnostics. Each failure now has a generated correlation UUID shared with the ephemeral Discord response plus a finite stage, allowlisted error code and duration in Supabase logs. It never logs the interaction body, Discord/user/channel/guild IDs, attachment URL, receipt content, linking code, database/provider text, email, token or secret. The first live reference isolated `validate_attachment` / `attachment_url_invalid`: slash-command uploads used Discord's `/ephemeral-attachments/` CDN path while the SSRF guard allowed only `/attachments/`. Both exact Discord path families are now allowed on the existing HTTPS/exact-host boundary; lookalike paths remain rejected. Local tests/Deno/full checks pass; deployment and live retry remain pending.

## Hosted confirmation diagnosis (2026-10-03)

Three live `receipt-confirm` POST attempts returned HTTP 400 after successful CORS preflight, authentication and a bounded compressed payload. The handler exposed only `request_failed`, and its function log contained lifecycle entries rather than the caught exception. A read-only production query found `branch_alias_conflict` on both current receipt drafts.

The prior alias trigger treated `printed_merchant` as a branch alias whenever a confirmed receipt had a selected branch. A merchant-level printed label could therefore be claimed by one branch and conflict when another receipt for the same merchant selected a different branch. The database rolled back confirmation, while the Edge handler mapped `catalog_alias_conflict` to the generic response.

Migration `0021_catalog_alias_scope.sql` now keeps canonical merchant labels and known merchant aliases merchant-scoped even when a branch is selected, while retaining branch-alias learning for distinct branch-specific printed evidence. It also removes legacy branch aliases identical to their canonical merchant label. A failing-before-fixed regression publishes two receipts through the real import, extraction and publication RPCs with the same printed merchant and different branches. The focused access suite passes 24/24 and the full isolated database suite passes 31/31. This is locally verified source only; the hosted migration remains unapplied, so the reported live receipt is not yet fixed in production.

## Hosted extraction persistence diagnosis (2026-10-04)

A live extraction job exhausted all five attempts with the safe message `The processing result could not be persisted.` Private failure history confirmed every attempt failed at the persistence stage with no Gemini HTTP/provider error. Structured function logs exposed the allowlisted database reason `catalog_value_unavailable` (`P0001`) for all five attempts.

The failed job's workspace had pending catalog values owned by other receipt drafts: one merchant, two branches and nine tags. The prior catalog-resolution triggers rejected any `pending_review` value whose single `source_transaction_id` differed from the transaction being updated. Gemini can legitimately propose the same merchant, branch or tag for concurrent receipts, so retries with the same extracted result failed deterministically rather than recovering.

Migration `0022_shared_pending_catalogs.sql` now lets concurrent drafts in the same workspace reference one normalized pending merchant, branch or tag. The first source transaction remains provenance, not exclusive ownership. AI draft persistence does not activate the value; only explicit confirmation or a validated manual Save does. Inactive values, workspace isolation and merchant/branch parent checks remain enforced. The regression failed first with `catalog_value_unavailable`, then passed through import, extraction and publication RPCs. Focused access tests pass 25/25, the full isolated database suite 32/32, and the project check passes 19 files/43 tests plus TypeScript, Biome and production build. Hosted deployment and resetting the exhausted job remain pending.

## Sources and related pages

Conversation 2026-09-27–29 and hosted confirmation diagnosis 2026-10-03; `docs/spec.md` sections 3, 6–7, 16; `supabase/migrations/0018_catalog_alias_learning.sql`; hosted Edge invocation evidence and read-only catalog-conflict query. [[02 Wiki/Projects/Receiptify/index|Index]] · [[02 Wiki/Projects/Receiptify/architecture|Architecture]] · [[02 Wiki/Projects/Receiptify/data-and-reporting|Data]].
