### **Quick Access**
* [**What Is EPICS?**](https://github.com/UTDallasEPICS/Teambuilder/wiki/F24-GitHub-Discord-Plan#what-is-epics)
* [**The Problem**](https://github.com/UTDallasEPICS/Teambuilder/wiki/F24-GitHub-Discord-Plan#the-problem)
* [**Planned Development**](https://github.com/UTDallasEPICS/Teambuilder/wiki/F24-GitHub-Discord-Plan#planned-development)
* [**Timeline**](https://github.com/UTDallasEPICS/Teambuilder/wiki/F24-GitHub-Discord-Plan#current-timeline)
* [**Future Development**](https://github.com/UTDallasEPICS/Teambuilder/wiki/F24-GitHub-Discord-Plan#future-development)
* [**Project Management**](https://github.com/UTDallasEPICS/Teambuilder/wiki/F24-GitHub-Discord-Plan#project-management)
* [**Project Partner**](https://github.com/UTDallasEPICS/Teambuilder/wiki/F24-GitHub-Discord-Plan#project-partner)
* [**Roles & Responsibilities**](https://github.com/UTDallasEPICS/Teambuilder/wiki/F24-GitHub-Discord-Plan#roles--responsibilities)
* [**Acceptance Criteria**](https://github.com/UTDallasEPICS/Teambuilder/wiki/F24-GitHub-Discord-Plan#acceptance-criteria)



## What Is EPICS?

UTDesign®'s [EPICS course](https://epics.utdallas.edu/) is a service-learning program that allows students to work on real problems while addressing the needs within the local or global community. Through this program, non-profit organizations partner with a team of UT Dallas students to receive the technical expertise they need to solve a problem that greatly benefits the community. 



## The Problem

Currently the process of adding the students to EPICS GitHub and Discord is time consuming, as everything is done manually. Which means that it takes a long, precious time to send all the invites to students and is also vulnerable to human error. The goal of our project is to reduce manual labor done by administration to assign students to their corresponding GitHub repository and Discord channel/group. This will improve the efficiency of EPICS management process.

Semester goals of the project are to use the data given from the TeamBuilder app and create an automated system that will send invites to current users for GitHub and Discord to free up the time for administration. 



## Planned Development

The requirements of the project are to reduce the labor of manually processing all of the users to be added to the Discord channel and GitHub Repository. The current semesters plan is to automate the process of adding students to the GitHub and Discord by sending invites to each user's account after they are assigned to their respective teams in the TeamBuilder app. The explicit deliverables to be completed by the end of the semester are to set up the API connection from the TeamBuilder database that contains the user information to the EPICS discord and GitHub and process that data to automatically remove and assign roles to the corresponding semester and class.

### Planned Tasks:

#### API Integration:
> Establish API connections between the Teambuilder app and both GitHub and Discord platforms. This includes retrieving student data from the Teambuilder database and using this data to send invitations automatically.


#### Role Assignment: 
> Implement logic to assign or remove roles in GitHub repositories and Discord channels based on students' semester, course, and team data.

#### Database Schema Design:
> If needed (and we will need it) add, redesign, or change a database schema. So that DB can store required information. This information can be such a student ID/NetID, team id, and their GitHub username and so on. 

#### Error Handling System:
> Begin implementing basic error detection to notify administrators of any issues during the invitation process. This initial version will focus on detecting failed API calls or incomplete team assignments.

#### Prototype Invitation Tracking:
> Develop a basic prototype for tracking whether students have accepted GitHub or Discord invitations.


## Current Timeline

| Goal | Details | Week |
| --- | --- | --- |
| Initial Research | Review JavaScript and discord.js documentation. Research Discord bot code structures. | 1-3 |
| Create Basic Bot | Basic implementation of bot, setting up log-on process and implementation into a Discord server. | 3-5 |
| Build Advanced Bot | Implement handler functions, modularity, & error handling. | 5-7 |
| Build API Functions() | Build a relational data structure for students & groups as well as the population functions for dataset. | 7-11 |
| Integrate SCIPE Into Live System | Test New Functions And API Calls From TB API To SCIPE | 9-13 |
| Quality Assurance/Bug Fixing | Quality Assurance Testing, Error Handling, Edge Case Testing, Bug Fixing.  | 13-17 |


## Future Development

By the end of the semester, we intend to deliver a conceptual design and a working prototype of the both automated systems, focusing on the API integrations with the TeamBuilder web application and basic error handling features. For future semesters, teams should focus on enhancing the system’s robustness, adding more user capabilities, and more advanced error handling and possibly error correction. The long term development goals of the project would be to maintain technical support for both the GitHub automation and SCIPE. As projects become archived and new projects added, functionality should remain fully intact. Extra consideration should be given to ensuring compatibility with Discord as the size of EPICS grows, numbers of active projects increase, and number of unique roles in Discord increase in the near future. Purging roles or hosting own version of Discord may be necessary to meet 250 roles constraint. Promote continuity, longitudinal memory, transfer of skills and domain knowledge through communication between old and new members.  

### Current Long-Term Development Goals:  

#### Automated Student Assignments:  
> Develop a fully automated system that, once students are assigned teams in the Teambuilder app, immediately adds them to the appropriate GitHub repositories and Discord channels without manual intervention.  
 
#### Detect Teams Changes:  
> Ensure that any changes to teams made in the TeamBuilder app automatically update in both GitHub and Discord. Keep both platforms in sync with the current team structure.  

#### Error Detection and Notification System:   
> Create a system that detects and handles errors in the assignment process (e.g., failed API calls) and sends notifications to administrators to resolve issues.  

#### Detect Student Error:   
> If invitation to GitHub or Discord was send to all students, but the number of people in the GitHub or Discord doesn’t match to number of people in the team, send email to administrators and team members that some of them didn’t accept the invites.   

#### Long-Term Data Storage and Analytics:   
> Implement a system to store team and student data long-term, allowing for historical analysis of project team structures, participation, and outcomes for improving future course management.   



## Project Management:

#### To ensure effective communication and collaboration, the team will use the following tools:  

• **Discord**: One of the primary platforms for real-time communication, including check-ins and team discussions.  
• **Messages**: One of the primary platforms for real-time communication regarding team meeting locations and miscellaneous topics.  

#### Regular meetings will be taking place during the lab section and before/after the Tuesday class. This will be done to ensure that the project remains on track and to address any issues:  

• During the meeting we will provide updates on progress and receive feedback on deliverables.  

#### Task/Issues will be given first though Edusourced app and then moved to GitHub repository where they will be assigned.  



## Project Partner:

The project partner and technical advisor (Taz) will get all the updates during the lab section. However, if an issue/update is critical it will be emailed to project partner to the email specified on the first page. We can also ask the Project partner to meet virtually or in person to discuss further details or concerns we currently have.

### What will be project partner be updated on:

#### Project Status Overview:
- Brief summary of completed tasks and milestones achieved since the last meeting.
- Highlight any new developments or decisions made by the team.

#### Challenges and Blockers:
- Discuss any obstacles or technical issues that the team is currently facing.
- Request help from the project partner on resolving critical issues if needed.

#### Feedback Request:
- Present any features, designs, or decisions that require feedback from the project partner.
- Clarify any ambiguous requirements or updates based on the partner’s input.

#### Next Steps:
- Outline the team’s plan for the upcoming weeks, focusing on key tasks and deliverables.
- Ensure that the project partner is aware of the timeline and what to expect in the next update.

#### Questions and Clarifications:
- Open the floor to the project partner for any additional input, suggestions, or concerns.



## Roles & Responsibilities

#### Stepan Antonyuk, Project Leader:

> As the Project Leader, Stepan manages the project's overall progress. Ensuring tasks are completed on time and meet the project's goals. Stepan oversees technical decisions, particularly the API integration between the Teambuilder app, Discord, and GitHub. He coordinates team communication, facilitates meetings, and ensures that best practices are followed. Like coding standards and documentation. He makes sure the team stays on track with the project’s requirements. Stepan is always available to help with any problem if a teammate needs help (Best source of communication to connect is Discord)

#### Alex Quigley, Discord Bot Developer:

> As the Lead Bot Developer, Alex will manage SCIPE's overall progress and development timeline. Ensuring stable code development and overseeing proper documentation of development through out the semester. Alex will coordinate team member's contributions to SCIPE's codebase through out the project's development through the GitHub repository. Maintaining strict version control to ensure stable deployment of the bot. Alex is in charge of updating Stephan and Taz on the current progress of SCIPE at weekly team meetings as well as notifying the team of any issues that come up in the development process. 

#### Santosh Anaparti, Communication Lead 1:

> Team member Santosh will be communicating with the project partner to obtain and send details about the
project current progress and timeline and receive feedback on our project's current progress to make sure we
are meeting the deadlines set and if we can improve on any aspect. 

#### Bao Nguyen, Communication Lead 2:

> In addition to collaborating with Santosh to facilitate communication between the team and mentor, Bao will be
responsible for integrating Teambuilder with its GitHub functionality. This includes, but is not limited to, adding
new team members and mentor to existing repositories with contribute access and removing old team
members’ access. Integration between Teambuilder and GitHub will be done through GitHub’s REST API. 

#### Nandan Pabolu & Jason Shetty, Document Managers:

As a Document Managers, Nandan and Jason will be in charge of: 
* **Document Organization:** - _Maintain and organize physical and digital documents for easy access._
* **Document Control:** - _Manage document versions, ensuring only the latest are used._
* **Compliance Assurance:** - _Ensure all documents meet company and legal standards._
* **Access Management:** - _Control who can view or edit documents to protect sensitive information._
* **Interdepartmental Collaboration:** - _Work with various teams to gather and update necessary documentation._
* **Training Staff:** - _Educate employees on document management systems and procedures._
* **Record Maintenance:** - _Keep logs of document creation, revisions, and approvals._
* **Process Improvement:** - _Identify and implement better document management practices._
* **Audit Preparation:** - _Prepare and provide necessary documents for audits._
* **Archiving and Disposal:** - _Oversee proper storage of important documents and disposal of obsolete ones._



## Acceptance Criteria

#### Criteria by which project will be defined as successful (for the duration of the current semester):  

_Questions or metrics on which the project is judged to determine a result and decision. These must be quantifiable outcomes that are specific enough that the project partner, faculty, and team have the same understanding._

* Team members’ data stored in the teambuilder app database is connected to the EPICS GitHub/Discord through an API
* Users are added/removed to a teambuilder team are also added/removed from the EPICS Discord with the specific roles based on the type of team.
* Users are added/removed to a teambuilder team are also added/removed to the teams GitHub repository.