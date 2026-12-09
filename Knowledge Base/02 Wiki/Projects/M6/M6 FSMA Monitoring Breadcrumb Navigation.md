# M6 FSMA Monitoring Breadcrumb Navigation

## Work item 1503090

The Financial Sustainability Mitigation Actions breadcrumb on FSMA Action Progress returned to Setup instead of Monitoring. The destination component selects Monitoring only when the `tab` query parameter equals `monitoring`; otherwise it defaults to Setup.

## Fix

In `m6/src/app/features/project/project-detail/action-plans/fsma-detail-monitoring/fsma-detail-monitoring.component.ts`, the FSMA parent breadcrumb now includes `queryParams: { tab: 'monitoring' }`. The shared BaseHeader already binds breadcrumb query parameters to RouterLink. This follows the existing FMAP fix referenced by work item 1475940 and leaves FSMA Setup breadcrumb behavior intact.

## Validation

On 2026-10-13, `npm run build` passed, with existing bundle/CSS budget and Moment CommonJS warnings. `git diff --check` passed. Prettier formatting passed. The local browser redirected to ADB authentication, so an authenticated breadcrumb click-through was not verified. Compilation alone does not prove that interaction.

## Related

- [[M6 Project Workflows]]
- [[M6 Operations and Testing]]
- [[M6 FMAP FSMA Setup Notification Links]]
- [Azure DevOps bug 1503090](https://dev.azure.com/asiandevbank/itd-sovops/_workitems/edit/1503090/)
