# US-004 — Rejection and Employee Notifications

**Epic:** Request Approval and Fulfilment Management  
**Priority:** Must Have  
**Status:** Draft

## User Story

As an IT Service Management Process Owner, I want the system to notify employees about approval decisions and rejection reasons, so that employees understand the outcome of their requests and know what action is required.

## Acceptance Criteria

### AC1 — Approval Notification
Given an employee's service request has been approved by all required approvers, when the approval process is completed, then the system must notify the employee through email and the employee portal.

### AC2 — Rejection Notification
Given an approver rejects an employee's service request, when the rejection decision is recorded, then the system must notify the employee through email and the employee portal.

### AC3 — Mandatory Rejection Reason
Given an approver rejects a service request, when the approver submits the rejection decision, then the system must require a rejection reason before recording the decision.

### AC4 — Rejection Details Visibility
Given an employee receives a rejection notification, when they view the notification or request details, then the system must display the rejecting approver's name and rejection reason or comments.

### AC5 — Request Reference
Given an employee receives an approval or rejection notification, when the notification is generated, then it must contain the unique service request reference number.

### AC6 — Rejection Stops Fulfilment
Given a service request is rejected by any designated approver, when the rejection is recorded, then the system must stop further approval processing and prevent fulfilment from starting.

### AC7 — Correctable Rejection
Given an approver rejects a service request and classifies the rejection as correctable, when the employee accesses the rejected request, then the system must allow the employee to update the existing request and resubmit it for approval.

### AC8 — Non-Correctable Rejection
Given an approver rejects a service request and classifies the rejection as non-correctable, when the rejection is recorded, then the system must prevent resubmission of the same request and require the employee to submit a new request if the requirement still exists.

### AC9 — Resubmission Audit History
Given an employee resubmits a correctable rejected request, when the request enters the approval process again, then the system must retain the original rejection decision, comments, approver identity, and timestamp while recording the new submission and approval cycle.

### AC10 — Notification Audit
Given an approval or rejection notification is generated, when the notification is processed, then the system should retain a traceable record of the notification event and its associated request.

### AC11 — Notification Delivery Failure
Given an approval or rejection notification cannot be delivered through a notification channel, when the delivery failure is identified, then the system should retain the failure information for authorised support personnel to investigate.
