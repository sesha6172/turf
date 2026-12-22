# Multi-Tenant SaaS Overview



## 1. Introduction



### 1.1 Purpose



This document defines the multi-tenant Software-as-a-Service (SaaS) model for the Conceptra Labs Turf Tournament Management System (TTMS).



The platform will serve multiple independent organizations through a shared application platform while maintaining strict separation of organization data, users, permissions, configurations, and operational activities.



The objective is to establish a scalable, secure, maintainable, and centrally managed SaaS foundation.



### 1.2 Scope



This document covers:



\- SaaS platform overview.

\- Multi-tenant business model.

\- Organization and tenant concepts.

\- Platform-level and organization-level responsibilities.

\- Tenant isolation principles.

\- Shared application architecture.

\- Organization onboarding and lifecycle.

\- User access across organizations.

\- Subscription and feature entitlement concepts.

\- Tenant configuration.

\- Platform administration.

\- Security and operational considerations.

\- Future scalability.



### 1.3 Design Goals



The multi-tenant architecture must:



1\. Support multiple independent organizations.

2\. Provide centralized platform administration.

3\. Allow each organization to manage its own tournaments and users.

4\. Prevent unauthorized cross-tenant data access.

5\. Support organization-specific configurations.

6\. Provide controlled subscription and feature management.

7\. Scale as the number of organizations and tournaments grows.

8\. Maintain reliable audit records.

9\. Support public tournament information without exposing private tenant data.

10\. Provide a stable API foundation for future mobile applications.



\---



## 2. SaaS Platform Overview



### 2.1 Platform Description



Conceptra Labs TTMS will operate as a centralized SaaS platform.



Organizations will access the platform through the same application infrastructure. Each organization will receive a logically isolated workspace containing its own business information and operational records.



The platform will provide shared services such as:



\- Authentication.

\- Organization management.

\- User management.

\- Tournament management.

\- Team registration.

\- Fixture generation.

\- Match operations.

\- Standings and statistics.

\- Venue and pitch management.

\- Notifications.

\- Reporting.

\- Audit logging.

\- Subscription management.



### 2.2 SaaS Operating Model



The platform follows a shared-application, shared-service model with logically isolated tenant data.



The initial architecture will use:



\- One centrally managed application.

\- Shared backend services.

\- A shared relational database with tenant-aware data isolation.

\- Organization-scoped business records.

\- Centralized authentication and authorization.

\- Organization-specific configurations.

\- Platform-level administrative controls.



The initial implementation should avoid unnecessary infrastructure duplication while preserving the ability to evolve toward stronger isolation models if future requirements justify them.



### 2.3 SaaS Participants



The platform contains two broad participant categories.



**Platform participants**



\- Platform Administrators.

\- Internal Employees.

\- Authorized Support Personnel.



**Organization participants**



\- Organization Administrators.

\- Organization Staff.

\- Tournament Organizers.

\- Referees and Scorekeepers.

\- Team Managers.

\- Players.



Public visitors may access explicitly published tournament information without receiving organization administration privileges.



\---



## 3. Tenant Concept



### 3.1 Tenant Definition



A tenant represents an independent organization using the Conceptra Labs TTMS platform.



Each tenant has its own:



\- Organization profile.

\- Users and role assignments.

\- Tournaments.

\- Teams.

\- Player records.

\- Registrations.

\- Fixtures.

\- Matches.

\- Venues and pitches.

\- Announcements.

\- Reports.

\- Organization-specific settings.



### 3.2 Tenant Identity



Each tenant must have a unique internal identifier.



The tenant identifier must be:



\- Generated and managed by the backend.

\- Immutable after creation.

\- Used to associate tenant-owned records.

\- Validated during authorization.

\- Included in relevant database relationships.

\- Protected against user-controlled substitution.



A tenant identifier supplied by a frontend request must never be treated as proof of authorization.



### 3.3 Tenant Ownership



An organization owns and manages its organization-level business information, subject to platform policies and applicable legal requirements.



The platform retains responsibility for:



\- SaaS infrastructure.

\- Platform configuration.

\- Account provisioning.

\- Subscription enforcement.

\- Platform security.

\- Operational monitoring.

\- Platform-level audit and support controls.



\---



## 4. Multi-Level Platform Structure



The system will use a logical hierarchy.



```text

Conceptra Labs SaaS Platform

|

+-- Platform Administration

|   |

|   +-- Platform Administrators

|   +-- Internal Employees

|   +-- Support Operations

|

+-- Tenant: Organization A

|   |

|   +-- Organization Administrators

|   +-- Organization Staff

|   +-- Tournaments

|   +-- Teams and Players

|   +-- Venues and Pitches

|   +-- Matches and Results

|

+-- Tenant: Organization B

|   |

|   +-- Organization Administrators

|   +-- Organization Staff

|   +-- Tournaments

|   +-- Teams and Players

|   +-- Venues and Pitches

|   +-- Matches and Results

|

+-- Public Access

&#x20;   |

&#x20;   +-- Published Tournament Information

&#x20;   +-- Public Fixtures

&#x20;   +-- Approved Results

&#x20;   +-- Published Standings

```



This hierarchy represents logical ownership and access boundaries, not separate application deployments.



\---



## 5. Tenant Isolation Model



### 5.1 Isolation Objective



Tenant isolation is a fundamental security requirement.



A user belonging to one organization must not access another organization's private information unless an explicitly authorized platform-level operation permits it.



Isolation must be enforced in the backend and database access paths. Frontend filtering alone is insufficient.



### 5.2 Initial Isolation Strategy



The proposed initial strategy is a shared PostgreSQL database with tenant-aware records.



Tenant-owned tables should contain a tenant identifier directly or be connected through a validated ownership relationship.



The backend must enforce tenant scope for:



\- Database queries.

\- Record creation.

\- Record updates.

\- Record deletion.

\- File access.

\- API operations.

\- Background jobs.

\- Reports.

\- Exports.

\- Notifications.



### 5.3 Isolation Controls



Required controls include:



1\. Resolve the active organization from an authenticated and authorized context.

2\. Verify organization membership before accessing tenant resources.

3\. Apply tenant filters to all tenant-owned queries.

4\. Validate tenant ownership during record updates and deletion.

5\. Prevent cross-tenant references in related records.

6\. Validate file ownership before downloads or uploads.

7\. Include tenant context in background processing.

8\. Test unauthorized cross-tenant access.

9\. Log security-relevant access violations.

10\. Review privileged platform access separately.



### 5.4 Database-Level Protection



The database design should use appropriate constraints to prevent accidental cross-tenant relationships.



Where appropriate:



\- Use composite unique constraints involving tenant identifiers.

\- Use tenant-aware foreign keys.

\- Index tenant identifiers on frequently queried tables.

\- Consider PostgreSQL Row-Level Security (RLS) as an additional defense.

\- Ensure application connection handling safely establishes and clears tenant context.



Database-level controls must complement backend authorization rather than replace it.



### 5.5 Cross-Tenant Access



Cross-tenant access must be denied by default.



Permitted platform-level access must:



\- Require a specific platform permission.

\- Be limited to the required operation.

\- Be recorded in audit logs.

\- Avoid exposing unnecessary organization data.

\- Follow approved support and administrative procedures.



\---



## 6. Platform-Level and Tenant-Level Responsibilities



### 6.1 Platform-Level Responsibilities



The platform manages:



\- Organization provisioning.

\- Organization suspension and reactivation.

\- Platform users and internal employees.

\- Subscription plans.

\- Feature entitlements.

\- Platform-wide configuration.

\- Security policies.

\- System monitoring.

\- Global audit operations.

\- Support workflows.

\- Infrastructure and deployments.



### 6.2 Tenant-Level Responsibilities



Each organization manages:



\- Organization profile.

\- Organization users.

\- Role assignments.

\- Tournaments.

\- Team registrations.

\- Squad information.

\- Tournament fixtures.

\- Match operations.

\- Venue and pitch allocation.

\- Organization announcements.

\- Organization reports.

\- Organization-specific settings.



### 6.3 Responsibility Boundaries



Platform administrators must not automatically receive unrestricted access to every tenant's business operations merely because they administer the SaaS platform.



Privileged access should be permission-based, limited, and auditable.



Organization administrators must not access platform-level subscription administration or another organization's information unless explicitly authorized.



\---



## 7. User and Organization Membership



### 7.1 User Identity



A user account represents an individual identity that authenticates with the platform.



The same user may potentially participate in multiple organizations.



### 7.2 Organization Membership



Organization membership represents a user's relationship with a tenant.



Membership records should identify:



\- User.

\- Organization.

\- Assigned role or roles.

\- Membership state.

\- Invitation or activation information.

\- Relevant timestamps.



### 7.3 Context Selection



If a user belongs to multiple organizations, the platform should provide an authorized organization-selection workflow.



After selecting an organization, the backend must validate that the user has an active membership and the required permissions.



The selected organization must not grant access merely because its identifier appears in a request.



### 7.4 Membership Lifecycle



Memberships may follow states such as:



\- Invited.

\- Active.

\- Suspended.

\- Revoked.



The exact lifecycle rules must be defined in the organization user-management and authorization specifications.



\---



## 8. Tenant Configuration



### 8.1 Organization Settings



Each organization should be able to configure permitted settings such as:



\- Organization display name.

\- Logo and branding.

\- Contact details.

\- Default time zone.

\- Supported tournament settings.

\- Notification preferences.

\- Public visibility preferences.

\- Venue information.



### 8.2 Configuration Boundaries



Tenant configuration must not override mandatory platform security policies.



Examples of centrally controlled settings include:



\- Password security requirements.

\- Session security.

\- Tenant isolation.

\- Audit requirements.

\- Platform-level access controls.

\- Subscription entitlements.



### 8.3 Configuration Inheritance



The platform may define default values that organizations can customize where permitted.



The system should distinguish:



\- Platform defaults.

\- Organization-specific overrides.

\- Feature-entitlement restrictions.

\- Mandatory security settings.



\---



## 9. Subscription and Feature Entitlement Model



### 9.1 Subscription Overview



The SaaS platform may provide subscription plans to organizations.



Subscription management should be designed as a platform-level capability, separate from tournament registration payments.



### 9.2 Subscription Responsibilities



The platform should manage:



\- Available plans.

\- Subscription lifecycle.

\- Billing information.

\- Renewal and expiry.

\- Grace periods.

\- Payment status.

\- Organization subscription state.



### 9.3 Feature Entitlements



Feature entitlements determine which platform capabilities an organization can use.



Potential entitlement categories include:



\- Number of active tournaments.

\- Number of organization users.

\- Number of teams.

\- Advanced reporting.

\- Custom branding.

\- Additional storage.

\- Premium notifications.

\- Advanced tournament capabilities.



These are proposed capabilities and require commercial approval.



### 9.4 Enforcement



Feature entitlements must be enforced by backend services.



The frontend may hide or disable unavailable features for usability, but backend authorization must independently reject unauthorized operations.



\---



## 10. Public Access Model



### 10.1 Public Information



The platform may expose selected tournament information to unauthenticated visitors.



Examples include:



\- Published tournament details.

\- Approved fixtures.

\- Approved match results.

\- Published standings.

\- Public announcements.



### 10.2 Public Access Restrictions



Public visitors must not receive access to:



\- Private organization settings.

\- Internal user information.

\- Private team registration records.

\- Unpublished fixtures.

\- Unapproved results.

\- Internal reports.

\- Subscription information.

\- Administrative operations.



### 10.3 Publication Controls



Only authorized organization users should publish information.



Public APIs must independently validate publication state and visibility rules.



\---



## 11. Shared Application Architecture



### 11.1 Application Components



The shared application may contain:



\- Web frontend.

\- Backend API.

\- Authentication services.

\- Authorization services.

\- Organization management.

\- Tournament services.

\- Team and registration services.

\- Fixture and scheduling services.

\- Match and scoring services.

\- Standings and reporting services.

\- Notification services.

\- Background workers.

\- Database.

\- Object storage.

\- Monitoring and logging.



### 11.2 Shared Services



Common services should be reusable across organizations.



Examples include:



\- Identity management.

\- Tenant-context resolution.

\- Permission evaluation.

\- File storage abstraction.

\- Notification delivery.

\- Audit event recording.

\- Report generation.



### 11.3 Tenant-Aware Services



Business services must receive and validate tenant context when handling organization-owned resources.



A service must not depend solely on frontend-supplied organization identifiers.



\---



## 12. Scalability and Growth



### 12.1 Initial Scalability Strategy



The initial deployment should prioritize:



\- Clear service boundaries.

\- Efficient database queries.

\- Tenant-aware indexing.

\- Connection pooling.

\- Background processing for long-running operations.

\- Caching of safe, appropriately scoped data.

\- Monitoring of database and application resource usage.



### 12.2 Future Growth



As usage increases, the platform may introduce:



\- Database read replicas.

\- Dedicated background worker pools.

\- Distributed caching.

\- Separate services for high-volume operations.

\- Partitioning for large data sets.

\- Dedicated databases for selected tenants.

\- Regional infrastructure where justified.



### 12.3 Migration Considerations



Any future change to the isolation model must preserve:



\- Tenant ownership.

\- Referential integrity.

\- Authorization rules.

\- Audit history.

\- Data migration correctness.

\- API compatibility.

\- Backup and recovery capability.



\---



## 13. Security Requirements



The SaaS platform must implement:



\- Secure authentication.

\- Role-based authorization.

\- Tenant-aware access control.

\- Secure password hashing.

\- HTTPS for communication.

\- Secure session management.

\- Input validation.

\- Rate limiting.

\- Audit logging.

\- Secure file handling.

\- Protection against common web application vulnerabilities.

\- Secrets management.

\- Backup and recovery controls.



Security requirements apply to platform-level and tenant-level functionality.



\---



## 14. Operational Requirements



The platform should support:



\- Centralized application monitoring.

\- Tenant-aware operational metrics.

\- Structured application logs.

\- Error tracking.

\- Background job monitoring.

\- Database backup and restoration.

\- Controlled deployments.

\- Incident response.

\- Organization suspension and recovery.

\- Support access auditing.



Operational tools must avoid exposing private tenant information to unauthorized personnel.



\---



## 15. Testing Requirements



Multi-tenant testing must include:



### 15.1 Tenant Isolation Testing



\- Organization A cannot access Organization B's private records.

\- Organization A cannot modify Organization B's records.

\- Organization A cannot delete Organization B's records.

\- Users cannot substitute another tenant identifier to bypass authorization.

\- Cross-tenant foreign-key references are rejected.

\- Tenant-specific files cannot be accessed by another organization.



### 15.2 Role and Permission Testing



\- Organization administrators cannot perform platform-only operations.

\- Organization staff cannot exceed assigned permissions.

\- Public visitors cannot access private resources.

\- Internal employees receive only authorized platform privileges.

\- Suspended memberships cannot perform protected operations.



### 15.3 Lifecycle Testing



\- New organizations receive valid tenant identities.

\- Suspended organizations follow defined access restrictions.

\- Reactivated organizations retain valid data relationships.

\- Subscription changes correctly affect entitlements.

\- Background jobs preserve tenant context.



### 15.4 Performance Testing



\- Tenant-filtered queries perform within agreed targets.

\- One organization's activity does not unintentionally degrade other tenants.

\- Public traffic does not expose private tenant information.

\- Concurrent tournament operations maintain data integrity.



\---



## 16. Key Architecture Decisions Requiring Confirmation



The following decisions must be recorded in the project decision log:



| Decision | Proposed Direction | Confirmation Required |

|---|---|---|

| Database isolation | Shared PostgreSQL database | Yes |

| Tenant identifier | Immutable backend-generated ID | Yes |

| Tenant query enforcement | Backend tenant-scoped access | Yes |

| Database defense | Tenant-aware constraints; evaluate RLS | Yes |

| User membership | Potential multi-organization membership | Yes |

| Organization provisioning | Centralized platform workflow | Yes |

| Subscription management | Centralized platform capability | Yes |

| Feature entitlements | Backend-enforced entitlements | Yes |

| Public access | Published information only | Yes |

| Dedicated tenant databases | Future option when justified | Yes |



These are proposed architectural directions, not confirmed implementation decisions.



\---



## 17. Dependencies



This document is closely related to:



\- `TENANT\_ARCHITECTURE.md`

\- `TENANT\_LIFECYCLE\_MANAGEMENT.md`

\- `ORGANIZATION\_MANAGEMENT.md`

\- `TENANT\_DATA\_ISOLATION.md`

\- `PLATFORM\_ADMINISTRATION.md`

\- `ORGANIZATION\_USER\_MANAGEMENT.md`

\- `SUBSCRIPTION\_AND\_PLAN\_MANAGEMENT.md`

\- `FEATURE\_ENTITLEMENT\_MANAGEMENT.md`

\- `TENANT\_ONBOARDING\_AND\_OFFBOARDING.md`

\- `SYSTEM\_ARCHITECTURE.md`

\- `DATABASE\_DESIGN.md`

\- `SECURITY\_ARCHITECTURE.md`

\- `AUTHENTICATION\_AND\_AUTHORIZATION.md`



\---



## 18. Acceptance Criteria



The multi-tenant SaaS foundation is acceptable when:



1\. Multiple organizations can use the shared platform.

2\. Every organization has a unique tenant identity.

3\. Tenant-owned resources have enforceable ownership relationships.

4\. Backend services validate tenant context.

5\. Cross-tenant access is denied by default.

6\. Platform and organization responsibilities are separated.

7\. Users can access only organizations where they have valid membership.

8\. Public access is limited to explicitly published information.

9\. Subscription entitlements are enforced by backend services when enabled.

10\. Tenant isolation tests cover read, create, update, and delete operations.

11\. Audit records capture relevant privileged operations.

12\. The architecture supports future scaling without compromising tenant security.



\---



## 19. Conclusion



The multi-tenant SaaS model provides the foundation for delivering Conceptra Labs TTMS to multiple independent organizations through a centrally managed platform.



The architecture must combine shared application services with strict tenant data isolation, controlled organization membership, role-based authorization, and auditable platform administration.



Detailed tenant architecture, lifecycle management, data isolation, and subscription specifications will build upon the principles defined in this document.



\---



**Next Document:** `TENANT\_ARCHITECTURE.md`


