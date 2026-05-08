# Team Adjustment and Export Workflow

## User Type

- UTDesign Staff

## Goal

Finalize team membership after generation and export deliverables.

## Pages Involved

- [pages/teams.vue](../pages/teams.vue)

## Steps

1. Open Teams page.
2. Select semester archive dropdown.
3. Review assignment metrics by All/Wednesday/Thursday tabs.
4. Open a team row to inspect members.
5. Enable edit mode.
6. Move members between teams or remove members as needed.
7. Persist updates (POST /api/teams/assign is called by page actions).
8. Export final teams CSV from Export Teams button.

## Outputs

- Updated team rosters saved in DB.
- CSV export artifact for downstream usage.

## Notes

- CSV replace can bootstrap team shells from project labels if semester has no existing teams.
- Complex CSV replacement logic should be regression-tested after schema/API changes.
