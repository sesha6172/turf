# User Roles and Responsibilities



## 1. Introduction



### 1.1 Purpose



This document defines the user roles, responsibilities, access boundaries, and permission requirements for the Conceptra Labs Turf Tournament Management System (TTMS).



It establishes how different categories of users interact with the platform and identifies the operations each role is permitted to perform.



The document provides a foundation for authentication, authorization, role-based access control (RBAC), tenant isolation, API security, and application navigation.



### 1.2 Scope



This document covers:



\- Platform-level roles.

\- Organization-level roles.

\- Tournament-level roles.

\- Team-level roles.

\- Public access roles.

\- Role hierarchy and responsibilities.

\- Permission management.

\- Access boundaries.

\- Role assignment and lifecycle.

\- Security requirements.



## 2. Role Management Principles



The platform shall follow these principles:



1\. Every authenticated user must have a unique identity.

2\. Access must be granted according to assigned roles and permissions.

3\. Platform-level and organization-level access must remain distinct.

4\. Organization users must operate within their authorized organization context.

5\. Users must not access another organization's private data without explicit authorization.

6\. Tournament-level permissions must be limited to authorized tournaments.

7\. Team-level permissions must be limited to the user's authorized team.

8\. Public viewers must have read-only access to published information.

9\. Sensitive administrative actions must be auditable.

10\. Role assignments and permission changes must be controlled.



## 3. Role Hierarchy



The platform uses a logical hierarchy of access scopes.



```text

Conceptra Labs SaaS Platform

â”‚

â”œâ”€â”€ Platform-Level Access

â”‚   â”œâ”€â”€ Platform Administrator

â”‚   â””â”€â”€ Internal Platform Employee

â”‚

â”œâ”€â”€ Organization-Level Access

â”‚   â”œâ”€â”€ Organization Administrator

â”‚   â””â”€â”€ Organization Staff

â”‚

â”œâ”€â”€ Tournament-Level Access

â”‚   â”œâ”€â”€ Tournament Organizer

â”‚   â””â”€â”€ Referee / Scorekeeper

â”‚

â”œâ”€â”€ Team-Level Access

â”‚   â”œâ”€â”€ Team Manager

â”‚   â””â”€â”€ Player

â”‚

â””â”€â”€ Public Access

&#x20;   â””â”€â”€ Public Viewer

```



This hierarchy represents access scope and does not mean that one role automatically inherits every permission of another role.



Actual access must be determined by assigned permissions and resource relationships.



## 4. Platform-Level Roles



### 4.1 Platform Administrator



**Role Description**



The Platform Administrator is responsible for centralized SaaS administration across the platform.



**Primary Responsibilities**



\- Create and manage organizations.

\- Activate and suspend organizations.

\- Manage organization lifecycle operations.

\- Assign platform-level administrative roles.

\- Manage platform configurations.

\- Manage subscription plans when supported.

\- Configure organization feature entitlements.

\- Monitor platform-level operational information.

\- Review platform audit records.

\- Coordinate platform-level incidents.



**Access Scope**



Platform-wide administrative scope, subject to explicit permissions.



**Key Permissions**



| Permission | Access |

|---|---|

| View platform dashboard | Allowed |

| Create organization | Allowed |

| View organizations | Allowed |

| Update organization | Allowed |

| Activate organization | Allowed |

| Suspend organization | Allowed |

| Manage platform roles | Restricted |

| Manage subscriptions | If enabled |

| Manage feature entitlements | If enabled |

| View platform audit records | Allowed |

| Manage organization tournaments | Not automatic |

| Modify match results | Not automatic |



Platform administration must not automatically provide unrestricted access to private tournament or participant information.



### 4.2 Internal Platform Employee



**Role Description**



An internal employee who performs assigned platform support and operational responsibilities.



**Primary Responsibilities**



\- Assist with organization onboarding.

\- Handle customer support requests.

\- Investigate operational issues.

\- Assist with account-related problems.

\- Monitor assigned operational activities.

\- Escalate technical and security incidents.



**Access Scope**



Limited to explicitly assigned platform functions.



**Key Permissions**



| Permission | Access |

|---|---|

| View assigned support information | Allowed |

| Assist organization onboarding | If authorized |

| View organization basic details | If authorized |

| Modify platform configuration | Restricted |

| Manage platform administrators | Not allowed by default |

| Access private organization data | Not allowed by default |

| View assigned audit information | If authorized |



Internal employees must receive only the permissions required for their assigned duties.



## 5. Organization-Level Roles



### 5.1 Organization Administrator



**Role Description**



The Organization Administrator manages users, settings, and operational access within an assigned organization.



**Primary Responsibilities**



\- Manage organization profile information.

\- Invite and manage organization users.

\- Assign organization-level roles.

\- Manage organization settings.

\- Assign tournament organizers.

\- Monitor organization-level activities.

\- Coordinate with platform support.



**Access Scope**



Restricted to the assigned organization.



**Key Permissions**



| Permission | Access |

|---|---|

| View organization dashboard | Allowed |

| Update organization profile | Allowed |

| Invite organization users | Allowed |

| Manage organization users | Allowed |

| Assign organization roles | According to policy |

| Create tournaments | If authorized |

| View organization tournaments | Allowed |

| Manage subscription | If enabled and authorized |

| Manage platform organizations | Not allowed |

| Access another organization | Not allowed |



An Organization Administrator cannot grant themselves platform-level privileges.



### 5.2 Organization Staff



**Role Description**



Organization Staff are users who support organization operations without requiring full administrator privileges.



**Primary Responsibilities**



\- Assist with organization activities.

\- Support tournament operations.

\- Manage assigned administrative tasks.

\- Assist with participant communication.

\- Maintain assigned operational records.



**Access Scope**



Restricted to the assigned organization and explicitly granted permissions.



**Key Permissions**



Permissions are configurable according to assigned duties.



Organization Staff must not automatically receive organization administrator privileges.



## 6. Tournament-Level Roles



### 6.1 Tournament Organizer



**Role Description**



The Tournament Organizer is responsible for creating, configuring, and managing tournaments within an assigned organization.



**Primary Responsibilities**



\- Create tournaments.

\- Configure tournament details.

\- Define tournament formats.

\- Configure registration rules.

\- Review team registrations.

\- Approve or reject teams.

\- Generate fixtures.

\- Schedule matches.

\- Allocate venues and pitches.

\- Publish tournament information.

\- Manage tournament announcements.

\- Monitor tournament progress.

\- Review match results.

\- Initiate authorized result corrections.



**Access Scope**



Restricted to assigned organizations and authorized tournaments.



**Key Permissions**



| Permission | Access |

|---|---|

| Create tournament | Allowed |

| Update tournament details | Allowed |

| Configure tournament rules | Allowed |

| Open and close registration | Allowed |

| View team registrations | Allowed |

| Approve or reject teams | Allowed |

| Generate fixtures | Allowed |

| Schedule matches | Allowed |

| Allocate pitches | Allowed |

| Publish fixtures | Allowed |

| Publish announcements | Allowed |

| View standings | Allowed |

| Approve results | According to configured policy |

| Correct published results | Restricted and auditable |

| Manage platform subscriptions | Not allowed |

| Access another organization | Not allowed |



The system must support separation of duties where required, particularly for match result approval and correction.



### 6.2 Referee / Scorekeeper



**Role Description**



The Referee or Scorekeeper records match information and submits results for the tournaments to which they are assigned.



**Primary Responsibilities**



\- View assigned matches.

\- Review match details.

\- Record match events.

\- Update match scores.

\- Record relevant match information.

\- Submit match results.

\- Report match-related issues.



**Access Scope**



Restricted to explicitly assigned matches and their permitted tournament context.



**Key Permissions**



| Permission | Access |

|---|---|

| View assigned matches | Allowed |

| View match details | Allowed |

| Record match events | Allowed |

| Update scores during authorized match operations | Allowed |

| Submit match result | Allowed |

| Modify submitted result | According to workflow |

| Approve own result | Not allowed by default |

| Modify tournament rules | Not allowed |

| Generate fixtures | Not allowed |

| Manage teams | Not allowed |

| Access unrelated matches | Not allowed |



Result approval and correction must follow the tournament's configured workflow.



## 7. Team-Level Roles



### 7.1 Team Manager



**Role Description**



The Team Manager represents a team and manages its participation in tournaments.



**Primary Responsibilities**



\- Register a team.

\- Submit team details.

\- Add player information.

\- Maintain squad information.

\- Submit required registration details.

\- View registration status.

\- Review fixtures.

\- View match schedules.

\- Track results and standings.

\- Receive tournament announcements.



**Access Scope**



Restricted to teams the user is authorized to manage.



**Key Permissions**



| Permission | Access |

|---|---|

| Register a team | Allowed |

| Update own team details | According to registration state |

| Add players | According to tournament rules |

| Update squad information | According to tournament rules |

| Submit registration | Allowed |

| View registration status | Allowed |

| View fixtures | Allowed |

| View match results | Allowed |

| View standings | Allowed |

| Approve own team registration | Not allowed |

| Modify another team | Not allowed |

| Change official match scores | Not allowed |



### 7.2 Player



**Role Description**



A Player is an individual participating in a tournament as part of a registered team.



**Primary Responsibilities**



\- Provide required player information.

\- Participate in assigned team activities.

\- Follow tournament rules.

\- Review relevant tournament information.



**Access Scope**



Restricted to the player's authorized team and permitted tournament information.



**Key Permissions**



| Permission | Access |

|---|---|

| View own player profile | If enabled |

| View team information | If authorized |

| View tournament details | Allowed |

| View fixtures | Allowed |

| View match results | Allowed |

| View standings | Allowed |

| Modify team registration | Not allowed by default |

| Approve team registration | Not allowed |

| Record official match scores | Not allowed |

| Manage tournament settings | Not allowed |



Player accounts and authentication requirements may be finalized during detailed product planning.



## 8. Public Role



### 8.1 Public Viewer



**Role Description**



A Public Viewer accesses tournament information that has been intentionally made available to the public.



Authentication is not required for basic public viewing unless a future feature introduces a specific access requirement.



**Primary Responsibilities**



\- View published tournament information.

\- View participating teams where public access is enabled.

\- View published fixtures.

\- View match results.

\- View tournament standings.

\- Read public announcements.



**Access Scope**



Publicly published information only.



**Key Permissions**



| Permission | Access |

|---|---|

| View public tournament details | Allowed |

| View published teams | If enabled |

| View published fixtures | Allowed |

| View published results | Allowed |

| View public standings | Allowed |

| View public announcements | Allowed |

| Register a team | Not allowed without authenticated workflow |

| Modify tournament information | Not allowed |

| View private player information | Not allowed |

| View administrative information | Not allowed |



## 9. Role and Permission Matrix



The following matrix defines the proposed default access model.



| Operation | Platform Admin | Org Admin | Organizer | Referee | Team Manager | Player | Public |

|---|---|---|---|---|---|---|---|

| Manage organizations | Yes | No | No | No | No | No | No |

| Manage organization users | Platform scope | Own organization | No | No | No | No | No |

| Create tournaments | Not automatic | If authorized | Yes | No | No | No | No |

| Configure tournament rules | Not automatic | If authorized | Yes | No | No | No | No |

| Register teams | Not automatic | If authorized | No | No | Yes | No | No |

| Approve teams | Not automatic | If authorized | Yes | No | No | No | No |

| Generate fixtures | Not automatic | If authorized | Yes | No | No | No | No |

| Schedule matches | Not automatic | If authorized | Yes | No | No | No | No |

| Record match scores | Not automatic | No | According to policy | Assigned matches | No | No | No |

| Approve match results | Not automatic | If authorized | According to policy | No by default | No | No | No |

| View standings | If authorized | Yes | Yes | Assigned context | Public or tournament scope | Public or tournament scope | Public |

| Publish announcements | Platform announcements only | If authorized | Yes | No | No | No | No |

| View public information | Yes | Yes | Yes | Yes | Yes | Yes | Yes |



**Important:** The matrix describes default role expectations, not unrestricted permissions. Every operation must also validate the user's organization, resource ownership, assignment, and relevant workflow state.



## 10. Role Assignment and Management



### 10.1 Initial Role Assignment



\- Platform-level roles must be assigned through authorized platform administration.

\- Organization administrators must be assigned to a specific organization.

\- Organization users must be associated with their organization.

\- Tournament organizers must be assigned appropriate tournament management permissions.

\- Referees and scorekeepers must receive match assignments or equivalent authorization.

\- Team managers must be associated with the teams they manage.

\- Player associations must be maintained through approved team and player workflows.



### 10.2 Role Changes



Role changes must:



1\. Be initiated by an authorized user.

2\. Validate the authority of the user performing the change.

3\. Confirm the target user's organizational context.

4\. Apply the approved role and permission changes.

5\. Record important changes in the audit log.

6\. Prevent unauthorized privilege escalation.



### 10.3 Role Revocation



When a user's role or access is revoked:



\- Related permissions must no longer be effective.

\- Active access must be invalidated according to the authentication design.

\- Relevant assignments must be reviewed.

\- Important revocation actions must be auditable.



### 10.4 Multiple Roles



A user may require more than one role when business responsibilities overlap.



The system may support multiple role assignments, provided that:



\- Each assignment has a defined scope.

\- Permissions are evaluated for the requested resource.

\- Organization boundaries remain enforced.

\- Conflicting permissions are handled through explicit policies.

\- Sensitive actions follow separation-of-duties requirements.



## 11. Authorization Requirements



The authorization system must enforce the following requirements.



### 11.1 Authentication Before Protected Access



Protected operations must require a valid authenticated identity.



### 11.2 Role-Based Authorization



The backend must validate the user's assigned role and permissions before executing protected operations.



### 11.3 Tenant Context Validation



Organization-scoped requests must validate the user's authorized organization context.



### 11.4 Resource-Level Authorization



Access must be checked against the specific organization, tournament, match, or team being requested.



### 11.5 Server-Side Enforcement



Authorization must be enforced on the backend. Hiding frontend buttons or navigation items is not sufficient security.



### 11.6 Least Privilege



Users must receive only the permissions required to perform their responsibilities.



### 11.7 Auditability



Sensitive role assignments, permission changes, and administrative actions must be recorded.



## 12. Separation of Duties



The system should support separation of duties for sensitive operations.



Examples include:



\- A referee submitting a match result while an authorized organizer or official approves it.

\- A team manager submitting registration while an organizer approves it.

\- A user requesting a privileged role change while an authorized administrator approves it.

\- Result corrections requiring explicit authorization and an audit record.



The exact approval workflows must be configurable or confirmed during product requirements finalization.



## 13. Role Lifecycle



The expected role lifecycle is:



```text

User Identity Created

&#x20;       |

&#x20;       v

Organization / Resource Association

&#x20;       |

&#x20;       v

Role Assigned

&#x20;       |

&#x20;       v

Permissions Evaluated

&#x20;       |

&#x20;       v

User Performs Authorized Operations

&#x20;       |

&#x20;       v

Role Updated or Revoked

&#x20;       |

&#x20;       v

Access Revalidated

```



Role lifecycle management must remain consistent with account status, organization status, and resource assignments.



## 14. Security and Privacy Considerations



The following security controls apply to role management:



1\. Roles must not be treated as a substitute for resource-level authorization.

2\. Organization context must be validated on the backend.

3\. Platform administrators must use privileged access carefully.

4\. Internal employees must receive limited permissions.

5\. Team managers must not modify other teams' private information.

6\. Referees must not access unrelated match operations.

7\. Public endpoints must expose only approved information.

8\. Sensitive administrative actions must be logged.

9\. Privilege escalation must be prevented.

10\. Role and permission changes must take effect consistently.



## 15. Future Role Extensions



The platform may introduce additional roles in future phases, including:



\- Venue Manager.

\- Tournament Auditor.

\- Finance Administrator.

\- Subscription Manager.

\- Customer Support Specialist.

\- Regional Tournament Coordinator.

\- Federation Administrator.

\- Analytics Viewer.



These roles must be introduced only after their business responsibilities and permission boundaries are defined.



## 16. Related Documents



\- BUSINESS\_REQUIREMENTS.md

\- STAKEHOLDER\_ANALYSIS.md

\- USER\_JOURNEYS.md

\- BUSINESS\_WORKFLOWS.md

\- BUSINESS\_RULES.md

\- MULTI\_TENANT\_SAAS\_OVERVIEW.md

\- TENANT\_DATA\_ISOLATION.md

\- AUTHORIZATION\_AND\_ACCESS\_CONTROL.md

\- AUTHENTICATION\_SECURITY.md

\- SECURITY\_ARCHITECTURE.md



## 17. Next Document



**USER\_JOURNEYS.md**


