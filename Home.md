# Consilium Wiki Home Page 

Welcome to the **Consilium** project documentation.  
Here you'll find resources, guides, and architectural overviews for developers, designers, and stakeholders.

---

## Overview

Consilium is an **AI-powered communication and case management platform** designed to simplify how lawyers and clients interact.  
It bridges gaps in understanding, provides transparency, and automates repetitive workflows in the legal process.

## Iteration 0 - Project Inception
> Iteration Objectives

* Align the product vision and initial scope;
* Define tools, technologies, and development practices;
* Structure the initial backlog and define DoR (Definition of Ready) and DoD (Definition of Done);
* Start studying the layout and system architecture;

> Activities Performed

**Requirements Brainstorming**
* Collaborative sessions with the team to gather main User Stories and Functional/Non-Functional Requirements;
* Initial definition of personas (Administrator, Lawyer, Client).

**Tech Surveys**
* Comparative study of tools prioritizing performance, scalability, and integration with modern AI components.

> Selected Tools and Technologies

Category | Tools / Technologies | Notes
-- | -- | --
Design & Prototyping | [Miro](https://miro.com/app/board/uXjVJ_TlSTU=/) (brainstorming and navigation flows) <br/> [Figma](https://www.figma.com/design/ikYWLMQOzDMMxYz5rcpeKb/LES?node-id=0-1&p=f&m=draw) (UI/UX prototypes) | Visual and collaborative alignment
Frontend | Angular 19<br/> TypeScript<br/> Vite<br/> Nginx | Modern and high-performance web development
Backend | ASP.NET Core 9.0.<br/> NET SDK 9.0<br/> C# | High performance and native REST API integration
Database & Storage | PostgreSQL 16<br/> Qdrant (for AI and vector embeddings) | Support for structured and semantic data
DevOps & Tools | Docker & Docker Compose<br/> Make<br/> Git | Continuous automation and versioning




> Key Definitions
* US (User Stories), AC (Acceptance Criteria) – defined for the first screens.
* DoR (Definition of Ready) – validated for both business and technical aspects.
* DoD (Definition of Done) – includes quality criteria, code review, unit testing, and continuous integration.


> Initial Prototypes
Early studies of layout and screen flow:
* Login and Authentication
* Home
* Clients (List, Create, View, Update, Delete)

*Prototypes available in the Figma repository* ([Figma](https://www.figma.com/design/ikYWLMQOzDMMxYz5rcpeKb/LES?node-id=0-1&p=f&m=draw))


## Iteration 1 – Client Management Module (Sprint 1)
> Iteration Objectives
* Implement the Client Management module.
* Develop the database and main UI screens (Clients).
* Validate the Scrum process under changing requirements.


> User Stories Developed
* List Clients
* Create New Client
* View Client Details
* Update Client Information
* Delete Client


> Activities Performed
* Created and structured the PostgreSQL database with defined entities and relationships.

<a href="https://github.com/MESW-LES-2025/C/blob/main/documentation/DB_UML%20(Core).svg" target="_blank">
    <img src="https://github.com/MESW-LES-2025/C/blob/main/documentation/DB_UML%20(Core).svg" alt="drawing" width="200"/>
</a>

* Developed the Home and Clients screens (List, Create, View, Update, Delete).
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
**Sprint Review**
Presentation of the product increment with implemented client management features.


*Review Deliverables:*
* Demonstration the developed functionalities.

ADD VIDEO:

* Text summary of the achieved results.


* “Planned vs Developed” comparison with Project Board (Kanban) screenshots. (burndown chart?)


## Sprint Retrospective
*Did Well*

* Effective collaboration between frontend and backend teams.
* Clear communication and fast impediment resolution.

*Do Differently*

* 

*Puzzles*


## Iteration 2 – Lawyer Management Module (Sprint 2)
*Iteration Objectives*

* Implement the Lawyer Management module.
* Reuse and extend the architecture model applied in the Clients module.
* Improve testing coverage and technical documentation.


## Sprint Planning
*User Stories in Sprint Backlog*
ID | User Story | Estimation (Story Points) | Notes
-- | -- | -- | --
US01 | List Lawyers | 5 | Paginated list, search, and filters (Active/Inactive)
US02 | View Lawyer Details | 5 | Read-only detail page
US03 | Create a Lawyer | 5 | Registration form with validation and default “Active” status
US04 | Update a Lawyer | 5 | Update form with unique identifier validation
US05 | Delete a Lawyer | 5 | Deletion with active-case verification


## Planned Deliverables

Deliverable | Description
-- | --
Lawyer UI Screens  | List, View, Create, Update, Delete
Backend API Integration  | Lawyers Controller and endpoints
Testing  | Regression test
Documentation  | Updated API docs and data models


