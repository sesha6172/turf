# Organization User Management



## 1. Introduction



### 1.1 Purpose



This document defines how user accounts, memberships, roles, permissions, invitations, and access lifecycle are managed within individual organizations in the Conceptra Labs Turf Tournament Management System (TTMS).



Organization User Management ensures that each organization can securely manage its members while maintaining strict tenant isolation and centralized platform governance.



### 1.2 Scope



This document covers:



\- Organization user accounts.

\- User invitations and onboarding.

\- Organization membership.

\- Organization-level roles.

\- Role assignment and permission management.

\- User activation and deactivation.

\- Access revocation.

\- Multiple organization memberships.

\- User profile management.

\- Security and audit requirements.

\- Administrative workflows.

\- Testing and acceptance criteria.



### 1.3 Objectives



The system must:



1\. Allow authorized organization administrators to manage organization users.

2\. Ensure users can access only organizations for which they have valid membership.

3\. Enforce role-based permissions on the backend.

4\. Support secure invitations and account activation.

5\. Allow authorized role assignment and revocation.

6\. Preserve historical records when users leave an organization.

7\. Maintain an audit trail of important membership changes.

8\. Prevent unauthorized cross-tenant access.



## 2. Organization User Management Overview



### 2.1 Definition



Organization User Management is the set of capabilities through which an organization controls the users who participate in its operations.



Users may perform activities such as:



\- Managing tournaments.

\- Registering teams.

\- Managing squads.

\- Creating fixtures.

\- Recording match events.

\- Reviewing tournament standings.

\- Publishing announcements.

\- Viewing reports.



The available activities depend on assigned roles and permissions.



### 2.2 Separation of Responsibilities



Organization user management is separate from platform user management.



| Responsibility | Platform Administration | Organization Administration |

|---|---|---|

| Manage platform administrators | Yes | No |

| Manage internal employees | Yes | No |

| Create organization memberships | Authorized oversight | Yes |

| Assign organization roles | Restricted platform support | Yes |

| Manage tournament staff | No routine responsibility | Yes |

| Manage organization access | Platform-level controls | Organization-level controls |

| Suspend entire organization | Yes | No |

| Remove organization membership | Authorized platform intervention | Yes |



Platform administrators retain authority over platform-level account and tenant lifecycle operations.



### 2.3 User and Membership Model



A user account represents an authenticated identity.



An organization membership represents that user's relationship with a particular organization.



A user may have one account and multiple organization memberships if the business rules permit it.



Each membership must be independently authorized.



## 3. User Account Structure



### 3.1 User Identity



A user account should contain:



\- Unique user identifier.

\- Full name.

\- Email address.

\- Contact number where applicable.

\- Authentication credentials or identity-provider reference.

\- Account state.

\- Account creation timestamp.

\- Last updated timestamp.

\- Email verification state where applicable.



Passwords must never be stored in plaintext.



### 3.2 Account Uniqueness



The platform must define a consistent identity policy.



Recommended baseline:



\- Each user account has a unique internal identifier.

\- Email addresses are normalized for identity matching.

\- Duplicate account creation is prevented according to the identity policy.

\- Account recovery follows secure verification procedures.



### 3.3 Account Status



User account states may include:



\- Pending verification.

\- Active.

\- Locked.

\- Suspended.

\- Deactivated.



Account status and organization membership status must be managed separately.



For example, deactivating one organization membership must not automatically deactivate the user's entire platform account.



## 4. Organization Membership



### 4.1 Membership Definition



An organization membership connects a user to an organization and defines the user's access within that tenant.



Membership records should contain:



\- Membership identifier.

\- User identifier.

\- Organization or tenant identifier.

\- Assigned role.

\- Membership state.

\- Invitation source.

\- Created timestamp.

\- Activated timestamp.

\- Revoked timestamp where applicable.



### 4.2 Membership States



The system should support:



| State | Meaning |

|---|---|

| Invited | Invitation has been sent |

| Pending Acceptance | User must accept the invitation |

| Active | Membership grants permitted access |

| Suspended | Membership access is temporarily restricted |

| Revoked | Membership has been withdrawn |

| Expired | Invitation or membership validity has ended, where applicable |



State transitions must be validated by backend business rules.



### 4.3 Membership Uniqueness



The platform must prevent unintended duplicate memberships.



A user should not have multiple active memberships for the same organization unless an explicitly approved business requirement supports it.



### 4.4 Multiple Organizations



If multiple organization memberships are supported, users must explicitly select or resolve the intended organization context.



The backend must validate that the authenticated user has an active membership in the selected organization.



A client-supplied organization identifier must never be trusted without authorization checks.



## 5. Organization User Roles



### 5.1 Organization Administrator



The Organization Administrator manages organization-level settings and user access.



Responsibilities include:



\- Inviting users.

\- Reviewing membership requests.

\- Assigning permitted organization roles.

\- Updating user membership information.

\- Suspending memberships.

\- Revoking membership.

\- Reviewing organization-level access records.

\- Maintaining appropriate access controls.



Organization Administrators must not grant platform-level privileges.



### 5.2 Organization Staff



Organization Staff assist with administrative and operational activities.



Their permissions depend on the assigned role and organization policy.



Possible responsibilities include:



\- Maintaining organization information.

\- Assisting with tournament setup.

\- Managing operational records.

\- Reviewing registrations.

\- Coordinating tournament activities.



### 5.3 Tournament Organizer



Tournament Organizers manage tournament-specific activities.



Possible permissions include:



\- Creating tournaments.

\- Configuring tournament rules.

\- Managing registration.

\- Reviewing team applications.

\- Generating fixtures.

\- Allocating venues and pitches.

\- Publishing tournament information.



Permissions may be scoped to assigned tournaments.



### 5.4 Referee or Scorekeeper



Referees and Scorekeepers record match information.



Their permissions may include:



\- Accessing assigned matches.

\- Recording match events.

\- Entering scores.

\- Recording cards and disciplinary events where supported.

\- Submitting match results.

\- Reviewing match history.



They must not receive unrestricted tournament administration permissions by default.



### 5.5 Team Manager



Team Managers manage their team's participation.



Their permissions may include:



\- Registering teams.

\- Maintaining squad information.

\- Submitting player details.

\- Managing team registration requests.

\- Viewing assigned fixtures.

\- Receiving tournament announcements.



They must not access other teams' private management information unless explicitly permitted.



### 5.6 Player



Players may access information relevant to their participation.



Possible capabilities include:



\- Viewing team information.

\- Viewing fixtures.

\- Viewing match results.

\- Viewing tournament standings.

\- Receiving relevant announcements.

\- Managing permitted personal profile information.



Player access should be limited to the relevant organization and team context.



### 5.7 Public Viewer



Public Viewers may access publicly available tournament information.



They do not require organization membership for information explicitly published for public access.



Public access must not expose private user, team, or organization information.



## 6. Role and Permission Management



### 6.1 Role-Based Access Control



The system must implement role-based access control for organization memberships.



Permissions must be evaluated on the backend.



The user interface may hide unavailable actions, but this does not replace backend authorization.



### 6.2 Permission Categories



Permissions may be grouped into:



\- Organization profile management.

\- Organization user management.

\- Tournament management.

\- Team registration management.

\- Squad management.

\- Fixture management.

\- Venue and pitch management.

\- Match operations.

\- Result approval.

\- Standings and statistics.

\- Communication management.

\- Reporting and exports.

\- Audit record viewing.



### 6.3 Permission Assignment



Organization Administrators may assign only roles they are authorized to manage.



The system must prevent users from granting themselves additional privileges.



### 6.4 Role Changes



Role changes must:



1\. Validate the requesting user's permissions.

2\. Validate the target membership.

3\. Validate the requested role.

4\. Apply the role change.

5\. Record the previous and new role.

6\. Create an audit event.

7\. Notify the affected user where appropriate.



### 6.5 Custom Roles



Custom organization roles may be considered as a future enhancement.



The initial implementation should prefer a controlled predefined role model to reduce authorization complexity.



## 7. User Invitation and Onboarding



### 7.1 Invitation Workflow



Authorized Organization Administrators may invite users to join their organization.



The workflow should include:



1\. Administrator selects the invitation function.

2\. Administrator provides the invitee's required details.

3\. Administrator selects an allowed organization role.

4\. Backend validates the administrator's permissions.

5\. Backend checks for an existing account or membership.

6\. Invitation is created.

7\. Invitation notification is sent.

8\. Invitee verifies their identity and accepts.

9\. Membership becomes active after required checks.

10\. The action is recorded in the audit log.



### 7.2 Invitation Token



Invitation tokens must be:



\- Cryptographically secure.

\- Unpredictable.

\- Single-use where appropriate.

\- Time-limited.

\- Stored securely.

\- Invalidated after acceptance, expiry, or revocation.



Raw invitation tokens must not be exposed in application logs.



### 7.3 Existing Users



If an invited email address already belongs to an existing user, the platform should link the invitation to that account through a secure process.



A new duplicate user account must not be created unnecessarily.



### 7.4 Invitation Expiry



Expired invitations must not activate memberships.



Authorized administrators may issue a replacement invitation after validating the relevant conditions.



### 7.5 Invitation Cancellation



An authorized administrator may cancel an outstanding invitation.



The cancellation must invalidate the invitation token and record the action.



## 8. User Profile Management



### 8.1 Profile Information



Users may maintain permitted profile information, such as:



\- Display name.

\- Contact number.

\- Profile photograph.

\- Preferred language where supported.



Sensitive identity and authentication information must be protected.



### 8.2 Organization-Specific Information



Organizations may maintain additional membership information where necessary.



Examples include:



\- Internal staff designation.

\- Operational responsibility.

\- Assigned tournament.

\- Team association.

\- Organization-specific contact information.



Organization-specific information must remain tenant-scoped.



### 8.3 Profile Modification



The system must validate profile changes.



Changes to sensitive information may require identity verification or additional confirmation.



### 8.4 Profile Visibility



Profile visibility must follow role-based access and privacy rules.



Public users must not automatically receive access to private contact details.



## 9. Membership Suspension and Revocation



### 9.1 Membership Suspension



Authorized administrators may temporarily suspend a membership.



Suspension may be appropriate when:



\- A user no longer requires temporary access.

\- A security concern is under investigation.

\- An internal policy requires temporary restriction.

\- An administrator needs to prevent further activity pending review.



Suspension must prevent unauthorized access through that membership.



### 9.2 Membership Revocation



Revocation permanently ends the membership relationship unless a new membership is created.



Revocation must:



\- Prevent further access through the membership.

\- Invalidate relevant active sessions or organization-scoped access.

\- Preserve historical tournament records.

\- Preserve audit references.

\- Record the reason where required.

\- Record the responsible administrator.



### 9.3 Account Deactivation



Account deactivation is different from membership revocation.



A user may lose access to one organization while retaining valid access to another organization.



### 9.4 Reinstatement



Suspended memberships may be reinstated by authorized administrators after required validation.



Revoked memberships should normally require a new invitation or explicitly approved reactivation workflow.



## 10. Access Control and Tenant Isolation



### 10.1 Tenant Context



Every organization-scoped operation must execute within a validated tenant context.



The backend must derive or validate that context using authenticated identity and active membership.



### 10.2 Cross-Tenant Restrictions



Users must not be able to access another organization's private resources by modifying:



\- URL parameters.

\- Organization identifiers.

\- Request payloads.

\- Query parameters.

\- API resource identifiers.



### 10.3 Resource-Level Authorization



Membership alone does not grant access to every resource.



The backend must also validate resource-specific permissions.



For example, a Team Manager may access their own team's management functions without receiving unrestricted access to all tournament administration functions.



### 10.4 Session and Token Handling



Organization-scoped authorization must be evaluated against current membership and account state.



Role changes, suspension, and revocation must take effect within the defined session and token invalidation policy.



### 10.5 Unauthorized Access



Unauthorized requests must return appropriate error responses without disclosing whether private resources belonging to another tenant exist.



## 11. User Management Interface Requirements



The organization administration interface should provide:



### 11.1 User Directory



\- User name.

\- Email address.

\- Organization role.

\- Membership state.

\- Invitation state.

\- Creation date.

\- Last activity where permitted.

\- Available management actions.



### 11.2 Search and Filtering



The directory should support:



\- Name search.

\- Email search.

\- Role filtering.

\- Membership state filtering.

\- Invitation state filtering.

\- Pagination.

\- Sorting.



### 11.3 User Detail View



Authorized administrators may review:



\- Basic user profile.

\- Organization membership.

\- Assigned role.

\- Membership history.

\- Relevant access events.

\- Permitted administrative actions.



### 11.4 User Management Actions



The interface may provide:



\- Invite user.

\- Resend invitation.

\- Cancel invitation.

\- Change role.

\- Suspend membership.

\- Reinstate membership.

\- Revoke membership.

\- View membership history.



Sensitive actions should require confirmation.



## 12. Notifications



The system should generate notifications for important membership events.



Examples include:



\- Invitation sent.

\- Invitation accepted.

\- Invitation expired.

\- Invitation cancelled.

\- Role changed.

\- Membership suspended.

\- Membership reinstated.

\- Membership revoked.



Notification channels may include email and in-application notifications.



Notification delivery failure must not silently create an incorrect membership state.



## 13. Audit Logging



### 13.1 Audited Activities



The system must record significant organization user management actions, including:



\- User invitations.

\- Invitation acceptance.

\- Invitation cancellation.

\- Role assignment.

\- Role changes.

\- Membership suspension.

\- Membership reinstatement.

\- Membership revocation.

\- Organization administrator changes.

\- Sensitive profile modifications.



### 13.2 Audit Record Fields



Audit records should include:



\- Event identifier.

\- Organization identifier.

\- Actor identifier.

\- Target user identifier.

\- Membership identifier.

\- Action.

\- Previous value where appropriate.

\- New value where appropriate.

\- Timestamp.

\- Outcome.

\- Reason where required.



### 13.3 Audit Access



Audit records must be visible only to authorized roles.



Organization Administrators may review relevant organization-level events, while platform security personnel may have appropriately restricted oversight.



## 14. Security Requirements



The implementation must follow these security principles:



1\. Secure authentication for all protected operations.

2\. Backend authorization for every protected endpoint.

3\. Least-privilege role assignment.

4\. Strict tenant isolation.

5\. Secure invitation token generation and validation.

6\. Password hashing using a suitable secure algorithm.

7\. Secure session and token handling.

8\. Protection against account enumeration.

9\. Rate limiting for invitation and authentication operations.

10\. Audit logging of sensitive actions.

11\. Protection of personal information.

12\. Prompt access revocation when membership ends.

13\. Secure handling of account recovery.

14\. Validation of all user-supplied input.



## 15. Data Model Requirements



The logical data model should support the following entities:



| Entity | Purpose |

|---|---|

| User | Stores platform identity |

| Organization | Represents a tenant |

| OrganizationMembership | Connects users to organizations |

| Role | Defines organization-level roles |

| Permission | Defines individual capabilities |

| RolePermission | Maps permissions to roles |

| Invitation | Stores invitation lifecycle information |

| MembershipAudit | Records membership changes |

| UserProfile | Stores permitted profile details |



Important relationships:



\- A user may have multiple organization memberships if enabled.

\- An organization may have multiple users.

\- Each membership belongs to one organization.

\- Each membership references one user.

\- Each membership has an assigned role.

\- Invitations are associated with the intended organization and invitee.

\- Historical records must remain referentially consistent.



Detailed database structures will be defined in the database design documentation.



## 16. API Requirements



Organization user management APIs should support:



| API Group | Purpose |

|---|---|

| User Directory | List and search organization users |

| Invitations | Create, resend, cancel, and accept invitations |

| Memberships | View and manage organization memberships |

| Role Management | Assign and change permitted roles |

| Profile Management | Update permitted user profile information |

| Access Management | Suspend, reinstate, or revoke membership |

| Membership Audit | Review relevant membership events |



Every API must validate:



\- Authentication.

\- Tenant context.

\- Membership state.

\- Role permissions.

\- Target resource ownership.

\- Request data.



Detailed endpoint definitions will be documented in the API specification.



## 17. Failure Handling



The system must handle:



\- Invalid invitations.

\- Expired invitation tokens.

\- Duplicate membership attempts.

\- Unauthorized role assignments.

\- Deactivated user accounts.

\- Suspended organizations.

\- Revoked memberships.

\- Notification delivery failures.

\- Concurrent membership updates.

\- Database transaction failures.



Failed operations must not leave inconsistent membership or permission records.



## 18. Testing Requirements



Testing must cover:



### 18.1 Functional Testing



\- User invitation.

\- Invitation acceptance.

\- Invitation expiry.

\- Invitation cancellation.

\- Existing user invitation.

\- Membership activation.

\- Role assignment.

\- Role modification.

\- Membership suspension.

\- Membership reinstatement.

\- Membership revocation.

\- User profile updates.



### 18.2 Authorization Testing



\- Organization Administrator permissions.

\- Organization Staff restrictions.

\- Tournament Organizer permissions.

\- Referee and Scorekeeper restrictions.

\- Team Manager restrictions.

\- Player access restrictions.

\- Public Viewer access boundaries.



### 18.3 Tenant Isolation Testing



\- Cross-tenant membership access.

\- Unauthorized organization identifier changes.

\- Cross-tenant user directory access.

\- Cross-tenant invitation manipulation.

\- Resource-level authorization.

\- Suspended membership access.

\- Revoked membership access.



### 18.4 Security Testing



\- Invitation token reuse.

\- Invitation token guessing.

\- Account enumeration.

\- Privilege escalation.

\- Session invalidation.

\- Unauthorized API calls.

\- Rate limiting.

\- Audit integrity.



## 19. Acceptance Criteria



Organization User Management is acceptable when:



1\. Authorized administrators can invite users to their organization.

2\. Invitations are securely generated and validated.

3\. Existing user accounts can join additional organizations through a secure process where supported.

4\. Memberships are linked to the correct tenant.

5\. Organization roles are assigned according to permissions.

6\. Users cannot grant themselves additional privileges.

7\. Membership suspension prevents access through that membership.

8\. Membership revocation prevents further organization access.

9\. Account deactivation and membership revocation are handled separately.

10\. Role changes are enforced by backend authorization.

11\. Tenant isolation is maintained across all user management operations.

12\. Sensitive membership actions generate audit events.

13\. Historical tournament records remain intact after membership changes.

14\. Invitation and notification failures are handled safely.

15\. All required functional and security tests pass.



## 20. Dependencies



Organization User Management depends on:



\- Authentication services.

\- User identity management.

\- Tenant architecture.

\- Tenant data isolation.

\- Organization management.

\- Platform administration.

\- Role-based access control.

\- Notification services.

\- Audit logging.

\- API infrastructure.

\- Database integrity controls.



## 21. Pending Decisions



The following decisions require confirmation:



1\. Whether a user may belong to multiple organizations.

2\. Whether email address is the primary user identity.

3\. Whether organization invitations require email verification.

4\. Whether custom organization roles are required.

5\. Whether organization administrators can assign all predefined roles.

6\. Whether membership suspension requires a recorded reason.

7\. Whether revoked memberships can be reinstated.

8\. Whether player accounts are mandatory or optional.

9\. Whether team membership and organization membership are separate relationships.

10\. Which user profile fields are visible publicly.

11\. Which notification channels are mandatory.

12\. What session invalidation policy applies after role changes and revocation.



Implementation must use secure defaults until these decisions are approved.



## 22. Future Enhancements



Potential future enhancements include:



\- Custom role creation.

\- Bulk user invitations.

\- Bulk membership updates.

\- Single sign-on integration.

\- Advanced organization access reviews.

\- Automated inactive account detection.

\- Delegated organization administration.

\- Advanced membership analytics.

\- External identity provider integration.



These enhancements must preserve tenant isolation and the existing permission model.



## 23. Related Documentation



This document is related to:



\- MULTI\_TENANT\_SAAS\_OVERVIEW.md

\- TENANT\_ARCHITECTURE.md

\- TENANT\_LIFECYCLE\_MANAGEMENT.md

\- ORGANIZATION\_MANAGEMENT.md

\- TENANT\_DATA\_ISOLATION.md

\- PLATFORM\_ADMINISTRATION.md

\- SUBSCRIPTION\_AND\_PLAN\_MANAGEMENT.md

\- FEATURE\_ENTITLEMENT\_MANAGEMENT.md

\- TENANT\_ONBOARDING\_AND\_OFFBOARDING.md

\- USER\_ROLES\_AND\_RESPONSIBILITIES.md

\- AUTHENTICATION\_AND\_AUTHORIZATION.md

\- AUTHORIZATION\_AND\_ACCESS\_CONTROL.md

\- DATA\_PRIVACY\_AND\_PROTECTION.md

\- API\_SPECIFICATION.md



\---



**Next Document:** SUBSCRIPTION\_AND\_PLAN\_MANAGEMENT.md


