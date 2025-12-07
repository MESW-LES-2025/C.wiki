# Consilium Wiki Home Page 

Welcome to the **Consilium** project documentation.  
Here you'll find resources, guides, and architectural overviews for developers, designers, and stakeholders.

Production Link: https://consilium-web-prod-ea6s.onrender.com/

Staging Link: https://consilium-web-staging.onrender.com/

In order to login you can use these credentials to have access to an admin account:

 - email: professor@gmail.com
 - password: password

A client account:
 - email: professorCliente@gmail.com
 - password: password

A lawyer account:
 - email: professorAdvogado@gmail.com
 - password: password

---

## Overview

Consilium is an **AI-powered communication and case management platform** designed to simplify how lawyers and clients interact.  
It bridges gaps in understanding, provides transparency, and automates repetitive workflows in the legal process.

## Iteration 0 - Project Inception
### Iteration Objectives

* Align the [product vision](https://drive.google.com/file/d/1BiyKkj-8DyMMZrLYne5Hqxan-ISik0ex/view?usp=sharing) and initial scope; 
* Define tools, technologies, and development practices;
* Structure the initial backlog and define DoR (Definition of Ready) and DoD (Definition of Done);
* Start studying the layout and system architecture;

### Activities Performed

**Requirements Brainstorming**
* Collaborative sessions with the team to gather main User Stories and Functional/Non-Functional Requirements;
* Initial definition of personas (Administrator, Lawyer, Client).

### Selected Tools and Technologies
* Comparative study of tools that prioritize performance, scalability, and integration with modern AI components. Results follow:

Category | Tools / Technologies | Notes
-- | -- | --
Design & Prototyping | [Miro](https://miro.com/app/board/uXjVJ_TlSTU=/) (brainstorming and navigation flows) <br/> [Figma](https://www.figma.com/design/ikYWLMQOzDMMxYz5rcpeKb/LES?node-id=0-1&p=f&m=draw) (UI/UX prototypes) | Visual and collaborative alignment
Frontend | Angular 19<br/> TypeScript<br/> Vite<br/> Nginx | Modern and high-performance web development
Backend | ASP.NET Core 9.0.<br/> NET SDK 9.0<br/> C# | High performance and native REST API integration
Database & Storage | PostgreSQL 16<br/> Qdrant (for AI and vector embeddings) | Support for structured and semantic data
DevOps & Tools | Docker & Docker Compose<br/> Make<br/> Git | Continuous automation and versioning




### Key Definitions
* US (User Stories), AC (Acceptance Criteria) – defined for the first screens.
* DoR (Definition of Ready) – validated for both business and technical aspects.
* DoD (Definition of Done) – includes quality criteria, code review, unit testing, and continuous integration.


### Initial Prototypes
Early studies of layout and screen flow:
* Login and Authentication
* Clients (List, Create, View, Update, Delete)

*Prototypes available in the Figma repository* ([Figma](https://www.figma.com/design/ikYWLMQOzDMMxYz5rcpeKb/LES?node-id=0-1&p=f&m=draw))


## Iteration 1 – Client Management Module (Sprint 1)
### Iteration Objectives
* Implement the **Client Management** module.
* Develop the database and main UI screens (Clients).
* Validate the Scrum process under changing requirements.


### User Stories Developed
* List Clients
* Create New Client
* View Client Details
* Update Client Information
* Delete Client


### Activities Performed
* Created and structured the PostgreSQL database with defined entities and relationships. [DataBase](https://github.com/MESW-LES-2025/C/blob/main/documentation/DB_UML%20(Core).svg)
* Developed Clients screens (List, Create, View, Update, Delete).
* Established initial frontend-backend integration.
* Continuously adapted the backlog, applying Scrum principles to respond to changes.
* Reviewed and consolidated Figma prototypes.

*Design Repository:* [Figma](https://www.figma.com/design/ikYWLMQOzDMMxYz5rcpeKb/LES?node-id=0-1&p=f&m=draw) – Consilium UI/UX 


Deliverable | Description
-- | --
UI/UX Prototypes  | Designed in Figma
Functional Database  | PostgreSQL configured and integrated
API Endpoints  | Basic endpoints for Clients module
Home Page  | Fully functional page integrated with backend
Documentation  | Updated in Git repository



## Closing Iteration 1
### Sprint Review

Presentation of the product increment with implemented client management features.

### Review Deliverables:
* Demonstration of the developed functionalities: [Consilium Sprint 1 - Demo highlight video](https://drive.google.com/file/d/1-yMR_ZgUDDKbukrZNAOal3PM9redWI5Q/view?usp=sharing)

Feature | Description | Demo Highlights
-- | -- | --
List Clients | Paginated, searchable, and filterable list of clients. | Displayed sorting, search, and “New Client” navigation.
Create Client | Form with validation, unique checks, and cancel confirmation. | Live demo of form submission.
View Client Details | Read-only view with full client info and action buttons. | Showed navigation between details and edit modes.
Update Client | Editable pre-filled form with data validation and status toggle. | Demonstrated field updates and confirmation messages.
Delete Client | GDPR-compliant deletion logic with confirmation dialog. | Showed safe deletion process for eligible clients.


### Achieved results

All planned functionalities were successfully delivered and tested, ensuring consistent design, usability, and compliance across all client-related screens. The integration between frontend and backend was validated, confirming data synchronization and form validations. The Client Management Module is now fully operational and ready for extension in upcoming iterations (e.g., Lawyer and Case Management modules).


### Planned vs Developed comparison with Project Board (Kanban) screenshots.
[Project Board - End of Sprint 1](https://drive.google.com/file/d/1qzE5xPiF_eCk4hHCY3uJGjMhKZxizvpn/view?usp=sharing)

[Project Board - End of Sprint 1 (screenshot)](https://drive.google.com/file/d/1nCvtSC3uvamikGQJrQmFSf2k4KaAKJ76/view?usp=sharing)

Feature | Planned (Function) | Achieved (Buttons & Behavior) | Status | Checked
-- | -- | -- | -- | --
List Clients | Paginated, searchable, and filterable list with sort and status filter; “New Client” navigation. | Implemented list with pagination, filters, search (Name, NIF, Email), sorting, and buttons: Search, New Client, View Details. | Completed | ok
Create Client | Form with mandatory fields (Name, NIF, Email, Phone), unique validation, default “Active” status, cancel confirmation. | Fully functional creation form with buttons: Save, Cancel, validation messages, and unique checks for NIF/Email. | Completed | ok
View Client Details | Read-only view with complete client info and action buttons for navigation. | Implemented detail view with buttons: Edit Record, Delete Record, Back to List; all data displayed clearly. | Completed | ok
Update Client | Editable pre-filled form with unique checks, status change (Active/Inactive), and cancel option. | Implemented edit form with buttons: Save Changes, Cancel; validations and confirmation messages included. | Completed | ok
Delete Client | Permanent deletion (GDPR compliant), only if no active cases, confirmation before deletion. | Fully functional delete logic with button: Delete Record; includes confirmation popup and backend validation. | Completed | ok


## Sprint Retrospective
This ceremony captures key learnings, improvement opportunities, and proposed actions to strengthen team alignment and ensure steady progress toward the project’s objectives.

**Did Well**
* Incredible push with so little time!
* Website has almost no bugs and is well directed (good job guys)
* We made solid progress on the infrastructure aspects of the app, as well as on the core features planned for this sprint (Clients CRUD), thanks to an incredible late push in the last 4 days.
* UI components were well structured and matched the respective wireframes.
* The workflow with GitHub (branches, commits, and PRs) was organized and effective.
* The code was written intentionally, with attention to best practices and reusability for future development.
* Urgency sense;
* Tech knowledge;
* Fast impediment resolution.

**Do Differently**
* Lack of planning
* Business Logic has to he refined
* Only 3 people with commits…
* Improve priority definition to ensure a clearer and calmer development process.
* Allocate more time for testing during development.
* Document technical decisions more clearly to support future maintenance and improve component reusability (especially on the frontend).
* Increase communication during development to prevent integration and implementation issues.
* Better balance the workload across the team so that no member becomes overly overwhelmed.
* Follow the sprint plan;
* More engagement;
* Prioritize the homework;
* Avoid long argues to small issues;
* QA for all deliverables, including (and mainly) the product released at the end of the sprint;

**Puzzles**
* Lack of automated AC tests
* How we will handle the decision-making process, especially when some team members can’t be present in class when key decisions are made.
* Managing five different personalities and egos — each with their own opinions. We all believe our perspective is valid (at least initially), and constructive discussion is meant to expose these different points of view and help us reach alignment. However, that’s not always possible, so each of us needs to be willing to compromise when necessary.
* Refine the US during the sprint planning;
* Model the whole BD before the real usage;
* Wait Back-end finishes (or be advanced) to start front-end;
* Define main infrastructure subjects during the sprint;


## Iteration 2 – Lawyer Management Module (Sprint 2)
*Iteration Objectives*
* Implement the Lawyer Management module.
* Reuse and extend the architecture model applied in the Clients module.
* Improve testing coverage and technical documentation.


## Sprint Planning
*User Stories in Sprint Backlog*
ID | User Story | Estimation (Story Points) | Notes
-- | -- | -- | --
US09 | List Lawyers | 5 | Paginated list, search, and filters (Active/Inactive)
US10 | View Lawyer Details | 5 | Read-only detail page
US08 | Create a Lawyer | 5 | Registration form with validation and default “Active” status
US11 | Update a Lawyer | 5 | Update form with unique identifier validation
US12 | Delete a Lawyer | 5 | Deletion with active-case verification


## Planned Deliverables

Deliverable | Description
-- | --
Lawyer UI Screens  | List, View, Create, Update, Delete
Backend API Integration  | Lawyers Controller and endpoints
Testing  | Regression test (100%)
Documentation  | Updated API docs and data models


## Closing Iteration (Sprint 2) 
### Sprint Review

Presentation of the product increment with implemented lawyer management features and backend process preparation.


#### Review Deliverables:
* Demonstration of the developed functionalities: [Consilium Sprint 2 - Demo highlight video](https://drive.google.com/file/d/1g_W1gCv1AQWYFB_66fVizOJMRojQhVVP/view)

Feature | Description | Demo Highlights
-- | -- | --
List Lawyers | Paginating, searchable (Name, Prof. Reg., NIF) and filterable (Status) list, with sorting and link to details. | Emphasis on Search and Filtering: Implementation of free-text search (Name, Prof. Reg., NIF) and Status filter (Active, Inactive) using an explicit "Search" button.
Create a Lawyer | Creation form with mandatory fields, uniqueness validation (NIF, Prof. Reg., Email), default "Active" status, and cancel confirmation. | Emphasis on Uniqueness Validation: Demonstration of rejection upon submission if NIF, Prof. Reg., or Email are already registered. Testing of all mandatory fields.
View Lawyer Details | Read-only view of all professional and contact details (including Phone) and navigation/action buttons. | Emphasis on Immutability and Detail: Read-Only view of the record. Clear display of Status.
Update Lawyer | Editable pre-filled form with uniqueness validations, Status change (Active/Inactive), and critical validation for active case integrity. | Emphasis on critical Validation: Demonstration of rejection upon submission if NIF, Prof. Reg., or Email are already registered. Testing of all mandatory fields.
Delete a Lawyer | Inactivation (soft delete) via "Delete" button on the list/details, preceded by confirmation and critical validation for active cases. | Emphasis on Inactivation Validation: Demonstration of the "Delete" action (inactivation) on the Detail View, showing the confirmation modal.
Create a Process | Record creation with all mandatory fields (Title, Process N°, Client, Responsible Lawyer, etc.), uniqueness validation of Process N°, and active lifecycle initialization. | Data Modeling Only (Backend): Testing submission, expecting validation that all Mandatory Attributes and that the Process Number is unique.
Delete Process | Status change to 'Archived' or 'Suspended' (inactivation) via action buttons on the Detail View, with confirmation and no block due to case integrity. | Data Modeling Only (Backend): Demonstration of the "Archive Case" and "Suspend Case" buttons.



### Achieved results

Sprint 2 focused on fixing critical bugs, and advancing data modeling for the next major feature: Processes. The main challenge was scope management, resulting in the decision to simplify the Processes design architecture and postpone the implementation of complex functionalities (such as class actions). 

The Lawyer Management Module is now operational and ready for extension in upcoming iterations (e.g., Process Management modules). The backend progressed significantly with the Process CRUD and the adjustment of the data model to reflect the new requirements for Person (User ->Person) and contact data (PHONE/ADDRESS). 

At the end of the sprint, the group faced a GitHub Actions minute quota issue, resolved by the decision to make the repository public to ensure the continuity of continuous integration and continuous deployment (CI/CD).

[Suggested mockup (Figma)](https://drive.google.com/file/d/1Sh0sOJKwPUW64zh8ennRV5HcyLE0cES6/view?usp=sharing)

[Brainstorming and navigation flows](https://miro.com/app/board/uXjVJtpQvKA=/)


### Planned vs Developed comparison with Project Board (Kanban) screenshots

[Project Board - Start of Sprint 2](https://drive.google.com/file/d/1__lmf_GNUoX7OgVNns7hmNUnYgh254Dw/view?usp=sharing)

[Project Board - End of Sprint 2](https://drive.google.com/file/d/1jGWN8yyb7ruUMBiHUwdzHmbKgproY1fj/view?usp=sharing)

Feature | Planned (Function) | Achieved (Buttons & Behavior) | Status | Checked
-- | -- | -- | -- | --
List Lawyers | Paginated, searchable and filterable list (Name, Prof. Reg. Number, NIF, Email, Status); Search button; Sort by Name and Prof. Reg. Number; Status Filter; “View Details” link. | Implemented table with pagination; search bar with Search button; filters (Status); sorting; action button “View Details”. | Completed | ok
View Lawyer Details | Read-only view with full info (Name, NIF, Reg. Number, Contacts, Status); Action buttons for Edit & Back to List. | Detail page implemented with read-only fields; buttons: Edit Record, Back to List; clear display of status. | Completed | ok
Update Lawyer | Editable pre-filled form; mandatory field validation; uniqueness checks (Reg. Number, NIF, Email); status toggle; blocking logic if lawyer has active cases; cancel option. | Full form behavior implemented: Save, Cancel; validations; uniqueness checks; popup for active cases when attempting inactivation; navigates back on success. | Completed | ok
Delete / Inactivate Lawyer | Delete button in list and details; confirmation modal; block deletion if active cases exist; navigate to list after success. | Button “Delete” implemented in both screens; confirmation popup. | Completed | ok
Create Lawyer | Form with mandatory fields; uniqueness validation; default status = Active; cancel confirmation; redirect after create. | Fully functional form; validations; uniqueness checks; default Active; buttons: Save, Cancel (with confirmation). | Completed | ok
Create Process | Full process creation flow with mandatory fields; uniqueness of Process Number; active entity validation; lifecycle initialization; confirmation; cancel modal. | Only backend implemented: validations, uniqueness rules, lifecycle initialization. UI not yet available. | Backend Only |  (partial)
Delete Process (Archive / Suspend Case) | Actions visible in detail view; confirmation modal; status transitions (Archive/Suspend); always allowed; updateDate recorded; navigation to list. | Only backend implemented: status transitions, update logging, validation rules. No UI buttons yet. | Backend Only |  (partial)


## Sprint Retrospective
This ceremony captures key learnings, improvement opportunities, and proposed actions to strengthen team alignment and ensure steady progress toward the project’s objectives.

**Did well**
* All planned tasks were delivered and released
* Engagement of all team members
* Improvement of the usage of the sprint planning
* Usage of actions
* Usage of Milestones
* Test Cases To be used after all Acceptance Criteria, DoR e DoD are finished
* Tasks on Github board were better organized
* More frequent time estimates 

**Do differently**
* Improve communication related to critical actions and matters
* Branch cleanup after closed PRs and merges
* Priority definition (ex: unit tests > functional test, according to evaluation criteria)
* Doing "unnecessary things" while evaluation criteria is still not met
* Creation of meaningless unit tests
* Define % of coverage without align with all team members
* Don't follow the DB model neither the script built
* Reduce the asynchronous messages

**Puzzles**
* Workload balance
* Blurred role boundaries, with member continuously frequently working outside their core area (e.g.,frontend focused members ending up doing backend tasks, unit tests and other things)
* Documentation of changes, actions taken, decisions, code structure, etc...
* Assign tasks that another person is working on
* Don't use the correct labels
* Only one DB, and this leads to serious problems, as Production/Staging can and should not be affected by developments in local environment
* Few time to planning session




## Closing Iteration (Sprint 3) 
### Sprint Review

Presentation of the product increment with full implementation of Process Management features in the frontend and backend, including roles and permission structuring for Clients, Lawyers, and System Administrator users.


#### Review Deliverables:
* Demonstration of the developed functionalities: [Consilium Sprint 3 - Demo highlight video](https:)

Feature | Description | Demo Highlights
-- | -- | --
List a Process (Frontend) | Paginated list with search (Process Title, Process Number), filters (Status, Responsible Lawyer) and sorting options, with link to view details. | Emphasis on Search + Filters: Demonstration of list update using free-text search and dropdown filters. Sorting applied to Process Number and Creation Date.
Create a Process (Frontend) | Creation form with all mandatory attributes: Title, Process Number, Client, Responsible Lawyer, Lifecycle Status (default = Active). Validation for uniqueness of Process Number and mandatory inputs. | Emphasis on Validation Behavior: Validation error shown when Process Number is duplicated. Confirmation on Save and return to list after success.
View Process Details (Frontend) | Read-only view displaying all business data fields, including Status, assigned Lawyer, Client, Description, and creation dates. Action buttons available. | Emphasis on Completeness: Demonstration of all fields read-only and contextual display of Status (Active / Archived / Suspended).
Update Process (Frontend) | Editable form with changeable responsible lawyer, title, description and lifecycle status. Critical validations: block invalid relationships and require mandatory fields. | Emphasis on integrity: Fields pre-loaded, validation triggered on loss of mandatory data, lifecycle transitions (“Suspend” / “Archive”).
Delete a Process (Frontend) | Inactivation of a process through Archive/Suspend actions. Confirmation modal always required, followed by change of status and redirection to list. | Emphasis on controlled deletion: Show append-record strategy (soft delete), confirm popup, and immediate visual update showing new status.
Roles for each user (Client, Lawyer and System Administrator) | Role-based visibility rules implemented across the module. Example: Clients cannot update or delete processes; Lawyers only update processes assigned to them; Administrator sees all actions. | Emphasis on Access Control: Demonstration of dynamic button and navigation availability per logged-in role.


### Achieved results
Sprint 3 delivered the completion of the Process Management module with a fully functional frontend integrated with existing backend logic. All operations involving creation, listing, updating, viewing, and deletion (soft) are available and compliant with validations implemented in earlier backend increments.

Another highlight was the implementation of role-based access control, which structured the system into three categories: Client, Lawyer, and System Administrator. Rules were enforced visually in the frontend (button visibility, navigation access) and logically in the backend (validation and persistence restrictions).


[Suggested mockup (Figma)](https://drive.google.com/file/d/1Sh0sOJKwPUW64zh8ennRV5HcyLE0cES6/view?usp=sharing)


### Planned vs Developed comparison with Project Board (Kanban) screenshots

[Project Board - Start of Sprint 3](https://drive.google.com/file/d/1__lmf_GNUoX7OgVNns7hmNUnYgh254Dw/view?usp=sharing)

[Project Board - End of Sprint 3](https://drive.google.com/file/d/1jGWN8yyb7ruUMBiHUwdzHmbKgproY1fj/view?usp=sharing)


Feature | Planned (Function) | Achieved (Buttons & Behavior) | Status | Checked
-- | -- | -- | -- | --
List Processes | Filterable/searchable list (Process Nº, Title, Client, Lawyer, Status); sorting; navigation to details. | Fully implemented: pagination, search, filtering, sorting and action button for details. | Completed | ok
View Process Details | Full read-only information, with lifecycle history and responsible lawyer. | Implemented with full dataset display + actions based on user role. | Completed | ok
Create Process | Unique Process Number validation; mandatory fields; status initialization; link back to list. | Implemented fully with UI + backend validations + return navigation. | Completed | ok
Update Process | Editable with field pre-fill; lifecycle status transitions; validations; cancel confirmation. | Implemented fully with validation errors and lifecycle transitions. | Completed | ok
Delete/Inactivate Process | Suspend/Archive via confirmation popup; always allowed; UI update after submission. | Fully implemented soft deletion model and changes reflected on list in real-time. | Completed | ok
Roles and permission control | Visibility rules and logical enforcement (Client vs Lawyer vs Admin). | Role-based display, backend restrictions, unauthorized calls blocked. | Completed | ok



## Sprint Retrospective
This ceremony captures key learnings, improvement opportunities, and proposed actions to strengthen team alignment and ensure steady progress toward the project’s objectives.

**Did well**
* Endpoint protection and route blocking was finally implemented, which is a crucial part of the project
* Increase the engagement in the planning session
* Improvement of the usage of the sprint planning
* Usage of Milestones
* A second db branch was created, resulting in a clear separation between production and development DBs
* Tasks on Github board were better organised
* More frequent time estimates 
* Clearly distribution of the tasks
        * Process feature is almost finished, only needs a few adjustments and fixes, which represents a major improvement in the MVP
        * Tasks based on the group alignment and focused at tech debits


**Do differently**
* Improve communication related to critical actions and matters
* Branch cleanup after closed PRs and merges
* Doing "unnecessary things" while evaluation criteria is still not met
* Reduce the asynchronous messages
* Lack of unit tests (unit test task was not delivered), which resulted in a decrease in coverage
* Less WhatsApp messages, more online meeting to get status, and define next steps

**Puzzles**
* Workload balance
* Documentation of changes, actions taken, decisions, code structure, etc...
* Critical changes made to Prod DB, instead of Dev DB (if needed, should be the opposite, as production is the final version delivered and presentable to final user)	
* Still no audit logs
* Lack of commitment and tenacity of some members
* Do not follow the DB Model
* Ignore the SQL script sent to create DB objects
* Poor communication blocked some tasks
* The cancellation and subsequent delay of the inbound trip of one of the team members compromised the execution of the previously scheduled activities
* Unproductive discussions

