# Open Requirements and Pending Decisions



## 1. Introduction



### 1.1 Purpose



This document identifies requirements, business rules, technical choices, and operational decisions that remain unresolved for the Conceptra Labs Turf Tournament Management System (TTMS).



It provides a centralized reference for decisions that must be clarified before implementation, testing, deployment, or production operation.



### 1.2 Objectives



\- Identify unresolved business and technical requirements.

\- Record decisions that require stakeholder confirmation.

\- Prevent developers from making unsupported assumptions.

\- Track dependencies between pending decisions and project modules.

\- Reduce rework caused by unclear requirements.

\- Establish a consistent process for reviewing and resolving open items.



### 1.3 Scope



This document covers pending decisions relating to:



\- Sports and tournament rules.

\- Organization and tenant management.

\- User roles and permissions.

\- Tournament registration.

\- Team and squad management.

\- Fixture generation.

\- Match operations and scoring.

\- Standings and statistics.

\- Venue and pitch allocation.

\- Payments and subscriptions.

\- Notifications and communications.

\- Security, privacy, and data retention.

\- Performance, scalability, and deployment.

\- Future mobile application development.



\---



## 2. Decision Management Principles



All unresolved requirements must be handled using the following principles:



1\. No critical business rule should be silently assumed.

2\. Decisions affecting multiple modules must be reviewed across those modules.

3\. Security and tenant-isolation decisions must be resolved before implementing affected functionality.

4\. Decisions must be documented before they become implementation assumptions.

5\. Changes to approved decisions must be recorded in the project decision log.

6\. Temporary assumptions must be clearly distinguished from confirmed requirements.

7\. Developers must not introduce incompatible business rules independently.

8\. Unresolved decisions must be reviewed during project planning and implementation checkpoints.



\---



## 3. Open Business Requirements



### 3.1 Sport and Competition Rules



The system is initially intended for sports turf tournament management. The exact sports and rule variations supported in the first release require confirmation.



Pending decisions:



\- Which sports must be supported in the initial release?

\- Should the platform support multiple sports within one organization?

\- Should tournament rules be configurable by sport?

\- Should different tournaments support different scoring systems?

\- Should sport-specific match durations be configurable?

\- Should the system support custom competition rules?



**Affected modules:** Tournament Management, Match Centre, Fixture Generation, Statistics.



### 3.2 Team and Squad Rules



The following requirements require confirmation:



\- Minimum players permitted per team.

\- Maximum players permitted per team.

\- Starting lineup requirements.

\- Substitute player limits.

\- Player replacement rules.

\- Player eligibility requirements.

\- Duplicate player registration restrictions.

\- Transfer and withdrawal rules.

\- Squad changes after tournament registration closes.

\- Captain and team representative requirements.



**Affected modules:** Team Management, Registration, Match Centre, Player Management.



### 3.3 Tournament Formats



The following tournament formats are proposed for consideration:



\- League or round-robin.

\- Single-elimination knockout.

\- Double-elimination knockout.

\- Group stage followed by knockout.

\- Custom tournament format.



Pending decisions:



\- Which formats are mandatory for the first release?

\- Should organizers be allowed to configure tournament stages?

\- Should group sizes be configurable?

\- How should teams qualify for subsequent stages?

\- Should organizers be able to regenerate unpublished fixtures?

\- What restrictions apply after fixtures are published?



**Affected modules:** Tournament Management, Fixture Generation, Standings, Match Centre.



### 3.4 Points and Tie-Breaking Rules



The system requires a configurable or confirmed standings calculation policy.



Pending decisions:



\- Points awarded for a win.

\- Points awarded for a draw.

\- Points awarded for a loss.

\- Whether forfeits receive points.

\- Whether awarded matches affect standings.

\- Primary tie-breaking criteria.

\- Secondary tie-breaking criteria.

\- Head-to-head calculation rules.

\- Goal or score difference rules.

\- Fair-play or disciplinary tie-breakers, if applicable.



**Affected modules:** Standings, Statistics, Match Centre, Reports.



### 3.5 Match Result Handling



The following scenarios require confirmation:



\- Walkover rules.

\- No-show handling.

\- Abandoned match handling.

\- Postponed match handling.

\- Interrupted match handling.

\- Awarded result rules.

\- Result correction procedures.

\- Result approval requirements.

\- Dispute submission and resolution.

\- Reopening a completed match.



**Affected modules:** Match Centre, Referee Management, Standings, Audit Logging.



\---



## 4. Open SaaS and Organization Requirements



### 4.1 Organization Onboarding



Pending decisions:



\- Should organizations register independently?

\- Should every new organization require platform approval?

\- Should internal employees be able to create organizations?

\- Which organization details are mandatory?

\- Should organization verification be required?

\- Should organizations be suspended automatically for non-payment?

\- Should organizations be able to request account deletion?



### 4.2 Tenant Structure



Pending decisions:



\- Can one organization operate multiple venues?

\- Can an organization have multiple branches?

\- Should each branch have separate staff and permissions?

\- Should organization-level settings be inherited by branches?

\- Should tournaments be restricted to specific branches?

\- Should organization-wide reports include all branches?



### 4.3 Subscription and Plans



Pending decisions:



\- Will subscriptions be included in the first release?

\- Which subscription plans will be offered?

\- Which features will be restricted by plan?

\- Will pricing be monthly, annual, or both?

\- Will trial periods be supported?

\- How will plan upgrades and downgrades work?

\- What happens when a subscription expires?

\- Will organizations receive a grace period?

\- Should platform administrators be able to grant temporary entitlements?



### 4.4 Tenant Lifecycle



Pending decisions:



\- What happens when an organization is suspended?

\- Can suspended organizations access historical records?

\- How long should deleted organizations remain recoverable?

\- What data must be retained after subscription termination?

\- Who can reactivate an organization?

\- What should happen to active tournaments when an organization is suspended?



\---



## 5. Open User and Permission Requirements



### 5.1 User Registration



Pending decisions:



\- Will public self-registration be enabled?

\- Will organization invitations be mandatory for staff?

\- Will email verification be mandatory?

\- Will mobile number verification be required?

\- Can one user belong to multiple organizations?

\- Can one user have different roles in different organizations?



### 5.2 Role and Permission Management



Pending decisions:



\- Can organization administrators create custom roles?

\- Can permissions be configured individually?

\- Can a user hold multiple roles simultaneously?

\- Who can assign tournament organizers?

\- Who can assign referees and scorekeepers?

\- Who can approve or reject team registrations?

\- Who can approve match results?

\- Who can correct published results?



### 5.3 Internal Employee Access



Pending decisions:



\- Which internal employees can access organization information?

\- Will support employees have read-only access by default?

\- Will elevated access require explicit authorization?

\- Must sensitive support access be audited?

\- Should support access require organization consent?



\---



## 6. Open Registration and Team Requirements



### 6.1 Tournament Registration



Pending decisions:



\- Is registration free or paid?

\- Can organizers manually register teams?

\- Can teams withdraw after registration approval?

\- Can registration deadlines be extended?

\- Can organizers reopen registration?

\- Should registration require supporting documents?

\- Should registration approval be mandatory?



### 6.2 Team Approval



Pending decisions:



\- Who approves team registrations?

\- Can teams be rejected with reasons?

\- Can rejected teams resubmit?

\- Can approved teams be suspended?

\- Should approval changes trigger notifications?



### 6.3 Player Management



Pending decisions:



\- Is player identity verification required?

\- Are player photographs mandatory?

\- Are duplicate registrations prohibited across all tournaments or only within a competition?

\- Can players participate in multiple tournaments simultaneously?

\- Are age or eligibility restrictions required?



\---



## 7. Open Fixture and Venue Requirements



### 7.1 Fixture Generation



Pending decisions:



\- Should fixture generation be fully automatic?

\- Should organizers be able to create fixtures manually?

\- Should the system support fixture templates?

\- Can fixtures be regenerated before publication?

\- Should fixture changes require approval?

\- Should the platform support home and away arrangements?

\- Should scheduling consider team availability?



### 7.2 Venue and Pitch Allocation



Pending decisions:



\- Can one organization manage multiple venues?

\- Can one venue contain multiple pitches?

\- Should pitches have individual operating schedules?

\- Should maintenance periods block scheduling?

\- Can multiple matches run simultaneously on different pitches?

\- How should pitch conflicts be handled?

\- Can organizers manually override scheduling restrictions?



### 7.3 Scheduling Rules



Pending decisions:



\- Minimum rest period between matches.

\- Maximum matches per team per day.

\- Match duration and break duration.

\- Scheduling buffers between matches.

\- Time-zone handling.

\- Rescheduling approval requirements.

\- Weather-related postponement procedures.



\---



## 8. Open Match Operations Requirements



### 8.1 Scoring



Pending decisions:



\- Which scoring events must be supported?

\- Should sport-specific scoring rules be configurable?

\- Should scorekeepers enter events individually?

\- Should the system support score corrections during a match?

\- Should live scores be visible publicly?

\- Should match events be timestamped?



### 8.2 Match Officials



Pending decisions:



\- Who assigns referees?

\- Can one referee manage multiple matches?

\- Can referees reject assignments?

\- Is referee availability required?

\- Can organizers override referee assignments?



### 8.3 Result Approval and Disputes



Pending decisions:



\- Is referee submission sufficient to finalize a result?

\- Is organizer approval required?

\- Can both team managers confirm results?

\- How are disputes submitted?

\- Who resolves disputes?

\- Should corrections require a reason and approval?

\- How should standings be recalculated after a correction?



\---



## 9. Open Payments and Financial Requirements



### 9.1 Tournament Payments



Pending decisions:



\- Will registration payments be included in the first release?

\- Which payment gateway will be supported?

\- Will online and offline payment methods be supported?

\- Will partial payments be allowed?

\- Will payment receipts be generated?

\- Will refunds be supported?

\- Who is responsible for approving refunds?



### 9.2 SaaS Subscription Payments



Pending decisions:



\- Which payment provider will be used?

\- Which currencies must be supported?

\- Will recurring billing be automatic?

\- How will failed payments be handled?

\- Will invoices and tax information be required?

\- What payment history must be retained?



**Important:** Tournament registration payments and SaaS subscription payments are separate business capabilities and must be designed independently.



\---



## 10. Open Notifications and Communication Requirements



### 10.1 Notification Channels



Pending decisions:



\- In-app notifications.

\- Email notifications.

\- SMS notifications.

\- WhatsApp notifications.

\- Push notifications for future mobile applications.



### 10.2 Notification Events



The following events should be considered:



\- Organization registration and approval.

\- User invitations.

\- Tournament publication.

\- Team registration and approval.

\- Fixture publication and changes.

\- Match schedule changes.

\- Match result submission and approval.

\- Dispute updates.

\- Subscription expiry and payment events.

\- Organization suspension and reactivation.



### 10.3 Notification Controls



Pending decisions:



\- Can users configure notification preferences?

\- Which notifications are mandatory?

\- Should notifications support multiple languages?

\- Should delivery failures be retried?

\- Should notification history be retained?

\- Who can create organization announcements?



\---



## 11. Open Security, Privacy, and Compliance Requirements



### 11.1 Authentication



Pending decisions:



\- Is multi-factor authentication mandatory for platform administrators?

\- Will social login be supported?

\- What password policy will be enforced?

\- What session expiration rules apply?

\- Should concurrent sessions be restricted?

\- What account recovery methods are supported?



### 11.2 Data Privacy



Pending decisions:



\- What personal information is mandatory?

\- Which player information can be publicly displayed?

\- What consent is required for photographs?

\- How can users request data correction?

\- How can users request account deletion?

\- What data retention periods apply?

\- Which privacy and regulatory obligations apply to the deployment markets?



### 11.3 Audit and Security Monitoring



Pending decisions:



\- Which actions require audit records?

\- How long must audit records be retained?

\- Who can access audit records?

\- Should privileged access generate alerts?

\- What security incidents require notification?

\- What vulnerability assessment process will be followed?



\---



## 12. Open Technical and Infrastructure Requirements



### 12.1 Expected Scale



The following must be established before production capacity planning:



\- Expected number of organizations.

\- Expected users per organization.

\- Expected simultaneous users.

\- Expected tournaments per organization.

\- Expected matches per day.

\- Expected concurrent live matches.

\- Expected public traffic during major tournaments.

\- Expected data and media storage growth.



### 12.2 Performance



Pending decisions:



\- Final API response-time targets.

\- Maximum acceptable page-loading time.

\- Maximum concurrent live score updates.

\- Public portal traffic expectations.

\- Report-generation limits.

\- Background processing requirements.



### 12.3 Deployment



Pending decisions:



\- Cloud provider.

\- Hosting region.

\- Database hosting model.

\- Object storage provider.

\- Container orchestration requirements.

\- Domain and DNS strategy.

\- Production backup frequency.

\- Disaster recovery location.

\- Monitoring and alerting provider.



### 12.4 Integrations



Pending decisions:



\- Payment gateway.

\- Email delivery provider.

\- SMS provider.

\- WhatsApp integration provider.

\- Analytics and monitoring services.

\- External sports or federation integrations.



\---



## 13. Open Mobile Application Requirements



Native mobile applications are planned as a later project phase.



Pending decisions:



\- Whether Android and iOS will be released together.

\- Whether React Native or another mobile technology will be used.

\- Which web features must be available on mobile.

\- Whether push notifications are mandatory.

\- Whether offline match operations are required.

\- Whether referees need dedicated mobile workflows.

\- Whether mobile-specific authentication is required.

\- Whether app-store distribution will be public or private.



Mobile architecture must reuse the platform's approved API and security boundaries rather than introducing independent business rules.



\---



## 14. Priority Classification



Pending decisions should be classified by their impact on the project.



| Priority | Meaning | Expected handling |

|---|---|---|

| Critical | Blocks architecture, security, core business rules, or implementation | Resolve before affected implementation |

| High | Affects major workflows or data structures | Resolve during relevant module planning |

| Medium | Affects secondary functionality or operational behavior | Resolve before feature completion |

| Low | Enhancement or future-phase decision | May be deferred with documented approval |



### 14.1 Critical Decisions



The following should be treated as critical:



\- Supported sports and their core rules.

\- Tournament formats and fixture rules.

\- Squad and player eligibility rules.

\- Scoring and standings calculations.

\- Tenant isolation and organization boundaries.

\- Role and permission boundaries.

\- Match result approval and correction rules.

\- Data ownership, privacy, and retention requirements.



### 14.2 High-Priority Decisions



\- Organization onboarding and approval.

\- Subscription and feature entitlement behavior.

\- Tournament registration rules.

\- Venue and pitch scheduling.

\- Notification channels.

\- Payment scope and provider.

\- Production scale and deployment region.



\---



## 15. Decision Register



Every unresolved item should be tracked in the following format.



| Field | Description |

|---|---|

| Decision ID | Unique identifier, such as DEC-001 |

| Decision Title | Short description |

| Category | Business, product, security, architecture, or operations |

| Description | Explanation of the unresolved question |

| Priority | Critical, High, Medium, or Low |

| Affected Modules | Modules impacted by the decision |

| Decision Owner | Person or stakeholder responsible for confirmation |

| Options | Available alternatives |

| Final Decision | Confirmed outcome |

| Decision Date | Date the decision is approved |

| Impact | Consequences for requirements or implementation |

| Reference | Related requirements or decision records |



### 15.1 Decision ID Categories



Suggested identifiers:



\- DEC-BUS: Business decisions.

\- DEC-TEN: Tenant and SaaS decisions.

\- DEC-SEC: Security decisions.

\- DEC-TEC: Technical decisions.

\- DEC-OPS: Operational decisions.

\- DEC-MOB: Mobile application decisions.



### 15.2 Decision Recording Rules



1\. Each decision must have a unique identifier.

2\. A decision must describe the problem clearly.

3\. Available alternatives should be recorded where applicable.

4\. The final decision must be approved by the appropriate stakeholder.

5\. Related requirements and technical documents must be updated.

6\. Superseded decisions must remain traceable.

7\. Significant technical decisions should also be documented in Architecture Decision Records.



\---



## 16. Impact Analysis



Before resolving a pending decision, assess its impact on the following areas:



\- Business requirements.

\- Functional requirements.

\- Non-functional requirements.

\- User roles and permissions.

\- Tenant data model.

\- Database schema.

\- API contracts.

\- Frontend workflows.

\- Backend services.

\- Security architecture.

\- Test cases.

\- Deployment and operations.

\- Future mobile applications.



A decision that changes a core business rule may require updates across multiple project documents and implementation modules.



\---



## 17. Requirements Closure Criteria



A pending decision is considered resolved when:



1\. The question has been clearly answered.

2\. The responsible stakeholder has approved the outcome.

3\. The decision has been recorded.

4\. Affected requirements have been updated.

5\. Related architecture and database documents have been reviewed.

6\. API and UI impacts have been identified.

7\. Required test scenarios have been added.

8\. The implementation team has received the confirmed requirement.



A decision must not be marked resolved solely because a developer has selected an implementation approach without the required business or technical approval.



\---



## 18. Review and Maintenance



This document must be reviewed:



\- During project discovery.

\- Before starting each major module.

\- During architecture reviews.

\- When stakeholders introduce new requirements.

\- When implementation reveals missing business rules.

\- Before major release milestones.

\- Before production deployment.



Changes must remain consistent with the requirements traceability matrix and project decision log.



\---



## 19. Relationship with Other Documents



This document is related to:



\- `DECISIONS\_LOG.md`

\- `PROJECT\_ASSUMPTIONS\_AND\_CONSTRAINTS.md`

\- `BUSINESS\_REQUIREMENTS.md`

\- `BUSINESS\_RULES.md`

\- `SOFTWARE\_REQUIREMENTS\_SPECIFICATION.md`

\- `FUNCTIONAL\_REQUIREMENTS.md`

\- `NON\_FUNCTIONAL\_REQUIREMENTS.md`

\- `FEATURE\_CATALOG.md`

\- `ACCEPTANCE\_CRITERIA.md`

\- `REQUIREMENTS\_TRACEABILITY\_MATRIX.md`

\- `ARCHITECTURE\_DECISION\_RECORDS.md`



All confirmed decisions must be reflected in the relevant source documents.



\---



## 20. Conclusion



The Open Requirements and Pending Decisions document provides a controlled method for identifying and resolving uncertainties in the Conceptra Labs Turf Tournament Management System.



Resolving these items at the appropriate stage will help ensure that the platform is designed around confirmed business rules, secure multi-tenant architecture, reliable tournament workflows, and clear acceptance criteria.



The project team must use this document alongside the requirements traceability matrix and decision log to maintain consistency throughout development.



\---



**Next Document:** `MULTI\_TENANT\_SAAS\_OVERVIEW.md`


