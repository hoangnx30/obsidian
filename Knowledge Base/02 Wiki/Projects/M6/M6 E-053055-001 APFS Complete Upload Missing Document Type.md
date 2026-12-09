# M6 E-053055-001 APFS Complete Upload Missing Document Type

## Finding — 2026-10-20

Read-only investigation in the user's existing production Chrome profile for APFS monitoring `e0d557c7-a135-41d5-8cb2-e8efa821fa47`, project `E-053055-001`, agency Wuzhou Municipal Government, fiscal year 2025. No production business data was modified.

The reported Complete Upload problem is explained by the required document classification. The visible Documents table contains only:

- APFS with auditor’s opinion_A.pdf — Auditor's opinion on project financial statements.
- APFS with auditor’s opinion_B.pdf — Additional opinion on the use of loan proceeds.
- Management Letter.pdf — Management letter.

None is classified as `document-type:audited-project-financial-statement-apfs`. The filename containing APFS does not satisfy this requirement.

## Code evidence

`m6/src/app/features/project/project-detail/apfs/apfs-submission-review-monitoring/apfs-submission-review-monitoring.component.ts:310` computes `hasApfsDocument` by exact equality to `DOCUMENT_TYPE.APFS`. The Documents Upload action guard at line 2547 onward disables `COMPLETE_UPLOAD_APFS` when `hasApfsDocument()` is false. The enum is in `apfs/constants/document-type.contants.ts`.

The appropriate operational correction is to upload the APFS financial statements with the APFS document type, or correct the type of an existing file only after verifying it actually contains those statements. An auditor-opinion-only file should retain its opinion classification.

## Assignment evidence

Production M3 merged response identifies Dong Yan as `YD1`. Its core/team response includes an active primary Project Analyst assignment beginning `2023-07-18`, in addition to two older inactive assignments. Production ref-doc responses identify Dong Yan as the uploader of all three documents on `2026-10-16`.

The frontend authorizes FM team members, Project Team Leaders and Project Analysts for document editing. `project-api.service.ts` hydrates active Project Analysts into `AuthService`; `auth.service.ts` matches their onPremiseId. The inspected upload/action guards do not directly test the Closing project stage.

## Evidence limits

The current Chrome tab reproduced New Document / Link disabled and Documents Upload In Progress with Nan Zhang displayed as reviewer. The current session's identity was not verified as Dong Yan. Therefore this disabled New Document / Link state is not proof of Dong Yan losing upload permission. Adding/editing documents and completing upload are distinct gates. No production mutation or post-correction verification was performed.

## Related

- [[M6 APFS AEFS Upload Completion Actions]]
- [[M6 Project Analyst Workflow Authorization]]
- [[M6 AEFS Documents Upload Permission Diagnosis]]
- [[M6 Project Workflows]]

## Complete Upload versus Complete Setup

Checked on 2026-10-20: the checked-in APFS definition explicitly includes project-analyst in documents-upload / complete-apfs assigneeRoles. The action label is Complete Upload and requires an eligible In Progress display state. AuthService adds workflow read/update access for a matching active Project Analyst even without an Entra reviewers role. Document validation additionally requires DOCUMENT_TYPE.APFS.

Financial Accounting, Reporting and Auditing Complete Setup is a separate action: FmSetupLifecycleService.canComplete requires the current setup task assignee, the normal qa-review stage, and neither completed nor locked state. A Project Analyst role or document upload alone does not grant this setup action.
