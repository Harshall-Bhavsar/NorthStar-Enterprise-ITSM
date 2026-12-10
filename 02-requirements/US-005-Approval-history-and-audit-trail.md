# US-005 — Approval History and Audit Trail

**Epic:** Request Approval and Fulfilment Management  
**Priority:** Must Have  
**Status:** Draft

## User Story

As an IT Service Management Process Owner, I want the system to maintain a complete and traceable history of approval activities, so that authorised stakeholders can review approval decisions, track accountability, and support internal audits.

## Acceptance Criteria

### AC1 — Approval Decision History
Given a service request has entered the approval process, when an approver makes an approval decision, then the system must record the decision in the request's approval history.

### AC2 — Approver Identification
Given an approval decision is recorded, when an authorised user views the approval history, then the system must display the identity and role of the approver who made the decision.

### AC3 — Decision Timestamp
Given an approver submits an approval or rejection decision, when the decision is recorded, then the system must capture its date and time.

### AC4 — Decision Comments
Given an approver submits an approval or rejection decision with comments, when the decision is recorded, then the system must retain those comments in the approval history.

### AC5 — Approval Sequence History
Given a service request requires multiple approval levels, when an authorised user views its approval history, then the system must display the approval stages in their actual execution order, including pending, approved, and rejected decisions.

### AC6 — Resubmission History
Given an employee resubmits a correctable rejected request, when a new approval cycle begins, then the system must preserve the previous approval cycle and record the new cycle separately.

### AC7 — Approval Rule Reference
Given a service request enters an approval process, when the approval history is generated, then the system should retain a reference to the approval policy or rule applied to that request.

### AC8 — Audit Record Protection
Given an approval decision has been recorded, when a user attempts to modify or delete its historical record, then the system must prevent unauthorised modification or deletion.

### AC9 — Role-Based Audit Visibility
Given an authorised stakeholder accesses a service request's approval history, when they view the audit information, then the system must display only the information permitted by their assigned access role.

### AC10 — Audit History Availability
Given an authorised stakeholder needs to review a service request, when they access its approval history, then the system must make the available approval records accessible for review and investigation.

### AC11 — Audit Record Correction
Given an approval decision has already been recorded, when an authorised user identifies an error in the historical record, then the system must preserve the original entry and record any correction as a separate traceable audit entry.

### AC12 — Audit Record Retention
Given approval history records are maintained by the system, when records reach their applicable retention period, then the system must manage them according to NorthStar's approved records-retention policy.
