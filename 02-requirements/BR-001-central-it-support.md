# BR-001 — Central IT Support Platform

## 1. Requirement Information

| Field | Value |
|---|---|
| Requirement ID | BR-001 |
| Title | Central IT Support Platform |
| Priority | Must Have |
| Stakeholder | Head of IT |
| Product | Northstar Enterprise ITSM |
| Theme | Employee Service Experience |
| Epic | Central IT Support |
| User Story | US-001 |
| ServiceNow Story Number | STRY0010002 |
| Status | Baselined |
| Version | 1.0 |

## 2. Business Requirement

Northstar Bank requires a central IT support platform through which employees can submit IT incidents, raise service requests and track their progress. Incident Management and Service Request Management must operate as distinct processes while remaining accessible through a common employee-facing entry point. The platform must provide controlled access based on user roles.

## 3. User Story — US-001

As an employee, I want a central IT support platform so that I can submit IT incidents and service requests and track their progress from one place.

## 4. Acceptance Criteria

### AC1 — Employee Authentication
Given an active employee has valid bank credentials, when they authenticate, then they should be granted access to the central IT support platform.

### AC2 — Submission
Given an employee is logged in, when they submit an IT incident or service request with all mandatory information, then the system should create the corresponding record.

### AC3 — Separate Record Types
Given an employee submits an incident or service request, when the submission is processed, then the system must create the appropriate separate record type.

### AC4 — Progress Tracking
Given an employee has submitted an incident or service request, when they access the tracking section, then they should be able to view its current stage.

### AC5 — Record Visibility
Given an employee is logged in, when they access their submissions, then they should only be able to view records they are authorised to access.

### AC6 — Submission Confirmation
Given an employee successfully submits a request or incident, when the record is created, then the system should send an email confirmation containing its unique reference number.

### AC7 — Self-Service Submission
Given an employee is authenticated, when they submit an incident or service request, then the submission must be associated with their own employee identity. They must not be able to change the requester identity to another employee.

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
