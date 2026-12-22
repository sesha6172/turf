# Product Scope



## 1. Introduction



The Conceptra Labs Turf Tournament Management System (TTMS) is a centralised digital platform designed to manage sports turf tournaments and their operational workflows.



The product will initially be delivered as a responsive web application and will evolve into a multi-tenant Software-as-a-Service (SaaS) platform.



This document defines the functional boundaries, included capabilities, excluded capabilities, and planned future enhancements.



## 2. Product Vision



The objective is to provide a unified platform through which sports organisations can create, organise, operate, and monitor tournaments.



The platform will connect tournament organisers, team managers, players, referees, scorekeepers, platform administrators, and public viewers.



The long-term direction is to support multiple independent organisations through a secure and scalable SaaS architecture.



## 3. Scope Overview



The product scope is divided into three categories:



1\. Initial tournament management capabilities.

2\. Proposed multi-tenant SaaS platform capabilities.

3\. Future mobile application capabilities.



The initial web application is the primary delivery target. Native mobile applications will be addressed after the web platform reaches production readiness.



## 4. In-Scope Functional Modules



### 4.1 Authentication and User Management



The application will provide secure authentication and user access management.



Expected capabilities:



\- User registration where permitted.

\- Secure login and logout.

\- Password management.

\- Role-based access control.

\- User profile management.

\- Backend authorization.

\- Secure access to protected resources.



### 4.2 Tournament Management



Tournament organisers will be able to manage tournament information and operations.



Expected capabilities:



\- Create tournaments.

\- Configure tournament details.

\- Define tournament rules and settings.

\- Manage tournament lifecycle.

\- Publish tournament information.

\- View tournament details.

\- Manage tournament participation.



### 4.3 Team Registration and Management



The platform will support team registration and management.



Expected capabilities:



\- Team registration.

\- Team profile management.

\- Team manager assignment.

\- Squad management.

\- Player registration.

\- Registration review and approval.

\- Team participation tracking.



Only teams that satisfy the applicable approval requirements should be included in tournament fixtures.



### 4.4 Fixture Generation



The system will support structured tournament fixture management.



Expected capabilities:



\- League-format fixtures.

\- Knockout-format fixtures.

\- Group-stage tournament fixtures.

\- Match scheduling.

\- Fixture publication.

\- Fixture updates.

\- Match schedule visibility.



Fixture-generation rules must account for the selected tournament format and confirmed competition rules.



### 4.5 Match Centre and Scorekeeping



The platform will provide a centralised match management interface.



Expected capabilities:



\- Match information.

\- Match status management.

\- Score recording.

\- Match-event recording.

\- Referee and scorekeeper access.

\- Result submission.

\- Result approval where required.

\- Result correction with appropriate audit history.



The exact sports-specific scoring and match-event rules must be confirmed before implementation.



### 4.6 Standings and Statistics



The platform will calculate and display tournament standings using approved match results.



Expected capabilities:



\- Points-table calculation.

\- Team rankings.

\- Match results.

\- Basic team statistics.

\- Tournament progress.

\- Relevant player statistics where defined.



Tie-break rules and statistical calculation rules require stakeholder confirmation.



### 4.7 Venue and Pitch Management



The system will support tournament venue and pitch allocation.



Expected capabilities:



\- Venue management.

\- Pitch information.

\- Match-to-pitch allocation.

\- Match scheduling visibility.

\- Detection of scheduling conflicts.

\- Venue information management.



### 4.8 Announcements and Notifications



The platform will provide tournament communication capabilities.



Expected capabilities:



\- Tournament announcements.

\- Important match updates.

\- Registration-related notifications.

\- Schedule-change communication.

\- Relevant user notifications.



Notification channels and delivery mechanisms remain pending decisions.



### 4.9 Reports and Audit Logs



The system will support operational reporting and accountability.



Expected capabilities:



\- Tournament reports.

\- Team information reports.

\- Match-result records.

\- Tournament standings reports.

\- Administrative activity tracking.

\- Audit history for important changes.



## 5. Multi-Tenant SaaS Scope



The proposed SaaS architecture will allow multiple organisations to use the platform independently.



### 5.1 Organisation Management



Expected capabilities:



\- Organisation registration or provisioning.

\- Organisation profiles.

\- Organisation-level configuration.

\- Organisation user management.

\- Organisation lifecycle management.



### 5.2 Tenant Isolation



The system must ensure that each organisation can access only its authorised data and resources.



Expected capabilities:



\- Tenant identification.

\- Tenant-aware backend operations.

\- Tenant-scoped database queries.

\- Tenant-level access control.

\- Protection against cross-tenant data access.

\- Tenant-aware audit records.



### 5.3 Platform Administration



Platform administrators will manage the overall SaaS environment.



Potential capabilities:



\- Organisation provisioning.

\- Organisation status management.

\- Platform-level user administration.

\- Platform configuration.

\- Operational oversight.

\- Platform-level monitoring.



### 5.4 Subscription and Feature Management



The architecture may support future commercial SaaS capabilities.



Potential capabilities:



\- Subscription plans.

\- Plan-based feature access.

\- Subscription lifecycle management.

\- Usage limits.

\- Feature entitlements.

\- Billing integration.



Actual billing, pricing, payment gateway, and subscription policies require business approval.



## 6. User Roles Within the Product



The initial SRS identifies these roles:



| Role | Scope of Access |

|---|---|

| Platform Admin | Platform-level administration |

| Tournament Organiser | Tournament operations and management |

| Referee / Scorekeeper | Assigned match operations and scorekeeping |

| Team Manager | Team and squad management |

| Player | Relevant team and tournament information |

| Public Viewer | Published public tournament information |



Additional SaaS organisation-level administration roles may be introduced during detailed requirements and architecture design.



## 7. Out-of-Scope Features for Initial Release



The following capabilities are excluded from the initial release according to the SRS:



\- Native Android applications.

\- Native iOS applications.

\- Offline tournament operations.

\- Automated referee assignment.

\- Live video streaming.

\- AI-generated match summaries.

\- Computer vision capabilities.

\- Advanced player scouting.

\- Player contracts.

\- Full accounting functionality.

\- Federation integrations.

\- Advanced predictive analytics.

\- Betting-related features.

\- Multilingual support beyond the initially selected language.



These capabilities may be reconsidered as future enhancements.



## 8. Mobile Application Scope



Native mobile applications are planned as a final development phase.



The future mobile scope may include:



### Android



\- Secure authentication.

\- Tournament browsing.

\- Team and squad information.

\- Match schedules.

\- Match results.

\- Notifications.

\- Relevant user-specific functionality.



### iOS



\- Secure authentication.

\- Tournament browsing.

\- Team and squad information.

\- Match schedules.

\- Match results.

\- Notifications.

\- Relevant user-specific functionality.



The mobile applications will integrate with the backend APIs established during web application development.



Detailed mobile requirements will be documented separately in the `13-mobile-final-phase` directory.



## 9. Non-Functional Scope



The product must address the following quality requirements:



### Security



\- Secure authentication.

\- Role-based authorization.

\- Tenant data isolation.

\- HTTPS communication.

\- Secure password storage.

\- Input validation.

\- Audit logging.

\- Protection of sensitive information.



### Performance



\- Common read operations should normally complete within the SRS target of three seconds under the defined pilot load.

\- Database queries should be appropriately indexed.

\- API operations should be designed for efficient execution.



### Usability



\- Clear navigation.

\- Consistent interface design.

\- Understandable workflows.

\- Responsive web layouts.



### Reliability



\- Data integrity.

\- Error handling.

\- Backup and recovery procedures.

\- Controlled deployment and rollback procedures.



### Maintainability



\- Modular application architecture.

\- Consistent coding standards.

\- Automated testing.

\- Technical documentation.



## 10. External Integrations



The following integrations may be required:



| Integration | Purpose | Status |

|---|---|---|

| Email Provider | Account and tournament communication | Pending decision |

| SMS Provider | Notifications | Pending decision |

| Payment Gateway | Registration payments | Pending decision |

| Object Storage | File and media storage | Proposed |

| Monitoring Service | Application monitoring | Proposed |



The selection of providers and integration requirements must be finalised during architecture and business planning.



## 11. Scope Boundaries



The project will maintain clear boundaries between the initial release and future enhancements.



| Capability | Initial Web Release | Future Phase |

|---|---|---|

| Tournament management | Included | Enhancements |

| Team registration | Included | Enhancements |

| Fixture generation | Included | Enhancements |

| Match scorekeeping | Included | Enhancements |

| Standings | Included | Enhancements |

| Venue management | Included | Enhancements |

| Multi-tenant foundation | Planned core architecture | Enhancements |

| Subscription billing | Subject to confirmation | Potential |

| Native Android app | Excluded | Planned |

| Native iOS app | Excluded | Planned |

| Offline operations | Excluded | Future consideration |

| AI match summaries | Excluded | Future consideration |



## 12. Dependencies and Pending Decisions



The following decisions affect final product scope:



\- Supported sports and their rules.

\- Team and squad size.

\- Player substitution rules.

\- Required tournament formats.

\- Points-table tie-break order.

\- Walkover and abandoned-match handling.

\- Payment requirements.

\- Notification channels.

\- Expected organisation and user scale.

\- Result approval and correction responsibilities.

\- Data retention and privacy requirements.



These decisions must be tracked and resolved before the affected functionality is finalised.



## 13. Scope Change Management



Any proposed scope change must be reviewed before implementation.



The review should consider:



1\. Business value.

2\. Impact on existing requirements.

3\. Technical complexity.

4\. Security implications.

5\. Tenant isolation implications.

6\. Development effort.

7\. Testing requirements.

8\. Impact on delivery phases.



Approved changes must be reflected in the relevant project documentation.



## 14. Scope Completion Criteria



The initial web product scope will be considered fulfilled when:



\- All approved in-scope modules are implemented.

\- User roles and permissions work correctly.

\- Tournament workflows operate as expected.

\- Approved teams can participate in fixtures.

\- Fixtures follow confirmed tournament rules.

\- Match results update standings correctly.

\- Venue and pitch conflicts are handled.

\- Tenant isolation is validated.

\- Required security and quality tests pass.

\- Deployment and production-readiness requirements are satisfied.



## 15. Related Documentation



\- `PROJECT\_OVERVIEW.md`

\- `PROJECT\_VISION\_AND\_OBJECTIVES.md`

\- `PROJECT\_ASSUMPTIONS\_AND\_CONSTRAINTS.md`

\- `BUSINESS\_REQUIREMENTS.md`

\- `SOFTWARE\_REQUIREMENTS\_SPECIFICATION.md`

\- `FEATURE\_CATALOG.md`

\- `MULTI\_TENANT\_SAAS\_OVERVIEW.md`

\- `SYSTEM\_ARCHITECTURE.md`



\---



**Document Owner:** Conceptra Labs



**Next Document:** PROJECT\_GLOSSARY.md


