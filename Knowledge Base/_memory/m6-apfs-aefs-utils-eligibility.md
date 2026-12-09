---
name: m6-apfs-aefs-utils-eligibility
description: Manual APFS/AEFS starts bypass project stage/status only
type: project
modified: 2026-11-05
---

The manual `POST /api/utils/apfs-aefs-workflows` starter must not require Administration/Active projects. Set `requireAdministrationActive: false` only in `triggerApfsAefsWorkflowsByMonitoringIds`; retain the shared default so annual workflow creation still checks eligibility. **Why:** manual recovery is independent of current project lifecycle; automatic annual creation is not. **How to apply:** preserve exact-instance deduplication, actor requirements, AEFS-required filtering, and Temporal ID reuse policy. The production branch is `prd`, not `prod`. See [[M6 APFS AEFS Workflow Start Utility]].

Delivered via active PR109989 to dev (`1e8c20a2`) and PR109991 to prd (`16e4abfc`), two files each. Both branches pass43 focused tests and isolated HTTP smoke. Full dev3,023 pass; full prd2,829 pass plus one unchanged FC/FMC fake-timer timeout disclosed in PR. No merge/deployment.
