# Project Glossary



## 1. Introduction



This glossary defines the important business, product, technical, and architectural terms used throughout the Conceptra Labs Turf Tournament Management System (TTMS) documentation.



Its purpose is to maintain consistent terminology across requirements, architecture, database design, API development, testing, and deployment.



## 2. Business and Tournament Terminology



| Term | Definition |

|---|---|

| Turf | A sports playing facility used to conduct matches and tournaments. |

| Tournament | An organised sports competition involving multiple participating teams. |

| Organisation | An independent sports business, club, academy, or entity using the platform. |

| Tournament Organiser | A user responsible for creating and managing tournaments. |

| Team | A group of players registered to participate in a tournament. |

| Team Manager | A user responsible for managing team information and squad registration. |

| Squad | The collection of players registered under a team. |

| Player | An individual registered as a member of a team. |

| Referee | An authorised official responsible for overseeing match activities. |

| Scorekeeper | An authorised user responsible for recording match scores and events. |

| Public Viewer | A visitor who accesses publicly available tournament information. |

| Fixture | A scheduled match or competition pairing between participating teams. |

| Match | An individual sporting contest between participating teams. |

| Match Result | The recorded outcome of a completed match. |

| Standings | The ranking of teams within a tournament based on competition rules. |

| Points Table | A structured table showing team performance and accumulated points. |

| Walkover | A match outcome awarded according to tournament rules when a team cannot participate as required. |

| Knockout | A tournament format in which teams are eliminated after losing according to the competition rules. |

| League Format | A format in which teams compete across scheduled matches and are ranked using defined rules. |

| Group Stage | A tournament phase in which teams are divided into groups and compete within those groups. |

| Pitch Allocation | Assignment of a particular playing pitch to a scheduled match. |

| Venue | The physical location where tournament matches take place. |



## 3. SaaS and Multi-Tenancy Terminology



| Term | Definition |

|---|---|

| SaaS | Software as a Service, a model in which software is provided to customers over the internet. |

| Multi-Tenancy | An architecture in which multiple independent customers share a software platform while their data and access remain isolated. |

| Tenant | An individual customer environment represented within the SaaS platform. |

| Tenant ID | A unique identifier used to associate data and resources with a tenant. |

| Tenant Isolation | Security controls that prevent unauthorised access between different tenants. |

| Tenant Provisioning | The process of creating and configuring a tenant within the platform. |

| Tenant Lifecycle | The stages through which a tenant progresses, such as creation, activation, suspension, and deactivation. |

| Organisation Admin | A proposed role responsible for managing users and settings within an organisation. |

| Platform Admin | A user responsible for administration of the overall SaaS platform. |

| Subscription | A commercial agreement that provides access to platform services for a defined period or billing arrangement. |

| Subscription Plan | A defined collection of services, limits, and capabilities offered to a customer. |

| Feature Entitlement | A rule determining whether a tenant can access a particular platform capability. |

| Tenant Data | Information associated with a particular tenant. |

| Cross-Tenant Access | Access to resources belonging to a different tenant. Such access must be prevented unless explicitly authorised by platform design. |



## 4. Authentication and Security Terminology



| Term | Definition |

|---|---|

| Authentication | The process of verifying the identity of a user or system. |

| Authorization | The process of determining what an authenticated user is allowed to access or perform. |

| Role-Based Access Control (RBAC) | An access control model in which permissions are assigned through user roles. |

| Permission | An explicitly defined ability to perform an operation or access a resource. |

| Access Token | A credential used to authenticate requests to protected APIs. |

| Refresh Token | A credential used to obtain a renewed access token under the configured authentication policy. |

| Password Hashing | The process of securely transforming a password into a stored hash using an appropriate password-hashing algorithm. |

| HTTPS | HTTP communication protected by Transport Layer Security (TLS). |

| Audit Log | A record of important system or user actions for accountability and investigation. |

| Data Privacy | The protection and appropriate handling of personal and sensitive information. |

| Least Privilege | A security principle that grants users only the minimum access necessary to perform their responsibilities. |



## 5. Software Architecture Terminology



| Term | Definition |

|---|---|

| Frontend | The user-facing part of an application. |

| Backend | The server-side application responsible for business logic, validation, authorization, and data processing. |

| API | Application Programming Interface, a defined mechanism through which software components communicate. |

| REST API | An API architecture that uses HTTP methods and resource-oriented endpoints. |

| Database | An organised system for storing and retrieving application information. |

| Relational Database | A database that stores structured information using related tables. |

| PostgreSQL | The proposed relational database management system for this project. |

| FastAPI | The proposed Python framework for backend API development. |

| React | The proposed JavaScript library for building the web frontend. |

| SQLAlchemy | A Python toolkit and ORM used for database interaction. |

| Alembic | A database migration tool commonly used with SQLAlchemy. |

| ORM | Object-Relational Mapping, a technique for interacting with relational database records through programming objects. |

| Database Migration | A controlled change to the database structure or schema. |

| OpenAPI | A standard specification for describing HTTP APIs. |

| Object Storage | A storage approach used for files and media rather than relational records. |

| Background Job | A task processed outside the immediate user request-response cycle. |

| Scalability | The ability of a system to handle increased workloads and usage. |

| Availability | The ability of a system to remain accessible and operational when required. |

| Resilience | The ability of a system to withstand failures and recover from them. |



## 6. Development and Quality Assurance Terminology



| Term | Definition |

|---|---|

| Git | A distributed version control system used to track source-code changes. |

| GitHub | A platform for hosting Git repositories and collaborating on software projects. |

| Repository | A project location containing source code, documentation, and version history. |

| Branch | An independent line of development within a Git repository. |

| Commit | A recorded change in a Git repository. |

| Pull Request | A proposal to review and merge changes from one branch into another. |

| Unit Testing | Testing individual functions, methods, or components in isolation. |

| Integration Testing | Testing interactions between multiple software components. |

| End-to-End Testing | Testing complete user workflows across the application. |

| Regression Testing | Testing existing functionality after changes to ensure that previously working behaviour remains correct. |

| Load Testing | Testing system performance under a defined workload. |

| Acceptance Criteria | Conditions that must be satisfied for a requirement or feature to be accepted. |

| CI/CD | Continuous Integration and Continuous Delivery or Deployment practices used to automate software workflows. |

| Deployment | The process of making an application available in a target environment. |

| Rollback | Reverting a deployment or change to a previous stable state. |

| Technical Debt | Future maintenance or engineering effort resulting from implementation compromises. |



## 7. Documentation Terminology



| Term | Definition |

|---|---|

| SRS | Software Requirements Specification, a document defining system requirements. |

| Functional Requirement | A requirement describing what the system must do. |

| Non-Functional Requirement | A requirement describing quality attributes or operational constraints. |

| Business Rule | A rule governing a business process or operation. |

| Use Case | A description of how an actor interacts with a system to achieve a goal. |

| User Journey | The sequence of interactions a user follows to complete a task. |

| Architecture Decision Record (ADR) | A document recording an important technical decision and its rationale. |

| ERD | Entity Relationship Diagram, a visual representation of database entities and their relationships. |

| Data Dictionary | A reference describing database fields, types, meanings, and constraints. |

| Traceability Matrix | A document linking requirements to design, implementation, and testing evidence. |

| Scope | The boundaries of the product and the work included in a delivery phase. |



## 8. Project-Specific Naming Conventions



The following terminology should be used consistently throughout the project:



| Concept | Preferred Term |

|---|---|

| Product Name | Conceptra Labs Turf Tournament Management System |

| Product Abbreviation | TTMS |

| Customer Environment | Tenant |

| Customer Business Entity | Organisation |

| Competition | Tournament |

| Competition Participant | Team |

| Team Member | Player |

| Scheduled Competition | Fixture |

| Individual Contest | Match |

| Match Official | Referee |

| Match Data Recorder | Scorekeeper |

| Overall SaaS Administrator | Platform Admin |



## 9. Terminology Governance



All project documentation should follow the definitions in this glossary.



When a new business or technical term is introduced:



1\. Confirm its intended meaning.

2\. Use an existing term where possible.

3\. Add genuinely new terms to this glossary.

4\. Update related documentation if terminology changes.

5\. Avoid using multiple names for the same concept without a clear distinction.



Terms describing proposed SaaS extensions must not automatically be treated as approved requirements.



\---



**Document Owner:** Conceptra Labs



**Next Document:** DOCUMENTATION\_STANDARDS.md


