# Demographics Reporting Workflow

## User Type

- UTDesign Staff

## Goal

Generate demographic visualizations and maintain demographic data flow.

## Pages Involved

- [pages/newDemographics.vue](../pages/newDemographics.vue)
- Legacy page: [pages/Demographics.vue](../pages/Demographics.vue)

## Current Status

- Active route in navigation is newDemographics.
- Legacy Demographics page still exists and contains older monolithic implementation.
- Demographics API/schema alignment is partially legacy and requires ongoing cleanup.

## Workflow

1. Open Demographics (newDemographics) page.
2. Configure filters, time period, and chart settings.
3. Submit query to fetch chart dataset.
4. Review rendered chart output.

## TODO

- Finalize demographics endpoint/schema alignment so newDemographics workflow is fully production-grade.
- Consolidate upload/query behavior into a single maintained page path.
- Remove or archive legacy Demographics page once migration is complete.
