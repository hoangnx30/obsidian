# M6 10015033-000 Missing Post Nomination Workflows

## Observed DEV state — 2026-11-12

Authenticated browser inspection of project `10015033-000` as `ANB` confirmed:

- Nomination instance `10015033-000:fm-team-nomination:1794463960460`, run `01a1ce63-0dd6-74c9-8a73-eacd38eb8b71`, is persisted as Completed, `completed: true`, with no current tasks. Completion timestamp: 2026-11-12 14:22:58 Asia/Manila.
- The browser's successful project-scoped workflow query covering nomination and all six activity workflow families returned only nomination. FMA's own query returned `[]`.
- `GET core/fm-activity-setup` for the project returned `[]`, both on FMA and after navigation to FM Activity Setup. This is a cache-backed API observation, not a direct Cosmos absence proof.
- Published active primary FM member is Nan Zhang (`94cb38b5-40cc-45ec-aac1-cad4831c301d`); published alternates also exist.
- FM Activity Setup displays every activity as Not Required. All actual workflow switches are disabled with: `Not Required activities cannot be changed to Required after FM Team Nomination is completed.` Cost Estimates is separately unavailable.

## Source explanation

- `sovops-m6-default/src/activities/fm-applicability.ts`: with DEV applicability enabled, `isFmApplicabilityServerManaged` returns true for a cached project even without a saved setup. `getRequiredFmActivityCodes` returns `[]` when no setup exists.
- `sovops-m6-default/src/workflows/fm-team-nomination.ts:190-207`: after persisting nomination completion, the applicability branch returns without children when required codes are empty. This precedes child creation and primary-member validation.
- `m6/src/app/features/project/project-detail/fm-activity-setup/fm-activity-rules.ts:218-240`: without a saved configuration, required state is inferred from existing activity workflows. No children means false for every activity; completed nomination then locks false→true transitions.
- The nomination completion method sends member IDs/dates but does not itself save activity applicability.

[INFERENCE] The absent setup / empty required-code path explains the observed missing children and UI dead end. Exact Temporal activity results and terminal execution status were not read: CLI access was blocked because the configured API key is a Key Vault reference and the current Azure identity lacks secret-get permission. Do not report a verified Temporal failure or an observed early-return history.

## Recovery boundary

No business data writes, completion/reset, workflow dispatch, or application code changes were performed. Recovery should first confirm the intended Required activities, restore authoritative applicability, and dispatch only missing workflows through an authorized recovery path. Repeating Submit Updates alone is not evidence of replaying the already-completed nomination. A permanent fix should explicitly handle missing applicability at nomination completion rather than silently treating it as an intentional all-Not-Required configuration and locking it afterward.

Related: [[M6 Project Workflows]], [[M6 FM Team Nomination Published Retry]], [[M6 Browser Authenticated API Debugging]].
