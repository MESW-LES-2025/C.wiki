# Product Vision

## Objective

Simplify communication between lawyers and clients while making legal processes easier to understand.

---

## Target Group

- Office lawyers and midsize law firms  
- Citizens who struggle to follow their legal processes  
- Professionals seeking digital transformation and workflow automation  


## Needs

- Clients often struggle to understand legal vocabulary and follow the progress of their cases  
- Lawyers spend too much time explaining basic concepts to clients  
- Citizens feel disconnected from their legal processes and lack transparency about updates  
- Traditional case management systems fail to connect the lawyer–client relationship effectively  


## Product

- Centralizes client processes and document management in one secure system  
- Enables trusted communication between clients and lawyers  
- Uses digital transformation to decrease administrative workload  
- Provides quick access and a customized schedule for meetings between lawyers and clients  
- Uses AI to clarify doubts and improve understanding  


## Business Goals

- Establish the company as an innovative, high-tech legal platform  
- Position the brand as a trusted partner for digital transformation in the legal sector  
- Differentiate from competitors through AI-powered assistance and user-centric design  

# Technology Surveys

The selection of the core technology stack—including frontend, backend, database, and DevOps components—was driven by a strategy focused on **maximizing development efficiency**, ensuring **long-term maintainability**, and leveraging **established, high-performance industry standards**.

## Core Technology Selection Rationale

### Backend Development: C# with ASP.NET Core

ASP.NET Core (Microsoft Docs 2024) utilizing the C# language was selected as the foundational backend framework.

| Rationale Category | Justification for C# / ASP.NET Core |
| :--- | :--- |
| **Performance** | Known for its **high-performance benchmarks**, crucial for handling real-time API requests and ensuring system responsiveness under load. |
| **Architectural Suitability** | C# is a **strongly-typed, object-oriented** language, which inherently facilitates the rigorous application of **design patterns** (e.g., Repository, Dependency Injection) and promotes code maintainability and testability. |
| **Team Expertise** | The team's pre-existing proficiency with C# significantly reduces the learning curve, allowing for **rapid development and immediate productivity**, mitigating project risk. |
| **Enterprise Standards** | ASP.NET Core provides a robust, fully-featured environment with native support for security, configuration management, and modern API development. |

### Frontend Development: Angular

Angular was chosen as the frontend framework to construct the Single Page Application (SPA).

| Rationale Category | Justification for Angular |
| :--- | :--- |
| **Structure and Scalability** | Angular's **opinionated, module-based architecture** and reliance on TypeScript provide an "out-of-the-box" structure that is ideal for large, enterprise-scale applications, ensuring consistency across a multi-developer team. |
| **TypeScript Integration** | Strong integration with **TypeScript** provides compile-time error checking and improved code navigation, enhancing debugging and reducing runtime errors. |
| **Component Model** | Facilitates the creation of reusable UI components, speeding up development and maintaining a consistent user experience. |
| **Team Expertise** | Existing team familiarity with the Angular framework and its design philosophy ensures a quick ramp-up and efficient feature implementation. |

## Data Management

### Primary Relational Database: PostgreSQL

PostgreSQL was chosen as the primary database for the core transactional data.

| Rationale Category | Justification for PostgreSQL |
| :--- | :--- |
| **Data Integrity (ACID)** | Offers industry-leading compliance with **ACID properties (Atomicity, Consistency, Isolation, Durability)**, which is non-negotiable for ensuring reliable transactional operations and data integrity. |
| **Feature Set** | Provides advanced features such as JSONB, support for complex indexing, and high concurrency without compromising data quality. |
| **Open Source & Reliability** | As a mature, open-source relational database, it offers proven reliability and a vast community, mitigating vendor lock-in and licensing costs. |

### Specialized Vector Database: Qdrant

Qdrant was selected specifically to support advanced **Retrieval-Augmented Generation (RAG)** features within the application.

| Rationale Category | Justification for Qdrant |
| :--- | :--- |
| **Vector Search Efficiency** | Designed explicitly for high-performance **vector similarity search**, enabling fast and accurate semantic queries crucial for any RAG system. |
| **Specialized Functionality** | Addresses a need that conventional relational databases (like PostgreSQL) cannot perform efficiently, allowing for complex data structures and metadata filtering alongside vector lookups. |
| **Scalability for RAG** | Offers high throughput and horizontal scalability necessary to manage a growing corpus of vector data for the AI component. |

---

## Deployment and Operations (DevOps)

### Containerization: Docker

Docker was selected to ensure environmental consistency and simplify the entire DevOps pipeline.

| Rationale Category | Justification for Docker |
| :--- | :--- |
| **Environment Parity** | Guarantees that the backend (C#) and specialized services (Qdrant) run in identical environments across development, testing, and production, eliminating deployment inconsistencies. |
| **Portability and Isolation** | Packages the application and all its dependencies into portable, isolated containers, simplifying deployment to any modern cloud provider or hosting solution. |
| **Microservices Readiness** | Establishes the foundation for a future microservices architecture by defining discrete, runnable service units. |

# Architecture

This section holds the information related to the architecture of the website

## Domain model

[Domain Model](https://github.com/MESW-LES-2025/C/blob/main/documentation/Domain_Model.svg)

## Database UML (WIP)

[Database UML](https://github.com/MESW-LES-2025/C/blob/main/documentation/DB_UML.svg)
