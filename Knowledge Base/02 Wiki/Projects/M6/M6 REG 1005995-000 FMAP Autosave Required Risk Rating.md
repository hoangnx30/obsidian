---
type: diagnosis
status: investigated
created: 2026-11-27
updated: 2026-11-27
tags:
  - m6
  - fmap
  - validation
---

# M6 REG 1005995-000 FMAP Autosave Required Risk Rating

## Finding

REG FMAP Setup `ceef390b-18b3-46d7-90d7-859dc9ba0d6b` under project `1005995-000`, opened as DCP, does not autosave Frequency Type or Planned Completion Date because whole-record validation requires a missing Risk Rating. The frontend returns before issuing a PATCH. This is not evidence of a backend PATCH failure or a date-picker event failure.

## Live browser evidence

The initial GET returns `createdFrom: fma`, `type: fm-setup:fmap`, `active: true`, and `source: fm-setup-source:project-administration-manual`. The record has no `riskRating`, `frequencyType`, or `planCompletionDate`. Its `_ts` is `1795653925` and `_etag` is `"0300d298-0000-1900-0000-6b0781250000"`.

Risk Rating displays No Data. Frequency Type and the date picker are enabled. Complete Setup is disabled.

With outgoing Azure business mutations intercepted and aborted, selected One-time and 30-Nov-2026 through the real dropdown and calendar. Both values appeared locally. No business write was attempted. The browser console recorded the same validation result after each edit:

```json
{"code":"required","detail":"Field is required","meta":{"fieldId":"fm-setup:risk-rating","fieldName":"Risk Rating"}}
```

No inline error appeared next to either edited field. Reload discarded the local edits. Fresh GETs confirmed all three fields still absent and the same ETag and timestamp. No persisted business mutation occurred.

A separate browser-only counterfactual probe that replaced the rating requirement in a locally intercepted rules response timed out. It supplies no positive-result evidence. The original page and rules were restored, and unchanged persisted data was verified afterward.

## Exact rule

The live `GET /api/ruleset/section/fm-setup` response defines required Risk Rating for FMAP when `createdFrom != fm-reassessment`, except a migrated inactive item. This active FMA-created record satisfies that requirement. The rule has `enforceRequiredOnCreate: false`, but autosave uses `onCreate: false`, so that creation exception does not apply.

Risk Rating is rendered as `shared-rating`, not an editable field. DCP cannot supply the missing value on this page.

## Release source

Frontend `release/prd-26-nov-v1` at `da0ffc6df` was read in an isolated worktree. The user's active checkout and changes were untouched.

- `src/app/features/project/project-detail/action-plans/fmap-detail-setup/fmap-detail-setup.component.ts:157-184` queues changed keys, awaits `fmSetupService.validateRule()`, and returns without `batchUpdateActionPlan` if validation fails.
- `src/app/features/project/project-detail/services/fm-setup.service.ts:308-311` calls `validateEntity('fm-setup', this.fmSetup(), true, false)`. This validates the whole record, not only the changed key.
- `src/app/core/services/rule-v2.service.ts:783-805` iterates entity fields and stops at the first error when short-circuiting is enabled. Its required check is at `884-889`.
- `src/app/features/project/project-detail/components/fm-setup-setup-details/fm-setup-setup-details.component.html:4-35` binds both changed-field events. The real browser emitted validation logs for both interactions.
- `src/app/features/project/project-detail/action-plans/components/fmap-basic-information/fmap-basic-information.component.html:49-51` displays the rating without an editor.
- `src/app/features/project/project-detail/services/fm-setup.service.ts:1444-1478` loads the persisted record directly in this release. Do not assume the DEV canonical-publication projection documented in [[M6 Processing FMAP Setup Risk Rating Source]] also exists on this release.

## Resolution boundary

The missing/read-only rating and the required-validation contract must be reconciled with the intended rating source. Do not invent a rating, grant broader roles, or patch dropdown/date events as a workaround. Draft autosave versus full completion validation is a separate policy decision; preserving validation at the correct boundary matters.

This investigation identifies the current blocker, not why the rating was omitted historically. It makes no source changes, data repair, deployment, or claim that a backend save succeeds. No build or permanent test suite was run.

## Related notes

- [[M6 FMAP Complete Setup Ticket 1551107]]
- [[M6 Processing FMAP Setup Risk Rating Source]]
- [[M6 Project Workflows]]
