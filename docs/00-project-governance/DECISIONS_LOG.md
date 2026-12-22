# Project Decisions Log



## 1. Introduction



This document maintains a central record of important business, product, architectural, technical, security, and operational decisions for the Conceptra Labs Turf Tournament Management System (TTMS).



The purpose is to ensure that decisions are transparent, traceable, consistent, and understood by everyone involved in the project.



Decisions must be recorded when they affect project scope, system behaviour, architecture, data management, security, or implementation direction.



## 2. Decision Management Principles



All project decisions should follow these principles:



1\. Record significant decisions in this document.

2\. Explain the problem or requirement behind each decision.

3\. Document the selected approach and its reasoning.

4\. Record alternatives when they are relevant.

5\. Identify unresolved decisions explicitly.

6\. Update related documentation after a decision is approved.

7\. Do not treat suggestions or assumptions as approved decisions.

8\. Preserve previous decisions when they are superseded so that the decision history remains traceable.



## 3. Decision Categories



| Category | Description |

|---|---|

| Business | Decisions affecting business processes and operating rules |

| Product | Decisions affecting features, users, and product scope |

| SaaS Architecture | Decisions affecting tenants, organisations, and platform administration |

| Technical Architecture | Decisions affecting application architecture and technology |

| Database | Decisions affecting entities, relationships, and data storage |

| API | Decisions affecting API contracts and integrations |

| Security | Decisions affecting authentication, authorization, and data protection |

| UI/UX | Decisions affecting navigation, usability, and user experience |

| Infrastructure | Decisions affecting hosting, deployment, and operations |

| Quality Assurance | Decisions affecting testing and acceptance |



## 4. Decision Record Structure



Each significant decision should contain the following information:



### Decision Title



A short description of the decision.



### Context



Explain the business or technical situation that requires a decision.



### Options Considered



Describe the reasonable alternatives considered.



### Selected Decision



State the chosen approach.



### Rationale



Explain why the selected approach is appropriate.



### Impact



Describe the affected requirements, modules, architecture, database, security controls, or workflows.



### Related Documents



List the project documents that must remain consistent with the decision.



### Decision State



Use one of the following states:



\- Proposed: A possible approach under consideration.

\- Pending: Awaiting confirmation or approval.

\- Approved: Formally accepted for the project.

\- Rejected: Considered and not selected.

\- Superseded: Replaced by a later decision.



## 5. Confirmed Project Direction



The following items represent the current documented project direction. They do not imply that application features have already been implemented.



| Reference | Decision or Direction | Basis |

|---|---|---|

| DIR-001 | Build a Turf Tournament Management System rather than a general-purpose turf booking application. | Original SRS |

| DIR-002 | Treat tournament management as the core product capability. | Original SRS |

| DIR-003 | Use the original SRS as the baseline for initial product requirements. | Project planning |

| DIR-004 | Complete project planning and documentation before beginning application implementation. | Agreed project approach |

| DIR-005 | Plan a multi-tenant SaaS architecture with multiple independent organisations. | Proposed product extension |

| DIR-006 | Include public customers and internal employees in the product's user and access model. | Project requirement direction |

| DIR-007 | Plan native mobile applications as a later phase after the web platform. | Project delivery direction |

| DIR-008 | Use Markdown as the primary format for project documentation. | Documentation approach |

| DIR-009 | Maintain the project documentation within the structured `docs/` directory. | Documentation approach |



## 6. Technology Direction



The original SRS recommends the following technology choices. They are planning recommendations, not proof of an implemented technology stack.



| Reference | Technology | Intended Responsibility | Basis |

|---|---|---|---|

| TECH-001 | React | Web frontend | Original SRS recommendation |

| TECH-002 | Python FastAPI | Backend API | Original SRS recommendation |

| TECH-003 | PostgreSQL | Relational database | Original SRS recommendation |

| TECH-004 | SQLAlchemy | Database interaction | Technical planning recommendation |

| TECH-005 | Alembic | Database migrations | Technical planning recommendation |

| TECH-006 | REST and OpenAPI | API design and documentation | Original SRS and technical direction |



Final technology selection and detailed implementation decisions must be confirmed in the relevant architecture documents before implementation.



## 7. Pending Business Decisions



The following decisions require confirmation before the affected tournament features are finalised.



| Reference | Decision Required | Why It Matters |

|---|---|---|

| PENDING-001 | Which sports and rule variations will the initial product support? | Determines scoring, match events, and tournament rules. |

| PENDING-002 | What are the permitted squad sizes and substitution rules? | Affects team registration and match operations. |

| PENDING-003 | Which tournament formats are mandatory for the first release? | Determines fixture generation and competition workflows. |

| PENDING-004 | What is the exact tie-breaker order? | Determines standings and team ranking. |

| PENDING-005 | How should walkovers, abandoned matches, and awarded scores be handled? | Affects result processing and standings. |

| PENDING-006 | Which payment provider, payment flows, and refund rules are required in the first release? | Affects payment integration and financial workflows. |

| PENDING-007 | Which notification channels are required? | Affects notification architecture and integrations. |

| PENDING-008 | What are the expected organisation count, concurrent users, and workload? | Affects scalability and infrastructure planning. |

| PENDING-009 | Who can approve or correct match results? | Affects permissions and auditability. |

| PENDING-010 | What data retention and privacy rules apply? | Affects security, storage, and compliance. |



These items originate from the original SRS open decisions and must not be silently assumed.



## 8. Pending SaaS Architecture Decisions



The multi-tenant SaaS extension requires additional decisions.



| Reference | Decision Required | Why It Matters |

|---|---|---|

| SAAS-001 | Should each tenant represent one organisation or support multiple organisations? | Determines tenant and organisation relationships. |

| SAAS-002 | Which tenant isolation model should be adopted? | Determines database and security architecture. |

| SAAS-003 | Can one user belong to multiple organisations? | Affects identity and membership management. |

| SAAS-004 | What are the platform administrator responsibilities and boundaries? | Defines platform-level access. |

| SAAS-005 | Will organisation administrators manage their own users and roles? | Determines organisation-level administration. |

| SAAS-006 | Are subscriptions and paid plans required for the initial release? | Determines billing and entitlement scope. |

| SAAS-007 | What happens to tenant data when an organisation is suspended or closed? | Determines tenant lifecycle and data retention. |

| SAAS-008 | Are custom branding and organisation-specific configuration required? | Affects tenant customisation. |

| SAAS-009 | Which platform features can be enabled or restricted per subscription plan? | Determines feature entitlement design. |

| SAAS-010 | What customer onboarding and offboarding workflows are required? | Determines tenant lifecycle management. |



These are proposed SaaS design questions and are not confirmed features of the original SRS.



## 9. Pending Technical and Operational Decisions



| Reference | Decision Required | Why It Matters |

|---|---|---|

| TECH-PENDING-001 | Final application deployment and hosting environment. | Determines infrastructure design. |

| TECH-PENDING-002 | Final authentication and session management approach. | Determines identity security. |

| TECH-PENDING-003 | Background job and event-processing technology. | Determines asynchronous processing. |

| TECH-PENDING-004 | File and media storage provider. | Determines document and image storage. |

| TECH-PENDING-005 | Monitoring, logging, and alerting solution. | Determines operational visibility. |

| TECH-PENDING-006 | Backup frequency and recovery objectives. | Determines disaster recovery. |

| TECH-PENDING-007 | CI/CD platform and deployment strategy. | Determines release automation. |

| TECH-PENDING-008 | Production performance and concurrency targets. | Determines load testing and capacity planning. |



## 10. Decision Change Management



When an existing decision needs to change:



1\. Identify the original decision.

2\. Explain why a change is necessary.

3\. Evaluate the effect on business requirements and technical design.

4\. Record the new decision and its rationale.

5\. Mark the previous decision as superseded where appropriate.

6\. Update all affected documents.

7\. Review related implementation and testing work.



A change to an approved decision must not be introduced silently.



## 11. Decision Review and Approval



Decisions must be reviewed by the appropriate responsible stakeholders.



Business decisions require relevant business or product approval.



Architecture and security decisions require appropriate technical review.



Decisions affecting multiple tenants, data isolation, or access control require particular attention because mistakes can compromise the security of the entire platform.



## 12. Related Documents



\- \[PROJECT\_OVERVIEW.md](./PROJECT\_OVERVIEW.md)

\- \[PROJECT\_VISION\_AND\_OBJECTIVES.md](./PROJECT\_VISION\_AND\_OBJECTIVES.md)

\- \[PRODUCT\_SCOPE.md](./PRODUCT\_SCOPE.md)

\- \[PROJECT\_GLOSSARY.md](./PROJECT\_GLOSSARY.md)

\- \[DOCUMENTATION\_STANDARDS.md](./DOCUMENTATION\_STANDARDS.md)

\- \[PROJECT\_ASSUMPTIONS\_AND\_CONSTRAINTS.md](./PROJECT\_ASSUMPTIONS\_AND\_CONSTRAINTS.md)



\---



**Document Owner:** Conceptra Labs



**Next Document:** PROJECT\_ASSUMPTIONS\_AND\_CONSTRAINTS.md


