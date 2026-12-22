# Conceptra Labs

# Turf Tournament Management System

## Project Overview

**Project:** Conceptra Labs – Turf Tournament Management System

\---

## 1. Project Introduction

The Conceptra Labs Turf Tournament Management System (TTMS) is a software platform designed to simplify, organise, and manage sports turf tournaments through a centralised digital application.

The platform will support tournament organisers, sports organisations, team managers, players, referees, scorekeepers, platform administrators, and public viewers.

The primary objective is to replace fragmented manual tournament management processes with a structured, reliable, and accessible digital system.

The long-term product direction is to develop the platform as a multi-tenant Software-as-a-Service (SaaS) solution that supports multiple independent organisations.

## 2. Business Problem

Many turf tournaments are managed through disconnected tools and manual processes, including spreadsheets, messaging applications, paper records, and individual communication.

These approaches can create challenges such as:

\- Difficulty managing multiple tournaments.

\- Manual team and player registration.

\- Errors during fixture generation.

\- Conflicts in venue and pitch allocation.

\- Delays in score and match-result updates.

\- Inconsistent tournament standings.

\- Lack of centralised communication.

\- Limited visibility into tournament operations.

\- Difficulty maintaining historical tournament records.

The proposed platform aims to address these challenges through a unified tournament management solution.

## 3. Project Vision

To build a scalable, secure, and user-friendly tournament management platform that enables sports organisations to create, manage, operate, and monitor tournaments efficiently.

The platform will initially focus on responsive web application delivery, followed by mobile application development as a later project phase.

## 4. Project Objectives

The main objectives are:

1\. Provide centralised tournament creation and management.

2\. Support team, squad, and player registration.

3\. Provide tournament fixture generation.

4\. Support league, knockout, and group-stage formats.

5\. Enable match scheduling and pitch allocation.

6\. Provide match scorekeeping and result management.

7\. Automatically calculate tournament standings and statistics.

8\. Provide announcements and notifications.

9\. Support role-based access control.

10\. Maintain reliable tournament records and audit history.

11\. Establish a multi-tenant SaaS foundation.

12\. Prepare the application for future Android and iOS development.

## 5. Product Scope

### 5.1 Core Functional Modules

The initial product scope includes:

| Module | Description |

|---|---|

| Authentication | Secure login and user authentication |

| Tournament Management | Create, configure, publish, and manage tournaments |

| Team Management | Register and manage teams |

| Squad Management | Manage players and team squads |

| Fixture Management | Generate and manage tournament fixtures |

| Match Centre | Manage live match events, scores, and results |

| Standings | Calculate points tables and rankings |

| Venue Management | Manage venues and pitch allocation |

| Announcements | Publish tournament updates |

| Notifications | Communicate important updates |

| Reports | Generate tournament reports |

| Audit Logs | Track important administrative actions |

### 5.2 SaaS Platform Scope

The proposed SaaS expansion will support:

\- Multiple independent organisations.

\- Organisation-level user management.

\- Tenant-specific tournament data.

\- Platform-level administration.

\- Organisation onboarding and offboarding.

\- Subscription and plan management.

\- Feature entitlement management.

\- Tenant data isolation.

These SaaS capabilities extend the initial tournament-management requirements and must be validated through architecture and security design.

## 6. User Roles

The initial SRS identifies the following application roles:

| Role | Primary Responsibility |

|---|---|

| Platform Admin | Manages the overall platform |

| Tournament Organiser | Creates and manages tournaments |

| Referee / Scorekeeper | Records match events and scores |

| Team Manager | Manages team registration and squad details |

| Player | Views relevant team and tournament information |

| Public Viewer | Views publicly available tournament information |

Additional organisation-level administration roles may be introduced during the SaaS architecture design.

## 7. Proposed Technology Stack

The following technology stack is the initial architectural direction based on the SRS recommendations.

| Layer | Proposed Technology |

|---|---|

| Frontend | React |

| Backend | Python with FastAPI |

| Database | PostgreSQL |

| ORM | SQLAlchemy |

| Database Migrations | Alembic |

| API Architecture | REST API |

| API Documentation | OpenAPI |

| File Storage | S3-compatible object storage |

| Backend Testing | Pytest |

| Frontend Testing | React Testing Library |

| End-to-End Testing | Playwright |

| Version Control | Git and GitHub |

**Important:** These are proposed technologies, not yet verified implementation decisions. Final choices will be recorded in the architecture decision documents.

## 8. Multi-Tenant SaaS Architecture Direction

The long-term platform will be designed to support multiple organisations within one SaaS application.

Each organisation will operate within its own logical tenant boundary.

The architecture must ensure:

\- Secure tenant identification.

\- Tenant-level data isolation.

\- Organisation-specific user access.

\- Backend-enforced authorisation.

\- Protection against cross-tenant data access.

\- Centralised platform administration.

\- Scalable organisation onboarding.

\- Reliable audit logging.

Tenant isolation must be enforced by backend and database design, not merely by hiding information in the frontend.

The detailed architecture will be documented in the `03-saas-multi-tenancy` directory.

## 9. Application Delivery Strategy

The product will be delivered in two major stages.

### Stage 1 – Responsive Web SaaS Application

The first stage will focus on:

\- Web application development.

\- Backend API development.

\- Database implementation.

\- Multi-tenant architecture.

\- Authentication and authorisation.

\- Tournament management workflows.

\- Testing and quality assurance.

\- Deployment and production readiness.

The web application must support desktop, tablet, and mobile-sized browser screens.

### Stage 2 – Mobile Applications

Native mobile application development is planned as a final phase.

The future scope includes:

\- Android application.

\- iOS application.

\- Secure API integration.

\- Mobile authentication.

\- Tournament and match information.

\- Relevant notifications.

\- Mobile-specific testing and release management.

Native mobile applications are not part of the initial web application delivery scope.

## 10. Security and Quality Objectives

The platform must follow secure software engineering practices.

Key objectives include:

\- Secure password hashing.

\- HTTPS communication.

\- Backend role-based access control.

\- Tenant-level authorisation.

\- Input validation.

\- Secure session and token management.

\- Protection of sensitive information.

\- Audit logging.

\- Database backup and recovery.

\- Automated testing.

\- Performance monitoring.

The application should be designed for maintainability, scalability, accessibility, and reliability.

## 11. High-Level Implementation Phases

| Phase | Description |

|---|---|

| Phase 1 | Requirement analysis and project planning |

| Phase 2 | Architecture and database design |

| Phase 3 | Authentication and foundation |

| Phase 4 | Tournament and team management |

| Phase 5 | Fixture generation and scheduling |

| Phase 6 | Match centre and standings |

| Phase 7 | Public pages, reports, and notifications |

| Phase 8 | Quality assurance and security testing |

| Phase 9 | Deployment and production readiness |

| Phase 10 | Android and iOS mobile applications |

The implementation sequence may be refined after requirements and architecture decisions are finalised.

## 12. Project Documentation Structure

The project documentation is organised into the following areas:

1\. Project Governance

2\. Business Requirements

3\. Product Requirements

4\. SaaS and Multi-Tenancy

5\. System Architecture

6\. Database Design

7\. API Design

8\. Security and Compliance

9\. UI/UX Design

10\. Development

11\. Quality Assurance

12\. DevOps and Deployment

13\. Production Readiness

14\. Mobile Final Phase

Each document will provide a specific part of the overall project blueprint.

## 13. Pending Business and Technical Decisions

The following decisions must be confirmed before final implementation:

\- Supported sports and their rules.

\- Team and squad size.

\- Substitution rules.

\- Mandatory tournament formats.

\- Points-table tie-break rules.

\- Walkover and abandoned-match handling.

\- Payment gateway and refund requirements.

\- Notification channels.

\- Expected number of organisations and concurrent users.

\- Result approval and correction responsibilities.

\- Data retention and privacy requirements.

These items will be tracked in `OPEN\_REQUIREMENTS\_AND\_PENDING\_DECISIONS.md`.

## 14. Project Success Criteria

The project will be considered successful when:

\- Organisations can securely access their own tenant environments.

\- Organisers can create and manage tournaments.

\- Teams can register and manage squads.

\- Approved teams can participate in fixtures.

\- Valid tournament fixtures can be generated.

\- Venue and pitch conflicts can be detected.

\- Authorised officials can manage match scores.

\- Approved results correctly update standings.

\- Public viewers can access published tournament information.

\- Administrative actions are appropriately audited.

\- The application passes required security, functional, and performance tests.

\- The responsive web application is ready for production deployment.

## 15. Documentation Governance

This document establishes the initial project overview.

All requirements and architectural decisions must be traceable to their sources.

Documentation must distinguish between:

\- **SRS Baseline:** Requirements explicitly defined in the original SRS.

\- **Proposed Extension:** Additional capabilities proposed for the SaaS product.

\- **Pending Decision:** Requirements that need stakeholder confirmation.

\- **Implementation Status:** Features verified as implemented and tested.

No proposed feature should be treated as completed or approved without the appropriate confirmation.

\---

**Document Owner:** Conceptra Labs  


**Next Document:** PROJECT\_VISION\_AND\_OBJECTIVES.md



