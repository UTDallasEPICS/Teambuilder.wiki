Teambuilder uses an sqlite database managed through JS via Prisma.
Tables include:
* `User`
* `Partner`
* `Project`
* `Team`
* `TeamToStudent`
* `Student`, and
* `Semester`

The `Semester` table is, as of May 2025, the only table used by the Demographics team for the demographics chart. All other tables are used by the Team Formation team.

Updating the Semester table using the import functionality on the Demographics page updates every semester parsed from the spreadsheet.

(IN PROGRESS)