---
name: m6-prd-pipeline-dependencies
description: PRD depends on build, not REG; reference PRD-only needs build
type: project
modified: 2026-11-19T06:57:19.877Z
---

M6 PRD deployments must not depend on REG deployment. **Why:** PRD-only runs need their artifact/quality prerequisites, not successful lower-environment deployment. **How to apply:** Functions/reference PRD should depend directly on build with its success guard; reference build selection must include both manual PRD selection and non-manual PRD branch execution. Frontend already depends on test; document-service shared template already depends on build. Worker template `standard-task-execution-pattern/pipelines` (ID `0d1c10ef-f90f-42df-810e-7fc1480a6b7b`) was inaccessible via API, SSH and preview on 2026-11-03; do not guess supported overrides. Document service has develop, not dev. See [[M6 Operations and Testing]].

On2026-11-19, preview still failed shared-template READ permissions for frontend and worker, but normal run_pipeline queues succeeded without overrides/auth changes. Preview access is not a reliable queue-permission gate. Current definitions: frontend1636 and Functions1635 in itd-sovops; worker2359 in standard-task-execution-pattern. Select DEV/REG true and explicitly disable all other environments; worker uses deploy_to_sit/deploy_to_uat instead of frontend/Functions deploy_to_tst/deploy_to_fix. Pin self refs/heads/dev and its version per run.

Read actual job/task results, not just overall success: deployed frontend452132 and worker452133 were partiallySucceeded after Snyk policy errors; Functions452134 test stage was green while actual tests/coverage were condition-skipped (NODE|22 != node). See [[M6 Inactive Task Notifications Ticket 1526724]] and [[M6 Operations and Testing]].

2026-12-02 verified Functions459502 and worker459503 deploy both DEV/REG. Flex AzureFunctionApp task success can precede OneDeploy completion: task39 finished09:21:34Z while exact DEV platform deployment11ccb633-f0ce-432b-8933-257741e0a187 reached status4/complete/active at09:22:10Z. **How to apply:** inspect exact `/sites/{app}/deployments/{id}` and its log, not just initial status0/complete=false plus task "Deployment Succeeded". AppInsights annotation403 is separate from package upload. Final ARM worker image/tag and latestReady equality prove rollout, not authenticated business health. See [[M6 SharePoint File Utility Ticket 1554923]].
