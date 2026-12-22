# Subscription and Plan Management



## 1. Introduction



### 1.1 Purpose



This document defines the subscription model, subscription plans, billing-related capabilities, subscription lifecycle, plan assignment, usage limits, and administrative controls for the Conceptra Labs Turf Tournament Management System (TTMS).



The subscription system governs how tenant organizations access SaaS services based on their assigned plans and applicable entitlements.



### 1.2 Scope



This document covers:



\- SaaS subscription model.

\- Subscription plans and pricing configuration.

\- Organization subscription assignment.

\- Trial subscriptions.

\- Subscription lifecycle and state transitions.

\- Plan upgrades and downgrades.

\- Subscription renewals and expiration.

\- Usage limits and quotas.

\- Billing and payment integration considerations.

\- Subscription notifications.

\- Administrative management.

\- Security, audit, and testing requirements.



### 1.3 Objectives



The subscription system must:



1\. Support configurable SaaS subscription plans.

2\. Associate subscriptions with the correct tenant organization.

3\. Enforce plan-based feature and usage limits.

4\. Support trial, active, expired, and cancelled subscriptions.

5\. Provide controlled plan changes.

6\. Maintain accurate subscription history.

7\. Support future billing provider integration.

8\. Prevent unauthorized subscription modifications.

9\. Maintain tenant data when subscriptions change.

10\. Provide clear subscription information to organization administrators.



## 2. Subscription Model Overview



### 2.1 Definition



A subscription represents an organization's commercial or approved access arrangement with Conceptra Labs.



It determines the plan under which the organization can use the platform.



A subscription may define:



\- Selected plan.

\- Subscription period.

\- Billing interval.

\- Subscription status.

\- Feature entitlements.

\- Usage limits.

\- Trial conditions.

\- Renewal information.



### 2.2 Subscription Ownership



Each tenant subscription must belong to exactly one organization.



An organization must not access or modify another organization's subscription information.



Platform administrators may manage subscriptions through authorized platform-level administrative capabilities.



### 2.3 Subscription and Tenant Lifecycle



Tenant lifecycle and subscription lifecycle are related but separate.



For example:



\- A tenant may remain provisioned while its subscription expires.

\- A subscription may be cancelled while tenant data remains retained.

\- A suspended tenant may have an otherwise active subscription.

\- An organization may complete onboarding before a paid subscription begins.



The system must define how these states interact.



### 2.4 Subscription Architecture



The subscription module should integrate with:



\- Tenant management.

\- Organization management.

\- Platform administration.

\- Feature entitlement management.

\- Usage tracking.

\- Notification services.

\- Payment provider integrations where applicable.

\- Audit logging.



## 3. Subscription Plans



### 3.1 Plan Definition



A subscription plan is a centrally managed configuration describing the services available to an organization.



Plans should be configurable without requiring application code changes for ordinary commercial adjustments.



### 3.2 Plan Attributes



A plan may contain:



| Attribute | Description |

|---|---|

| Plan ID | Unique plan identifier |

| Plan Name | Human-readable plan name |

| Description | Plan summary |

| Price | Configured subscription price |

| Currency | Billing currency |

| Billing Interval | Monthly, yearly, or other approved interval |

| Trial Eligibility | Whether a trial is permitted |

| User Limit | Maximum permitted organization users |

| Tournament Limit | Maximum permitted tournaments |

| Storage Limit | Permitted storage capacity |

| Feature Set | Available platform features |

| Plan State | Active, inactive, or retired |

| Display Order | Position in subscription selection interface |



### 3.3 Plan Categories



Possible commercial plan categories include:



\- Free or introductory plan.

\- Trial plan.

\- Basic plan.

\- Professional plan.

\- Business plan.

\- Enterprise plan.



These are proposed categories and must not be treated as finalized pricing commitments.



### 3.4 Plan Availability



Only active and approved plans should be available for new subscription assignments.



Inactive or retired plans may remain associated with existing subscriptions until an authorized migration or change is completed.



### 3.5 Plan Versioning



Changes to a plan must not unexpectedly modify historical subscription records.



The system should preserve the plan configuration or version applicable to a subscription at the relevant time.



### 3.6 Plan Retirement



A plan may be retired when it is no longer offered.



Retirement must:



\- Prevent new assignments where applicable.

\- Preserve historical subscription references.

\- Define treatment of existing subscribers.

\- Record the administrative action.

\- Support an approved migration strategy.



## 4. Subscription Creation and Assignment



### 4.1 Subscription Creation



A subscription may be created through:



\- Organization onboarding.

\- Trial activation.

\- Organization plan selection.

\- Platform administrator assignment.

\- Approved commercial arrangements.

\- Payment provider confirmation, where integrated.



### 4.2 Assignment Workflow



The standard subscription assignment workflow should include:



1\. Identify the organization.

2\. Validate organization eligibility.

3\. Select an active subscription plan.

4\. Validate plan restrictions.

5\. Determine the subscription period.

6\. Determine billing requirements.

7\. Create the subscription record.

8\. Apply associated entitlements.

9\. Record the assignment event.

10\. Notify the organization administrator.



### 4.3 Assignment Authorization



Organization Administrators may select or request plans only through permitted workflows.



Platform Administrators may perform authorized subscription assignments and overrides.



Subscription assignment must be validated by backend services.



### 4.4 Initial Subscription



The initial subscription may be established during organization onboarding.



The platform must define whether a new organization receives:



\- An introductory trial.

\- A free plan.

\- A paid subscription.

\- A manually assigned plan.



This decision must be configurable according to approved commercial policy.



## 5. Trial Subscription Management



### 5.1 Trial Overview



Trial subscriptions allow eligible organizations to evaluate platform capabilities for a limited period.



### 5.2 Trial Configuration



A trial may define:



\- Trial duration.

\- Available features.

\- Usage limits.

\- Eligible organization categories.

\- Start date.

\- End date.

\- Conversion requirements.



### 5.3 Trial Activation



Trial activation must:



1\. Validate organization eligibility.

2\. Prevent unauthorized duplicate trials where policy requires.

3\. Create a trial subscription.

4\. Calculate the applicable trial period.

5\. Apply trial entitlements.

6\. Record the activation event.

7\. Notify the organization administrator.



### 5.4 Trial Expiration



When a trial expires, the system must apply the configured expiration policy.



Possible outcomes include:



\- Transition to a paid subscription.

\- Transition to a free plan.

\- Restriction of selected features.

\- Temporary access suspension.

\- Grace period.



The exact behavior requires business approval.



### 5.5 Trial Conversion



Eligible organizations may convert a trial into a paid subscription.



The conversion must preserve relevant organization data and subscription history.



## 6. Subscription Lifecycle



### 6.1 Lifecycle States



The subscription system should support the following states:



| State | Description |

|---|---|

| Pending | Subscription created but not yet activated |

| Trial | Organization is using trial access |

| Active | Subscription is currently valid |

| Past Due | Required payment or renewal action is outstanding |

| Grace Period | Temporary access is permitted under policy |

| Suspended | Subscription access is restricted |

| Cancelled | Subscription has been cancelled |

| Expired | Subscription validity has ended |

| Archived | Historical subscription record retained |



### 6.2 State Transitions



Subscription transitions must follow defined business rules.



Examples:



\- Pending to Trial.

\- Pending to Active.

\- Trial to Active.

\- Trial to Expired.

\- Active to Past Due.

\- Past Due to Grace Period.

\- Past Due to Active after successful payment.

\- Active to Cancelled.

\- Active to Expired.

\- Expired to Active after approved renewal.

\- Any eligible state to Suspended through an authorized process.



### 6.3 State Validation



The backend must validate every state transition.



Users must not directly change subscription status through client-side requests.



### 6.4 State History



The system must maintain subscription state history.



Each transition should record:



\- Previous state.

\- New state.

\- Effective timestamp.

\- Actor or triggering process.

\- Reason.

\- Related payment or administrative reference where applicable.



## 7. Subscription Renewal



### 7.1 Renewal Overview



Subscriptions may renew according to their configured billing interval and commercial agreement.



Renewal handling may be:



\- Automatic.

\- Manually initiated.

\- Administratively approved.



### 7.2 Renewal Processing



The renewal process should:



1\. Identify subscriptions approaching renewal.

2\. Validate current subscription state.

3\. Determine renewal amount and period.

4\. Initiate payment where integrated.

5\. Verify payment result.

6\. Extend the subscription period after successful confirmation.

7\. Update applicable entitlements.

8\. Record the renewal event.

9\. Notify the organization administrator.



### 7.3 Renewal Failure



If renewal fails, the platform must apply the approved retry and grace-period policy.



A failed payment must not produce an incorrect active subscription state.



### 7.4 Renewal Notifications



Organizations should receive advance notifications before renewal where applicable.



Additional notifications may be sent after successful or unsuccessful renewal processing.



## 8. Subscription Cancellation



### 8.1 Cancellation Request



An authorized organization administrator may request subscription cancellation according to the applicable commercial terms.



Platform administrators may also process authorized cancellations.



### 8.2 Cancellation Information



A cancellation request should record:



\- Organization identifier.

\- Subscription identifier.

\- Requesting user.

\- Request timestamp.

\- Cancellation reason where provided.

\- Effective cancellation date.

\- Cancellation method.



### 8.3 Cancellation Behavior



The system must define whether cancellation takes effect:



\- Immediately.

\- At the end of the current billing period.

\- After an approved contractual date.



### 8.4 Data Retention



Subscription cancellation must not automatically delete organization data.



Tenant data must remain subject to the approved retention, export, closure, and deletion policies.



### 8.5 Reactivation



Reactivation of a cancelled subscription must follow an authorized workflow.



Historical cancellation records must remain available.



## 9. Plan Upgrades and Downgrades



### 9.1 Plan Upgrade



An organization may request an upgrade to a higher plan.



The upgrade workflow must:



1\. Validate the target plan.

2\. Check organization eligibility.

3\. Determine pricing implications.

4\. Calculate any applicable adjustment.

5\. Confirm the change where required.

6\. Update the subscription.

7\. Apply new entitlements.

8\. Record the change.

9\. Notify the organization administrator.



### 9.2 Plan Downgrade



Downgrades may reduce available features or usage limits.



The platform must identify any existing usage that exceeds the target plan limits.



### 9.3 Downgrade Restrictions



If the organization exceeds a target plan limit, the system should:



\- Inform the organization administrator.

\- Identify the affected resources.

\- Prevent new usage beyond the target limit.

\- Preserve existing data.

\- Require an approved resolution where necessary.



Existing tournament records must not be deleted automatically because of a downgrade.



### 9.4 Effective Date



Plan changes may take effect:



\- Immediately.

\- At the next renewal.

\- On an agreed effective date.



The effective-date policy must be configurable according to commercial rules.



## 10. Usage Limits and Quotas



### 10.1 Usage Management



Subscription plans may define usage quotas.



Examples include:



\- Organization user capacity.

\- Active tournament capacity.

\- Storage consumption.

\- Number of registered teams.

\- Report generation limits.

\- API usage limits where applicable.



### 10.2 Usage Tracking



The system should track relevant usage against the organization's assigned plan.



Usage data must be tenant-scoped and accurately calculated.



### 10.3 Limit Enforcement



Backend services must enforce applicable usage limits.



The frontend may display usage indicators but must not be responsible for final enforcement.



### 10.4 Limit Reached Behavior



When an organization reaches a limit, the system should:



1\. Inform the authorized user.

2\. Prevent prohibited additional usage.

3\. Preserve existing records.

4\. Provide an appropriate upgrade or resolution path.

5\. Record relevant usage events where required.



### 10.5 Usage Accuracy



Usage counters must remain consistent under concurrent requests.



The implementation should use appropriate transactional or concurrency-safe mechanisms.



## 11. Feature Entitlement Integration



### 11.1 Entitlement Relationship



Subscription plans determine the default feature entitlements available to an organization.



The feature entitlement module is responsible for evaluating actual feature access.



### 11.2 Entitlement Updates



When a subscription changes, the system must update applicable entitlements.



Entitlement updates must be consistent with the subscription's effective date and state.



### 11.3 Subscription Expiration



When a subscription expires, the platform must apply the approved feature restriction policy.



Existing tenant data must remain protected and retained according to policy.



### 11.4 Administrative Overrides



Approved administrative entitlement overrides may supplement plan-defined features.



Overrides must be recorded, scoped, and auditable.



## 12. Billing and Payment Integration



### 12.1 Billing Overview



The initial platform may implement subscription management before full online billing integration.



The architecture should allow future integration with approved payment providers.



### 12.2 Payment Provider Integration



A payment provider integration may support:



\- Payment initiation.

\- Payment confirmation.

\- Recurring billing.

\- Renewal processing.

\- Refund processing where approved.

\- Payment status notifications.



### 12.3 Payment Security



The platform must not store raw card numbers, card verification values, or other prohibited payment credentials.



Payment handling must follow the provider's security requirements and applicable payment compliance obligations.



### 12.4 Payment Webhooks



Payment provider webhooks must:



\- Verify authenticity.

\- Prevent duplicate processing.

\- Handle retries safely.

\- Validate event references.

\- Record processing outcomes.

\- Prevent unauthorized subscription activation.



### 12.5 Payment Reconciliation



Where payment integration exists, the platform should support reconciliation between internal subscription records and provider payment records.



### 12.6 Refunds



Refund handling must follow approved business and provider policies.



Refund actions must be authorized and auditable.



## 13. Subscription Notifications



The system should support notifications for:



\- Trial activation.

\- Trial expiration reminders.

\- Subscription activation.

\- Upcoming renewal.

\- Successful renewal.

\- Failed payment.

\- Past-due status.

\- Grace-period commencement.

\- Subscription suspension.

\- Plan upgrade.

\- Plan downgrade.

\- Cancellation confirmation.

\- Subscription expiration.



Notifications may use email and in-application channels.



Notification delivery failure must not alter the actual subscription state.



## 14. Organization Subscription Interface



### 14.1 Subscription Overview



Organization Administrators should be able to view:



\- Current plan.

\- Subscription state.

\- Subscription start date.

\- Renewal or expiration date.

\- Available features.

\- Usage limits.

\- Current usage.

\- Billing information where supported.



### 14.2 Plan Comparison



If plan selection is enabled, the interface should present relevant plan differences clearly.



Commercial terms must be accurate and derived from approved plan configuration.



### 14.3 Subscription Actions



Depending on authorization and business policy, available actions may include:



\- View subscription.

\- Request plan upgrade.

\- Request plan downgrade.

\- Renew subscription.

\- Request cancellation.

\- Review payment history.

\- Contact support.



### 14.4 Administrative Interface



Platform Administrators should have authorized capabilities to:



\- Create and update plans.

\- Activate and retire plans.

\- Assign subscriptions.

\- Review subscription state.

\- Apply approved subscription changes.

\- Review billing status.

\- Investigate failed renewals.



## 15. Data Model Requirements



The database design should support the following logical entities:



| Entity | Purpose |

|---|---|

| SubscriptionPlan | Stores plan definitions |

| SubscriptionPlanVersion | Preserves historical plan configuration |

| Subscription | Represents an organization's subscription |

| SubscriptionHistory | Records lifecycle changes |

| SubscriptionItem | Represents applicable subscription components |

| UsageRecord | Records metered usage |

| UsageQuota | Defines usage limits |

| PaymentTransaction | Records payment references and outcomes |

| Invoice | Stores invoice information where supported |

| Refund | Records approved refund operations |

| SubscriptionEvent | Records relevant subscription events |



Important relationships:



\- Each subscription belongs to one organization.

\- Each subscription references an applicable plan or plan version.

\- An organization may have historical subscriptions.

\- Usage records must be associated with the correct tenant.

\- Payment records must reference the relevant subscription where applicable.

\- Historical subscription records must remain referentially consistent.



Detailed schema definitions will be documented in the database design section.



## 16. API Requirements



The subscription module should provide APIs for:



| API Group | Purpose |

|---|---|

| Plan Management | Create, update, list, and retire plans |

| Subscription Management | View and manage subscriptions |

| Subscription Assignment | Assign a plan to an organization |

| Trial Management | Activate and manage trial periods |

| Renewal Management | Process and review renewals |

| Plan Changes | Request and apply upgrades or downgrades |

| Cancellation | Request and process cancellation |

| Usage Management | Review quotas and usage |

| Billing | Access approved billing information |

| Payment Integration | Process verified payment events |

| Subscription History | Retrieve subscription lifecycle history |



All APIs must enforce authentication, authorization, tenant isolation, validation, and audit requirements.



Detailed endpoint definitions will be documented in the API specification.



## 17. Security and Audit Requirements



### 17.1 Authorization



Only authorized users may perform subscription operations.



Organization users must not modify subscription data belonging to other tenants.



### 17.2 Administrative Controls



Sensitive subscription changes must require appropriate permissions.



High-impact commercial changes may require additional approval.



### 17.3 Audit Events



The system must record:



\- Plan creation and modification.

\- Plan retirement.

\- Subscription assignment.

\- Subscription activation.

\- Subscription suspension.

\- Subscription renewal.

\- Subscription cancellation.

\- Plan upgrade and downgrade.

\- Entitlement-related subscription changes.

\- Payment processing outcomes where applicable.

\- Administrative overrides.



### 17.4 Sensitive Information



Payment credentials, authentication secrets, and provider tokens must not be exposed in administrative screens, API responses, or logs.



## 18. Failure Handling and Recovery



The system must handle:



\- Invalid plan assignments.

\- Expired plans.

\- Duplicate subscription requests.

\- Failed payment processing.

\- Duplicate payment webhooks.

\- Renewal failures.

\- Concurrent subscription changes.

\- Invalid state transitions.

\- Usage limit race conditions.

\- Entitlement update failures.

\- Notification delivery failures.

\- Payment provider unavailability.



Operations must be idempotent where appropriate.



Failed operations must not leave subscription and entitlement records in contradictory states.



## 19. Testing Requirements



Testing must cover:



### 19.1 Functional Testing



\- Plan creation and modification.

\- Plan retirement.

\- Subscription assignment.

\- Trial activation and expiration.

\- Subscription activation.

\- Renewal processing.

\- Cancellation.

\- Plan upgrades and downgrades.

\- Usage quota tracking.

\- Subscription history.



### 19.2 Authorization Testing



\- Organization subscription access.

\- Platform administrator permissions.

\- Unauthorized plan modifications.

\- Cross-tenant subscription access.

\- Unauthorized billing operations.

\- Administrative override permissions.



### 19.3 Integration Testing



\- Payment provider communication.

\- Webhook signature verification.

\- Duplicate webhook handling.

\- Renewal processing.

\- Entitlement synchronization.

\- Notification delivery.



### 19.4 Reliability Testing



\- Payment provider outage.

\- Failed renewal recovery.

\- Concurrent subscription updates.

\- Usage quota concurrency.

\- Subscription state consistency.

\- Recovery after partial processing failure.



## 20. Acceptance Criteria



Subscription and Plan Management is acceptable when:



1\. Authorized platform administrators can manage subscription plans.

2\. Each subscription belongs to the correct organization.

3\. Eligible organizations can receive subscriptions.

4\. Trial subscriptions follow configured eligibility and duration rules.

5\. Subscription states follow approved transition rules.

6\. Renewal operations update subscription periods correctly.

7\. Failed renewals are handled according to policy.

8\. Authorized users can request plan changes.

9\. Upgrades and downgrades apply the correct effective-date rules.

10\. Usage limits are enforced by backend services.

11\. Subscription changes update feature entitlements correctly.

12\. Subscription cancellation preserves tenant data according to policy.

13\. Payment events are securely verified where payment integration exists.

14\. Duplicate payment events do not create duplicate transactions or renewals.

15\. Sensitive subscription actions are audited.

16\. Cross-tenant subscription access is prevented.

17\. Subscription and entitlement states remain consistent after failures.

18\. Required functional, integration, security, and reliability tests pass.



## 21. Dependencies



This module depends on:



\- Tenant architecture.

\- Tenant lifecycle management.

\- Organization management.

\- Platform administration.

\- Feature entitlement management.

\- Authentication and authorization.

\- Notification services.

\- Audit logging.

\- Usage tracking.

\- API infrastructure.

\- Database transaction management.

\- Payment provider integration where applicable.



## 22. Pending Decisions



The following decisions require business approval:



1\. Final subscription plan names and commercial structure.

2\. Pricing and billing currency.

3\. Whether the initial release includes paid subscriptions.

4\. Whether trial subscriptions are provided.

5\. Trial duration and eligibility rules.

6\. Whether billing is monthly, yearly, or both.

7\. Whether automatic recurring payments are required.

8\. Which payment provider will be used.

9\. Whether failed payments receive a grace period.

10\. Whether plan changes take effect immediately or at renewal.

11\. Whether usage limits are hard limits or warning thresholds.

12\. What happens to existing data after subscription expiration.

13\. Whether subscription cancellation is immediate or period-end.

14\. Whether refunds are supported.

15\. Whether invoices and tax documentation are required.

16\. Which subscription operations require platform administrator approval.



Until these decisions are approved, the implementation must use configurable policies and avoid hardcoding unconfirmed commercial rules.



## 23. Future Enhancements



Potential future enhancements include:



\- Automated recurring billing.

\- Advanced subscription analytics.

\- Promotional codes.

\- Discount management.

\- Enterprise contract management.

\- Multiple payment provider support.

\- Automated invoice generation.

\- Advanced usage-based billing.

\- Subscription revenue reporting.

\- Customer self-service billing portal.



These enhancements must preserve subscription integrity and tenant isolation.



## 24. Related Documentation



This document is related to:



\- MULTI\_TENANT\_SAAS\_OVERVIEW.md

\- TENANT\_ARCHITECTURE.md

\- TENANT\_LIFECYCLE\_MANAGEMENT.md

\- ORGANIZATION\_MANAGEMENT.md

\- TENANT\_DATA\_ISOLATION.md

\- PLATFORM\_ADMINISTRATION.md

\- ORGANIZATION\_USER\_MANAGEMENT.md

\- FEATURE\_ENTITLEMENT\_MANAGEMENT.md

\- TENANT\_ONBOARDING\_AND\_OFFBOARDING.md

\- FUNCTIONAL\_REQUIREMENTS.md

\- NON\_FUNCTIONAL\_REQUIREMENTS.md

\- DATABASE\_DESIGN.md

\- API\_SPECIFICATION.md

\- SECURITY\_ARCHITECTURE.md

\- AUDIT\_LOGGING\_AND\_MONITORING.md



\---



**Next Document:** FEATURE\_ENTITLEMENT\_MANAGEMENT.md


