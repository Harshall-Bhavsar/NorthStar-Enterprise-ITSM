# BR-001 — Central IT Support Platform

## 1. Requirement Information

| Field | Value |
|---|---|
| Requirement ID | BR-001 |
| Title | Central IT Support Platform |
| Priority | Must Have |
| Stakeholder | Head of IT |
| Product | NorthStar Enterprise ITSM |
| Theme | Employee Service Experience |
| Epic | Central IT Support |
| User Story | US-001 |
| ServiceNow Story Number | STRY0010002 |
| Status | Baselined |
| Version | 1.0 |

## 2. Business Requirement

NorthStar Bank requires a central IT support platform through which employees can submit IT incidents, raise service requests and track their progress. Incident Management and Service Request Management must operate as distinct processes while remaining accessible through a common employee-facing entry point. The platform must provide controlled access based on user roles.

## US-002 — Configurable Approval Rules

**User Story**

As an IT Service Management Process Owner, I want the system to determine approval requirements based on the selected service request type and its classification, so that requests follow the correct business approval policy.

### Acceptance Criteria

**AC1 — Standard Software Approval**
Given an employee submits a request for standard catalog software, when the system evaluates the approval requirements, then the request should proceed without additional approval.

**AC2 — Non-Standard Software Approval**
Given an employee submits a request for non-standard software, when the system evaluates the approval requirements, then the request must be routed to the Reporting Manager for approval.

**AC3 — Standard Application Access Approval**
Given an employee submits a request for standard application access, when the system evaluates the approval requirements, then the request must be routed sequentially to the Reporting Manager and Application Owner for approval.

**AC4 — Privileged Application Access Approval**
Given an employee submits a request for privileged application access, when the system evaluates the approval requirements, then the request must be routed sequentially to the Reporting Manager, Application Owner, and Information Security for approval.

**AC5 — Hardware Request Approval**
Given an employee submits a hardware request, when the system evaluates the approval requirements, then the request must be routed to the Reporting Manager for approval.

**AC6 — Unmatched Approval Rule**
Given an employee submits a service request for which no matching approval rule exists, when the system evaluates the approval requirements, then the request must not bypass the approval process and must be flagged for authorised review.

**AC7 — Centralised Approval Rule Management**
Given approval requirements are defined for different service request types, when an authorised administrator maintains the approval rules, then the system should use the centrally maintained rules to determine the applicable approval requirements.

**AC8 — Authorised Rule Modification**
Given an approval rule exists, when a user attempts to modify it, then the system must allow the modification only if the user has the required administrative authorisation.

**AC9 — Approval Rule Change History**
Given an authorised administrator modifies an approval rule, when the change is saved, then the system must retain an auditable record of the change, including the relevant change details and timestamp.

## 5. Stakeholder Decisions

| Decision ID | Decision |
|---|---|
| SD-001 | Employees authenticate using existing bank credentials. |
| SD-002 | Incidents and service requests create separate record types. |
| SD-003 | Employees can view only the current stage of their submissions. |
| SD-004 | Employees can submit requests only for themselves. |

## 6. Dependencies

- BR-002 — Incident reporting and progress tracking.
- BR-003 — Incident classification and routing.
- BR-005 — Request approvals and fulfilment.
- BR-007 — Role-based access control.

## 7. Assumptions Requiring Validation

1. Definition and source of an active employee identity.
2. Authentication integration approach.
3. Employee-facing status labels and mapping to ServiceNow states.
4. Email notification failure handling.
5. Detailed access rules for authorised IT personnel.

## 8. Traceability

BR-001 → US-001 → AC1–AC7 → ServiceNow Configuration → Test Cases → Evidence

## 9. Change History

| Version | Status | Description |
|---|---|---|
| 1.0 | Baselined | Initial approved requirement and acceptance criteria |
