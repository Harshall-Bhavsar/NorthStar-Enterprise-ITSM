# US-006 — Pending Approvals, Reminders and Escalation

**Epic:** Request Approval and Fulfilment Management  
**Priority:** Must Have  
**Status:** Draft

## User Story

As an IT Service Management Process Owner, I want the system to monitor pending approvals and send reminders or escalations when approval actions are delayed, so that service requests are processed within defined timelines and do not remain unattended.

## Acceptance Criteria

### AC1 — Pending Approval Visibility
Given a service request is awaiting approval, when an authorised approver accesses their pending approvals, then the system must display the requests requiring their action.

### AC2 — Approval Assignment Notification
Given a service request reaches an approver's approval queue, when the approval task is assigned, then the system must notify the approver through email and the employee portal's relevant approval interface.

### AC3 — Approval Due Date
Given an approval task is created, when the system assigns the task to an approver, then the system should calculate and display its due date based on the applicable approval policy.

### AC4 — First Reminder
Given an approval remains pending beyond its configured reminder threshold, when the threshold is reached, then the system must send a reminder to the designated approver.

### AC5 — Repeated Reminder
Given an approval remains pending after the first reminder, when the next configured reminder threshold is reached, then the system should send another reminder according to the applicable approval policy.

### AC6 — Approval Escalation
Given an approval remains pending beyond its configured escalation threshold, when the threshold is reached, then the system must escalate the pending approval to the designated escalation authority.

### AC7 — Escalation Notification
Given an approval is escalated, when the escalation action is processed, then the system must notify the designated escalation authority and retain the escalation details.

### AC8 — Alternate Approver Reassignment
Given an approval remains pending after escalation, when the designated escalation authority determines that reassignment is required, then the system must allow the approval to be reassigned to an authorised alternate approver while preserving the original approval history.

### AC9 — Approval Completion
Given an approver has submitted an approval or rejection decision, when the decision is recorded, then the system must stop further reminders and escalation actions for that approval task.

### AC10 — Approval Timeline Tracking
Given a service request has one or more pending approvals, when an authorised user views the request, then the system should display the pending duration, reminder history, and escalation status.

### AC11 — Configurable Reminder and Escalation Rules
Given approval timelines differ across request categories, when an authorised administrator maintains approval policies, then the system must apply the configured reminder and escalation thresholds to the relevant approval tasks.

### AC12 — Separate Escalation Record Creation
Given an approval exceeds its configured escalation threshold, when the escalation is triggered, then the system must create a separate Approval Escalation Record linked to the original approval and service request.

### AC13 — Escalation Stakeholder Identification
Given an Approval Escalation Record is created, when the system identifies the responsible stakeholders, then it must capture the original approver, responsible department, department head, and relevant reporting managers.

### AC14 — Escalation Stakeholder Notification
Given an Approval Escalation Record is created, when the escalation is initiated, then the system must notify the responsible department head, original approver, and relevant reporting managers through the configured notification channels.

### AC15 — Escalation Accountability
Given an Approval Escalation Record has been created, when an authorised stakeholder reviews the record, then the system must display its ownership, current status, escalation reason, associated approval, and service request reference.

### AC16 — Escalation Audit History
Given an approval reminder, reassignment, or escalation action is triggered, when the action is processed, then the system must retain a traceable record of the action, timestamp, responsible user or recipient, and associated request.
