# Additional Documentation

## List of user workflows:

* [Data Visualization](https://github.com/UTDallasEPICS/Teambuilder/wiki/S25-Data-Visualization)

* [Data Import](https://github.com/UTDallasEPICS/Teambuilder/wiki/S25-Data-Import)

Each workflow should have a corresponding wiki page, linked in the list, that either contains the workflow information or a TODO.
Each workflow should list the pages involved

## User roles and what each is able to do:

*EPICS Team member*

* A member of the internal EPICS staff. Concerned with tracking EPICS' demographic statistics and how they change over time.

## Third-Party Integrations

* The Demographics page makes use of a single table in the overall Teambuilder database. It does this using [Prisma](https://www.prisma.io/docs), which simplifies database functionality and acts as an interface between JavaScript and the database. However, this only tentatively counts as a third-party integration, so no additional page is necessary.