A README.md file at the top level containing the following:

 Conceptual overview - what is the project intended to accomplish?
Include a broad description of the different types of users/roles and what they do.
 Functional requirements (broken down by page) - what are the discrete operations the app needs to be capable of?
 Third party integrations and what they do in this project - HubSpot, Stripe, Auth0, etc.
 Tech Stack
Include frontend framework (React, Vue, Svelte, etc.)
Include backend framework (Express.js, etc.)
If you use a meta framework, where the frontend and backend are combined, then you do not need to differentiate between frontend and backend (Next, Nuxt, Sveltekit, etc.)
Database (PostgreSQL, MySQL, MongoDB, etc.)
Other important packages (UI plugins, database connectors like prisma)
Other tools used/needed (such as Postman)
 Deployment notes (if project is currently or in the process of being deployed) - is the partner running the application on their own servers or are they using something like AWS or Azure?
 Migration scripts - do we need to import any data from an existing system that the partner is using?
 Instructions for setting up the development environment!!! Assume that the needed software is already installed (Node.js, Docker, etc.).
How do you start your project?
How do you initialize the database?
How do you set up authentication?
Etc.
Optional Additional Documentation
In the repo's GitHub wiki, include the following:

 List of user workflows (each different type of user)
 Each workflow should have a corresponding wiki page, linked in the list, that either contains the workflow information or a TODO.
 Each workflow should list the pages involved
 List of user roles and what each role is able to do
 Every third party integration should have its own page describing what parts of that service are used, how, and why
These should be high level - you should not be explaining every line of code.