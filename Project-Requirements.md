# General Requirements

1. For this program, projects should be their own entities in the database, with associated descriptions and links to external resources such as the Github repository, etc. Projects need a status too, something like 'in progress', 'delivered', etc. Including specifiers such as seniority requirements, major requirements, etc in this database table is likely too 
2. Generated teams must be associated with a semester. Conceptually, this may be represented as 'create new semester roster', where the semester must be specified (year, spring/summer/fall) 
3. With projects living in the database, we can select which projects need teams for the current roster we are making via a dropdown select
4. After teams have been generated, we can save the roster to the database - likely a join table between students table and projects table, where the join table is labeled with semester information such as project ID, student ID, year, and spring/fall/summer
5. We will integrate other automations like auto-assigning teams to Discord channels/Github repositories, generating PDFs of completed teams, and more. 
6. When loading students from an uploaded CSV, we will check which students are returning and already have entries in the database, that way we can reuse their data. We will do this by sifting through their NetID and emails.
