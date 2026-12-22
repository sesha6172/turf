# User Journeys



## 1. Introduction



### 1.1 Purpose



This document describes the journeys different users follow while interacting with the Conceptra Labs Turf Tournament Management System (TTMS).



It explains how users discover, access, and complete important activities across the platform, from organization onboarding to tournament operations and public information access.



### 1.2 Scope



This document covers the journeys of:



\- Platform Administrators.

\- Internal Platform Employees.

\- Organization Administrators.

\- Organization Staff.

\- Tournament Organizers.

\- Referees and Scorekeepers.

\- Team Managers.

\- Players.

\- Public Viewers.



### 1.3 Objectives



\- Understand how each user interacts with the platform.

\- Identify the sequence of activities performed by each role.

\- Define user interactions and system responses.

\- Identify dependencies between different user journeys.

\- Highlight authorization and validation requirements.

\- Support future UI/UX design and implementation.



## 2. User Journey Principles



All user journeys must follow these principles:



1\. Users should be able to complete their assigned tasks through clear workflows.

2\. Navigation and available actions must reflect the user's permissions.

3\. Organization data must remain isolated.

4\. Users must receive clear feedback after completing an action.

5\. Required information must be validated before submission.

6\. Important actions must be recorded where auditability is required.

7\. Errors must provide useful guidance without exposing sensitive system information.

8\. Critical operations must support appropriate confirmation and review.

9\. Public users must only access published information.

10\. Journeys must work across supported desktop, tablet, and mobile web devices.



## 3. Platform Administrator Journey



### 3.1 Objective



Enable the Platform Administrator to establish, configure, and manage customer organizations on the SaaS platform.



### 3.2 Journey Flow



1\. Platform Administrator opens the platform administration portal.

2\. Administrator authenticates.

3\. System validates credentials and platform-level permissions.

4\. Administrator accesses the platform dashboard.

5\. Administrator reviews organization and platform information.

6\. Administrator creates a new customer organization.

7\. Administrator enters organization details.

8\. System validates the submitted information.

9\. Administrator configures the organization's initial settings and subscription.

10\. System provisions the organization.

11\. Administrator activates the organization.

12\. Administrator invites or creates the initial Organization Administrator.

13\. Organization Administrator receives an invitation.

14\. Administrator monitors the organization's onboarding progress.



### 3.3 Expected System Behaviour



\- Only authorized platform users can access administration functions.

\- Organization records must have unique identifiers.

\- Organization provisioning must initialize the required tenant configuration.

\- Subscription and feature entitlements must be applied.

\- Administrative actions must be recorded.

\- Failed provisioning must produce an actionable error.



### 3.4 Success Outcome



The customer organization is created, provisioned, activated, and ready for onboarding.



## 4. Internal Platform Employee Journey



### 4.1 Objective



Enable internal employees to perform authorized support and operational activities.



### 4.2 Journey Flow



1\. Employee receives an authorized account or invitation.

2\. Employee signs in.

3\. System verifies employee identity and assigned permissions.

4\. Employee opens the internal support dashboard.

5\. Employee reviews assigned support requests or operational tasks.

6\. Employee selects a customer issue.

7\. Employee reviews the information available to their role.

8\. Employee investigates the issue.

9\. Employee records findings and actions.

10\. Employee resolves or escalates the issue.

11\. System records the activity.



### 4.3 Expected System Behaviour



\- Employees must only access functions granted to their roles.

\- Customer information must not be exposed without authorization.

\- Sensitive support access must be controlled and auditable.

\- Escalated issues must retain their history.



### 4.4 Success Outcome



The employee resolves or properly escalates the assigned issue.



## 5. Organization Administrator Journey



### 5.1 Objective



Enable a customer organization to manage its profile, users, and tournament operations.



### 5.2 Journey Flow



1\. Organization Administrator receives an invitation.

2\. Administrator opens the invitation.

3\. Administrator creates or activates their account.

4\. Administrator verifies their identity as required.

5\. Administrator signs in.

6\. System identifies the user's organization membership.

7\. Administrator accesses the organization dashboard.

8\. Administrator reviews organization settings.

9\. Administrator updates permitted organization information.

10\. Administrator invites organization staff.

11\. Administrator assigns appropriate roles.

12\. Administrator reviews organization activity and usage.

13\. Administrator accesses available organization features.



### 5.3 Expected System Behaviour



\- The user must belong to the correct organization.

\- Organization settings must be editable only by authorized users.

\- Invitations must be validated and expire according to security policy.

\- Role assignments must respect permission boundaries.

\- Organization data must remain isolated from other tenants.



### 5.4 Success Outcome



The organization is configured and its authorized users are ready to perform their responsibilities.



## 6. Organization Staff Journey



### 6.1 Objective



Enable organization staff to support permitted administrative and tournament activities.



### 6.2 Journey Flow



1\. Staff member receives an invitation.

2\. Staff member activates their account.

3\. Staff member signs in.

4\. System loads the assigned organization and permissions.

5\. Staff member opens the organization dashboard.

6\. Staff member views assigned responsibilities.

7\. Staff member performs permitted tasks.

8\. Staff member updates relevant records.

9\. System validates changes.

10\. Staff member reviews the result of the operation.



### 6.3 Expected System Behaviour



\- Staff members must only access assigned functions.

\- Unauthorized actions must be rejected.

\- Changes must be validated and recorded where required.



### 6.4 Success Outcome



Organization tasks are completed within the staff member's assigned permissions.



## 7. Tournament Organizer Journey



### 7.1 Objective



Enable Tournament Organizers to create, configure, publish, and manage tournaments.



### 7.2 Journey Flow



1\. Organizer signs in.

2\. System verifies the organizer's organization membership and permissions.

3\. Organizer opens the tournament dashboard.

4\. Organizer selects the option to create a tournament.

5\. Organizer enters tournament details.

6\. Organizer configures the sport and tournament format.

7\. Organizer defines registration rules and deadlines.

8\. Organizer configures tournament stages and applicable rules.

9\. Organizer configures venues and available pitches.

10\. Organizer saves the tournament as a draft.

11\. Organizer reviews tournament configuration.

12\. Organizer publishes the tournament when ready.

13\. System makes the permitted tournament information available.

14\. Organizer monitors registrations.

15\. Organizer reviews and processes team applications.

16\. Organizer approves or rejects applications according to the configured process.

17\. Organizer generates fixtures when registration and eligibility conditions are satisfied.

18\. Organizer reviews fixture validity.

19\. Organizer publishes the schedule.

20\. Organizer monitors match progress.

21\. Organizer reviews submitted results.

22\. Organizer approves results when authorized.

23\. Organizer monitors standings and tournament completion.

24\. Organizer generates reports.



### 7.3 Expected System Behaviour



\- Tournament creation must enforce required fields.

\- Tournament format must determine the applicable fixture workflow.

\- Only eligible teams may enter fixtures.

\- Scheduling must detect applicable team, venue, and pitch conflicts.

\- Published changes must follow appropriate validation and authorization.

\- Result approval must follow the configured permission model.

\- Published tournament information must be available to permitted viewers.



### 7.4 Success Outcome



The tournament is successfully created, published, conducted, and completed with accurate records.



## 8. Referee / Scorekeeper Journey



### 8.1 Objective



Enable match officials to record match events and submit results accurately.



### 8.2 Journey Flow



1\. Referee or Scorekeeper signs in.

2\. System verifies the assigned role and permissions.

3\. User opens the match assignment dashboard.

4\. User views assigned matches.

5\. User selects an assigned match.

6\. User reviews the match details.

7\. User records match commencement where supported.

8\. User records goals, points, penalties, cards, or other supported match events according to the selected sport.

9\. User updates the match score.

10\. User records match completion.

11\. User reviews the match summary.

12\. User submits the match result.

13\. System validates the submitted result.

14\. Result enters the configured review or approval process.

15\. Authorized personnel review and approve the result.



### 8.3 Expected System Behaviour



\- Officials must only access authorized matches.

\- Match events must be validated.

\- Score changes must maintain event and result consistency.

\- Submitted results must be traceable.

\- Result corrections must follow an authorized process.

\- Only approved results may affect official standings where approval is required.



### 8.4 Success Outcome



Match information and results are recorded and submitted for the required approval process.



## 9. Team Manager Journey



### 9.1 Objective



Enable Team Managers to register teams and manage squad information.



### 9.2 Journey Flow



1\. Team Manager opens the platform.

2\. Team Manager signs in or creates an account.

3\. System verifies the account.

4\. Team Manager views available tournaments.

5\. Team Manager selects a tournament.

6\. Team Manager reviews tournament rules and eligibility criteria.

7\. Team Manager chooses to register a team.

8\. Team Manager enters team information.

9\. Team Manager adds squad members.

10\. Team Manager provides required supporting information.

11\. Team Manager reviews the application.

12\. Team Manager submits registration.

13\. System validates required information.

14\. System records the application.

15\. Team Manager views registration status.

16\. Organizer reviews the application.

17\. Team Manager receives the approval, rejection, or additional-information request.

18\. Team Manager completes any required corrections.

19\. Once approved, Team Manager views tournament fixtures and schedules.

20\. Team Manager monitors team match results and announcements.



### 9.3 Expected System Behaviour



\- Duplicate or invalid registrations must be handled appropriately.

\- Required player information must be validated.

\- Team Managers must only manage their assigned teams.

\- Registration status must be visible to authorized users.

\- Only approved teams may enter official fixtures.

\- Changes to submitted registrations must follow applicable rules.



### 9.4 Success Outcome



The team is successfully registered, reviewed, and approved for tournament participation.



## 10. Player Journey



### 10.1 Objective



Enable Players to access their permitted personal, team, and tournament information.



### 10.2 Journey Flow



1\. Player receives an invitation or registration request where applicable.

2\. Player creates or activates an account if required.

3\. Player signs in.

4\. System verifies the account and associated team membership.

5\. Player opens the personal dashboard.

6\. Player reviews personal information.

7\. Player views team details.

8\. Player views tournament participation information.

9\. Player checks match fixtures and schedules.

10\. Player views match results.

11\. Player receives relevant announcements.

12\. Player updates permitted personal information.



### 10.3 Expected System Behaviour



\- Players must only access permitted personal information.

\- Team membership must be verified.

\- Sensitive information must not be publicly exposed.

\- Player access must follow organization and tournament rules.



### 10.4 Success Outcome



Players can access accurate information about their team and tournament participation.



## 11. Public Viewer Journey



### 11.1 Objective



Enable visitors to access published tournament information without requiring administrative permissions.



### 11.2 Journey Flow



1\. Visitor opens the public tournament website.

2\. System displays published tournaments.

3\. Visitor selects a tournament.

4\. System displays permitted tournament information.

5\. Visitor views tournament details.

6\. Visitor opens the fixtures section.

7\. Visitor checks match schedules.

8\. Visitor views published match results.

9\. Visitor views standings and statistics.

10\. Visitor views permitted team information.

11\. Visitor checks public announcements.



### 11.3 Expected System Behaviour



\- Public pages must be read-only.

\- Only published information must be displayed.

\- Private organization information must remain inaccessible.

\- Unpublished and confidential records must not be exposed.

\- Public pages must work on supported mobile and desktop browsers.



### 11.4 Success Outcome



Visitors can easily find accurate, published tournament information.



## 12. Cross-Role User Journeys



### 12.1 Organization Onboarding



1\. Platform Administrator creates an organization.

2\. System provisions the tenant.

3\. Organization Administrator receives an invitation.

4\. Organization Administrator activates the account.

5\. Organization Administrator configures the organization.

6\. Organization Administrator invites staff.

7\. Staff members receive assigned permissions.

8\. Organization becomes operational.



### 12.2 Tournament Registration and Approval



1\. Tournament Organizer creates and publishes a tournament.

2\. Team Manager views the tournament.

3\. Team Manager submits a registration application.

4\. System validates the application.

5\. Organizer reviews the application.

6\. Organizer approves or rejects the application.

7\. System updates registration status.

8\. Team Manager receives the result.

9\. Approved team becomes eligible for fixture generation.



### 12.3 Fixture Generation and Publication



1\. Organizer confirms eligible teams.

2\. Organizer selects the tournament format.

3\. System generates fixtures.

4\. System validates fixture constraints.

5\. Organizer reviews generated fixtures.

6\. Organizer resolves any scheduling issues.

7\. Organizer publishes the fixtures.

8\. Teams and public viewers access permitted schedules.



### 12.4 Match Result Processing



1\. Referee or Scorekeeper opens an assigned match.

2\. Official records match events.

3\. Official submits the result.

4\. System validates the result.

5\. Authorized organizer reviews the result.

6\. Organizer approves or returns the result for correction.

7\. System updates the official match status.

8\. Standings and statistics are recalculated when appropriate.

9\. Public viewers access published results.



### 12.5 Published Result Correction



1\. An authorized user identifies an incorrect published result.

2\. User submits a correction request with a reason.

3\. System records the request.

4\. Authorized personnel review the request.

5\. The correction is approved or rejected.

6\. If approved, the result is updated.

7\. Relevant standings and statistics are recalculated.

8\. The original value and correction history remain auditable.



## 13. Error and Exception Journeys



The system must handle common exceptions across user journeys.



### 13.1 Authentication Failure



\- User enters invalid credentials.

\- System rejects authentication.

\- System displays a safe error message.

\- User may retry or use the account recovery process.



### 13.2 Unauthorized Access



\- User attempts to access a restricted resource.

\- System validates permissions.

\- System rejects the request.

\- The event may be recorded for security monitoring.



### 13.3 Tenant Access Violation



\- User attempts to access another organization's data.

\- Backend verifies tenant membership.

\- System denies access.

\- Security monitoring records the event where appropriate.



### 13.4 Invalid Team Registration



\- Team Manager submits incomplete or invalid information.

\- System validates the application.

\- System identifies missing or invalid fields.

\- Team Manager corrects the information.

\- Application is submitted again.



### 13.5 Fixture Generation Failure



\- Organizer requests fixture generation.

\- System evaluates team eligibility and scheduling constraints.

\- System identifies invalid configuration or conflicts.

\- System explains the issue.

\- Organizer corrects the configuration and retries.



### 13.6 Match Result Validation Failure



\- Official submits a result.

\- System identifies invalid or inconsistent information.

\- Submission is rejected or returned for correction.

\- Official reviews and corrects the information.



## 14. User Journey Dependencies



| Journey | Depends On |

|---|---|

| Organization onboarding | Platform administration and tenant provisioning |

| Organization administration | Account authentication and tenant membership |

| Tournament creation | Organization permissions |

| Team registration | Published tournament and registration rules |

| Registration approval | Valid team application |

| Fixture generation | Approved and eligible teams |

| Match operations | Published fixtures and match assignments |

| Result approval | Submitted match result and authorized reviewer |

| Standings calculation | Valid approved results |

| Public viewing | Published tournament information |



## 15. UI/UX Implications



The journeys establish the following design expectations:



\- Separate dashboards based on user responsibilities.

\- Clear navigation for platform and organization administration.

\- Simple tournament creation and configuration workflows.

\- Guided team registration.

\- Clear registration status indicators.

\- Easy-to-use fixture and schedule views.

\- Efficient match score entry.

\- Clear result approval and correction workflows.

\- Responsive public tournament pages.

\- Consistent validation and error messages.

\- Accessible controls and readable information.



## 16. Acceptance Considerations



The user journeys should be validated through functional and end-to-end testing.



Important validation scenarios include:



\- Platform Administrator can provision an organization.

\- Organization Administrator can manage authorized users.

\- Organization users cannot access unrelated tenants.

\- Tournament Organizer can create and publish a tournament.

\- Team Manager can submit a team registration.

\- Organizer can approve or reject registrations.

\- Only approved teams enter official fixtures.

\- Fixture generation validates applicable scheduling constraints.

\- Referee can submit results for assigned matches.

\- Unauthorized users cannot approve results.

\- Only approved results affect official standings when approval is required.

\- Published result corrections maintain an audit history.

\- Public viewers cannot access private records.

\- Critical journeys work on supported mobile browsers.



## 17. Related Documents



\- BUSINESS\_REQUIREMENTS.md

\- STAKEHOLDER\_ANALYSIS.md

\- USER\_ROLES\_AND\_RESPONSIBILITIES.md

\- BUSINESS\_WORKFLOWS.md

\- BUSINESS\_RULES.md

\- FUNCTIONAL\_REQUIREMENTS.md

\- ACCEPTANCE\_CRITERIA.md

\- SCREEN\_SPECIFICATIONS.md

\- USER\_FLOW\_DIAGRAMS.md



\---



**Next Document:** BUSINESS\_WORKFLOWS.md


