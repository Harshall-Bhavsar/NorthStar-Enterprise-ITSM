# NorthStar Enterprise ITSM
## Approval Matrix and Business Rules

| Attribute | Details |
|---|---|
| Document ID | APR-001 |
| Version | 1.1 |
| Related Requirements | BR-005, BR-006, BR-007 |
| Status | Agreed business policy baseline — detailed rules pending validation |

## 1. Purpose

Define the approval requirements for selected Incident remediation activities and Service Requests at NorthStar Bank.

The objective is to maintain appropriate business and security controls without introducing unnecessary approval delays.

## 2. Stakeholder Decisions

| Decision ID | Decision | Status |
|---|---|---|
| TD-001 | Selected incident categories require approval. | Superseded by TD-004 |
| TD-002 | Service Request approvals depend on request type and business policy. | Approved |
| TD-003 | Employees can track incidents and service requests through the portal. | Approved |
| TD-004 | All incidents can be logged and investigated immediately. Approval applies to selected sensitive remediation actions. | Approved |
| TD-005 | Every laptop and hardware request requires manager approval. | Approved |
| TD-006 | Standard application access requires Reporting Manager and Application Owner approval. | Approved |
| TD-007 | Privileged application access requires Reporting Manager, Application Owner and Information Security approval. | Approved |
| TD-008 | Software installation approval depends on software classification and risk. | Approved |
| TD-009 | VPN approval depends on access type and risk. | Approved |
| TD-010 | Distribution list and group access approval depends on group classification. | Approved |

## 3. Incident Management Approval Rules

| Activity | Approval Requirement |
|---|---|
| Incident registration | No approval |
| Initial investigation and diagnosis | No approval |
| Standard pre-authorised recovery procedure | No additional approval |
| Sensitive remediation | Information Security approval where required |
| Production-impacting change | Follow Change Management |

Incident response must not be delayed by approval requirements intended for remediation activities.

## 4. Service Request Approval Matrix

| Request Type | Approval Sequence |
|---|---|
| General IT assistance | No approval |
| Laptop / hardware | Reporting Manager |
| Standard application access | Reporting Manager → Application Owner |
| Privileged application access | Reporting Manager → Application Owner → Information Security |
| Standard catalog software | No additional approval |
| Non-standard software | Reporting Manager → Software Owner |
| Elevated-risk software | Reporting Manager → Software Owner → Information Security |
| Standard VPN access | Reporting Manager → Network/VPN Owner |
| Privileged / exceptional VPN | Reporting Manager → Network/VPN Owner → Information Security |
| Standard distribution list | Group Owner |
| Restricted distribution list | Reporting Manager → Group Owner |
| Privileged group access | Reporting Manager → Group Owner → Information Security |

## Approval Rule Management

**Design Decision:** Approval requirements shall be maintained centrally through configurable approval rules rather than duplicated as hardcoded conditions across individual workflows.

**Business Requirements:**
- Approval rules shall be mapped to request types and their classifications.
- Each rule shall define the required approver role and approval sequence.
- Only authorised administrators shall be permitted to maintain approval rules.
- Changes to approval rules shall follow controlled change management and retain an audit history.
- If no matching approval rule is found, the request shall not bypass approval. It must be flagged for authorised review.

**Design Principle:** Prefer ServiceNow out-of-the-box capabilities and configuration wherever practical. Avoid unnecessary custom development.

**Purpose:** This approach supports maintainability, consistent policy enforcement, easier knowledge transfer (KT), and future policy changes.

## 5. Approval Workflow Rules

1. Sequential approvals must be completed in the specified order.
2. The next approver receives the approval only after the preceding approval is granted.
3. Rejection at any mandatory approval stage stops the fulfilment workflow.
4. Rejected submissions must communicate the rejection reason to the employee.
5. Incomplete submissions must be returned for additional information according to the applicable process.
6. Pending approvals must support reminders and escalation.
7. Requesters must not approve their own requests.
8. Approval records must capture approver identity, decision, timestamp and comments.
9. Approval completion must not automatically imply fulfilment completion.
10. Approval requirements must be implemented using documented business policies.

## 6. Governance and Control Principles

- Least-privilege access.
- Segregation of duties.
- Appropriate business and application ownership.
- Security review for privileged or elevated-risk access.
- Traceable approval decisions.
- Separation of Incident Management and Change Management.
- No unnecessary approval gates for incident response.

## 7. Outstanding Policy Details

The approval approach is agreed, but the following details require process-owner validation before configuration:

| ID | Detail to Validate |
|---|---|
| APR-OD-001 | Exact remediation actions requiring Information Security approval |
| APR-OD-002 | Definition of standard and privileged application access |
| APR-OD-003 | Approved software catalog and elevated-risk classification |
| APR-OD-004 | VPN access classifications and exceptional access criteria |
| APR-OD-005 | Standard, restricted and privileged group classifications |
| APR-OD-006 | Authoritative approver identities and delegation rules |
| APR-OD-007 | Approval time limits, reminders and escalation |
| APR-OD-008 | Handling of approver absence, rejection and resubmission |
| APR-OD-009 | Hardware fulfilment and any additional asset or budget controls |

## 8. Traceability

| Reference | Description |
|---|---|
| BR-005 | Standard IT requests and approval processes |
| BR-006 | Traceable records of important ITSM activities and approvals |
| BR-007 | Role-based access control |
| TOBE-001 | Future IT support process |
| TD-001–TD-010 | Stakeholder decisions |

## 9. Change History

| Version | Description |
|---|---|
| 1.0 | Initial approval matrix |
| 1.1 | Consolidated hardware, application, software, VPN and group-access approval decisions; recorded TD-008–TD-010 |
