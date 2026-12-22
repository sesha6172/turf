# Project Assumptions and Constraints



## 1. Introduction



This document identifies the assumptions, constraints, dependencies, and risks that influence the planning, architecture, development, deployment, and operation of the Conceptra Labs Turf Tournament Management System (TTMS).



Its purpose is to make uncertain areas visible, prevent undocumented assumptions, and support informed project decisions.



This document covers both the original tournament management requirements and the proposed multi-tenant SaaS extension.



## 2. Project Assumptions



Project assumptions are conditions currently considered reasonable for planning purposes but may require validation.



### 2.1 Business Assumptions



| Reference | Assumption | Validation Required |

|---|---|---|

| ASM-001 | Sports turf operators and tournament organisers need a centralised system to manage tournaments. | Validate with intended customers. |

| ASM-002 | Organisations may manage multiple tournaments. | Confirm organisation workflows. |

| ASM-003 | A tournament may contain multiple participating teams. | Confirm tournament rules. |

| ASM-004 | Teams require player and squad registration capabilities. | Confirm registration requirements. |

| ASM-005 | Organisers need fixture generation and match scheduling capabilities. | Confirm supported formats. |

| ASM-006 | Referees or authorised scorekeepers need match result recording capabilities. | Confirm operational responsibilities. |

| ASM-007 | Public viewers need access to selected tournament information. | Confirm public visibility rules. |

| ASM-008 | The platform should support multiple sports or sport-specific rules in its longer-term design. | Confirm initial sports scope. |



### 2.2 SaaS Assumptions



The following assumptions relate to the proposed SaaS extension and require architectural validation.



| Reference | Assumption | Validation Required |

|---|---|---|

| SA-ASM-001 | Multiple independent organisations will use the same platform. | Confirm customer operating model. |

| SA-ASM-002 | Each organisation will have logically isolated data and resources. | Confirm tenant architecture. |

| SA-ASM-003 | Platform administrators will manage platform-level operations. | Define platform permissions. |

| SA-ASM-004 | Organisation-level users will have access according to assigned roles and permissions. | Define organisation RBAC. |

| SA-ASM-005 | Some users may need access to multiple organisations. | Confirm account and membership model. |

| SA-ASM-006 | Subscription plans and feature restrictions may be introduced. | Confirm commercial model. |

| SA-ASM-007 | Tenant onboarding and offboarding will require controlled workflows. | Define lifecycle policies. |

| SA-ASM-008 | Public customers and internal employees will have distinct access requirements. | Define identity and access boundaries. |



### 2.3 Technical Assumptions



| Reference | Assumption | Validation Required |

|---|---|---|

| TA-ASM-001 | React is a suitable frontend technology. | Confirm final technology selection. |

| TA-ASM-002 | Python FastAPI is suitable for backend API development. | Confirm architecture and team capability. |

| TA-ASM-003 | PostgreSQL is suitable for relational application data. | Validate data and scalability requirements. |

| TA-ASM-004 | REST APIs will provide communication between frontend and backend. | Confirm integration requirements. |

| TA-ASM-005 | The system will use secure authentication and backend authorization. | Finalise security architecture. |

| TA-ASM-006 | The application will initially be delivered as a responsive web platform. | Confirm delivery scope. |

| TA-ASM-007 | Automated testing will be used to validate application behaviour. | Define testing strategy. |

| TA-ASM-008 | Cloud-compatible infrastructure will be required for production deployment. | Select hosting environment. |



## 3. Project Constraints



Project constraints are limitations or conditions that must be considered during delivery.



### 3.1 Product Scope Constraints



| Reference | Constraint | Impact |

|---|---|---|

| CON-001 | Initial development must follow the approved product requirements. | Prevents uncontrolled feature expansion. |

| CON-002 | Unresolved sports rules must be clarified before affected features are finalised. | May affect tournament and match modules. |

| CON-003 | Native mobile applications are planned for a later phase. | Initial delivery focuses on the web platform. |

| CON-004 | Features outside the agreed first-release scope must not be introduced without approval. | Controls delivery complexity. |



### 3.2 Technical Constraints



| Reference | Constraint | Impact |

|---|---|---|

| TEC-CON-001 | Tenant data must remain isolated. | Requires tenant-aware data access and authorization. |

| TEC-CON-002 | Business rules must be enforced by the backend. | Frontend validation alone is insufficient. |

| TEC-CON-003 | Database integrity must be maintained through appropriate constraints and transactions. | Prevents inconsistent application data. |

| TEC-CON-004 | Secrets and credentials must not be committed to source control. | Requires secure configuration management. |

| TEC-CON-005 | APIs must enforce authentication and resource-level authorization where required. | Prevents unauthorised operations. |

| TEC-CON-006 | Production changes must follow controlled deployment and recovery procedures. | Requires release and rollback planning. |



### 3.3 Security and Privacy Constraints



\- Users must only access resources permitted by their assigned roles and permissions.

\- Tenant-owned resources must be protected against cross-tenant access.

\- Passwords must be stored using an appropriate secure password-hashing algorithm.

\- Sensitive information must be protected during transmission and storage.

\- Application secrets must be stored outside source code.

\- Important administrative and business actions must be auditable.

\- Personal information must be handled according to applicable privacy requirements.

\- Public access must be restricted to information approved for public visibility.



## 4. External Dependencies



The project may depend on external services, technologies, and infrastructure.



| Reference | Dependency | Purpose |

|---|---|---|

| DEP-001 | PostgreSQL | Relational database management. |

| DEP-002 | Frontend and backend frameworks | Application development. |

| DEP-003 | Hosting provider | Production application infrastructure. |

| DEP-004 | Object storage provider | File and media storage, if required. |

| DEP-005 | Email service | Transactional notifications, if selected. |

| DEP-006 | SMS or messaging provider | Additional notifications, if selected. |

| DEP-007 | Payment gateway | Payment processing, if included in the approved scope. |

| DEP-008 | Domain and DNS provider | Public application access. |

| DEP-009 | Git hosting platform | Source control and collaboration. |

| DEP-010 | Monitoring and logging services | Production visibility and diagnostics. |



External dependencies must be evaluated for availability, security, cost, reliability, and integration complexity before adoption.



## 5. Project Risks



The following risks require monitoring throughout the project lifecycle.



| Reference | Risk | Potential Impact | Mitigation |

|---|---|---|---|

| RISK-001 | Unclear tournament rules. | Incorrect fixtures, scoring, or standings. | Resolve business rules before implementation. |

| RISK-002 | Inadequate tenant isolation. | Exposure of one organisation's data to another. | Enforce tenant-aware authorization and automated isolation tests. |

| RISK-003 | Uncontrolled scope expansion. | Delays and increased development complexity. | Maintain approved scope and decision records. |

| RISK-004 | Incorrect role or permission design. | Unauthorised access or blocked workflows. | Define and test access control centrally. |

| RISK-005 | Inconsistent match result processing. | Incorrect tournament standings. | Apply validated backend rules and auditable corrections. |

| RISK-006 | Poor database design. | Data inconsistency and expensive restructuring. | Review ERD, constraints, and migrations before implementation. |

| RISK-007 | Insufficient performance planning. | Slow responses under concurrent usage. | Define workload targets and conduct load testing. |

| RISK-008 | External service failure. | Interrupted notifications, payments, or integrations. | Implement appropriate failure handling and monitoring. |

| RISK-009 | Inadequate backup and recovery procedures. | Data loss and prolonged downtime. | Establish and test backup and recovery procedures. |

| RISK-010 | Insufficient testing. | Defects reaching production. | Apply automated and manual testing across critical workflows. |



## 6. Items Requiring Validation



The following areas must be validated before the relevant implementation decisions are finalised:



1\. Initial sports and supported rule variations.

2\. Team and squad size restrictions.

3\. Substitution rules.

4\. Mandatory tournament formats.

5\. Standings and tie-breaker calculations.

6\. Walkover, abandoned match, and awarded result handling.

7\. Result approval and correction responsibilities.

8\. Payment requirements and provider selection.

9\. Notification channels.

10\. Expected tenants, users, and concurrent workload.

11\. Tenant-to-organisation relationship.

12\. Tenant isolation strategy.

13\. Multi-organisation user membership.

14\. Subscription and feature entitlement requirements.

15\. Data retention and privacy requirements.

16\. Hosting, backup, and disaster recovery targets.



These items must be tracked in `DECISIONS\_LOG.md` and the relevant requirements documents.



## 7. Assumption Validation Process



Assumptions must be validated as the project progresses.



The validation process should:



1\. Identify the assumption.

2\. Determine which requirements or architecture depend on it.

3\. Obtain confirmation from the appropriate stakeholder.

4\. Record the outcome in the decision log.

5\. Update affected documentation.

6\. Revise implementation plans if necessary.



An unvalidated assumption must not be presented as a confirmed business requirement.



## 8. Constraint and Risk Management



Constraints and risks must be reviewed when:



\- Product scope changes.

\- New SaaS capabilities are introduced.

\- Architecture decisions are made.

\- Security requirements change.

\- External services are selected.

\- Deployment environments change.

\- New operational requirements emerge.



Significant risks should be tracked with an owner, mitigation plan, and review outcome in the relevant project management process.



## 9. Related Documents



\- \[PROJECT\_OVERVIEW.md](./PROJECT\_OVERVIEW.md)

\- \[PROJECT\_VISION\_AND\_OBJECTIVES.md](./PROJECT\_VISION\_AND\_OBJECTIVES.md)

\- \[PRODUCT\_SCOPE.md](./PRODUCT\_SCOPE.md)

\- \[PROJECT\_GLOSSARY.md](./PROJECT\_GLOSSARY.md)

\- \[DOCUMENTATION\_STANDARDS.md](./DOCUMENTATION\_STANDARDS.md)

\- \[DECISIONS\_LOG.md](./DECISIONS\_LOG.md)



\---



**Document Owner:** Conceptra Labs



**Next Folder:** 01-business-requirements


