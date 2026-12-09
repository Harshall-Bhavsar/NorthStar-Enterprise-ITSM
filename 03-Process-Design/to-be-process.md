# Northstar Enterprise ITSM
## To-Be Process — Future IT Support

| Attribute | Details |
|---|---|
| Project | Northstar Enterprise ITSM |
| Organisation | Northstar Bank Ltd. |
| Document ID | TOBE-001 |
| Related Business Requirement | BR-001 |
| Related User Story | US-001 |
| Status | Proposed — Pending detailed stakeholder validation |
| Prepared By | Business Analyst |

## 1. Purpose

This document defines the proposed future-state IT support process for Northstar Bank.

The objective is to establish a central employee-facing platform for submitting IT incidents and service requests, applying appropriate approval and fulfilment workflows, and providing employees with visibility into submission progress.

## 2. Future-State Objectives

- Provide a single entry point for employee IT support.
- Maintain separate Incident and Service Request processes.
- Reduce manual email-based handoffs.
- Automate record creation, notifications and appropriate approvals.
- Improve support-team routing and fulfilment visibility.
- Allow employees to track their incidents and service requests.
- Improve operational accountability and reporting.

## 3. Future-State Process Overview

Employees authenticate to the Northstar IT Support Portal and select one of two options:

1. Report an IT Incident.
2. Request an IT Service.

The system creates the appropriate record and evaluates the applicable process rules.

Selected incident categories and defined service request types may require approval. Submissions not requiring approval proceed through their respective fulfilment processes.

Employees can track both types of submissions through the portal.

## 4. Incident Management — To-Be Process

1. Employee authenticates to the central IT Support Portal.
2. Employee selects Report an Incident.
3. Employee provides the required information, including affected service, description and relevant impact details.
4. System validates mandatory information.
5. System creates a separate Incident record and generates a unique reference number.
6. System classifies the incident using defined categorisation and prioritisation rules.
7. System evaluates whether the incident category requires approval.

   **A. Approval required**
   - The system initiates the applicable approval workflow.
   - The authorised approver reviews the incident.
   - If approved, the incident proceeds to support assignment.
   - If rejected, the employee receives the appropriate notification and reason.

   **B. Approval not required**
   - The incident proceeds directly to support assignment.

8. The incident is assigned to the appropriate support team.
9. Support personnel investigate and resolve the incident.
10. The employee receives relevant notifications and can track progress through the portal.
11. Resolution and closure follow the agreed incident management process.

## 5. Service Request Management — To-Be Process

1. Employee authenticates to the central IT Support Portal.
2. Employee selects Request a Service.
3. Employee selects the required catalog item.
4. Employee completes the service request form and provides mandatory information.
5. System validates the submission.
6. System creates the appropriate Request and Requested Item records.
7. System evaluates the approval requirements based on the selected catalog item and applicable business policy.

   **A. Approval required**
   - The system sends the approval request to the authorised approver.
   - The approver reviews the submission.
   - Approved requests proceed to fulfilment.
   - Rejected requests are communicated to the employee with the rejection reason.

   **B. Approval not required**
   - The request proceeds directly to fulfilment.

8. The relevant support team receives the fulfilment task.
9. Support personnel process and complete the request.
10. The employee receives notifications and can track progress through the portal.
11. The request is marked complete after fulfilment.

## 6. Employee Tracking and Notifications

The portal will provide employees with visibility into their own authorised submissions.

Employees should be able to:

- View their submitted incidents and service requests.
- View unique reference numbers.
- View the current employee-facing status.
- Receive submission confirmation.
- Receive relevant approval and rejection notifications.
- Receive updates when additional information is required.
- Receive completion or resolution notifications.

Internal support notes, restricted information and other employees' records must not be exposed through the employee-facing portal.

## 7. Proposed Process Controls

| Control Area | Proposed Control |
|---|---|
| Authentication | Only authenticated and authorised employees can access the portal. |
| Record creation | Separate Incident and Service Request records. |
| Approval | Conditional approval based on documented business rules. |
| Identity | Submission associated with the authenticated employee. |
| Visibility | Employees can view only records they are authorised to access. |
| Notifications | Automated notifications for defined process events. |
| Auditability | Retain traceable records of approvals and important process activities. |
| Fulfilment | Assign tasks to authorised support teams. |

## 8. Stakeholder Decisions

| ID | Decision | Agreed Direction |
|---|---|---|
| TD-001 | Incident approval | Selected incident categories require approval. |
| TD-002 | Service Request approval | Approval depends on request type and business policy. |
| TD-003 | Employee tracking | Employees can track both incidents and service requests. |

## 9. Open Design Decisions

| ID | Question | Status |
|---|---|---|
| OQ-001 | Which incident categories require approval? | Open |
| OQ-002 | Who is authorised to approve selected incidents? | Open |
| OQ-003 | Which service catalog items require approval? | Open |
| OQ-004 | Who approves each type of service request? | Open |
| OQ-005 | What should happen when an approval is rejected or times out? | Open |
| OQ-006 | What employee-facing status labels should be displayed? | Open |
| OQ-007 | What notification events and communication templates are required? | Open |
| OQ-008 | What are the support assignment and escalation rules? | Open |

## 10. ServiceNow Capability Mapping

| Business Need | Proposed ServiceNow Capability |
|---|---|
| Employee portal | Employee Center / Service Portal |
| Incident submission | Incident Management |
| Service request submission | Service Catalog |
| Conditional approvals | Approval workflows / Flow Designer |
| Record creation | Record Producers and Catalog Items |
| Request fulfilment | Requested Items and fulfilment tasks |
| Assignment | Assignment Rules / Flow Designer |
| Employee notifications | Notification framework |
| Employee tracking | Portal record visibility |
| Access control | Roles, ACLs and appropriate record-level controls |

## 11. Traceability

| Reference | Description |
|---|---|
| BR-001 | Central IT Support Platform |
| US-001 | Central IT Support Portal for Employees |
| AC1–AC7 | Authentication, submission, separate records, tracking, visibility, notifications and identity |
| ASIS-001 | Current IT Support Process |
| TD-001–TD-003 | Approved To-Be stakeholder directions |

## 12. Change History

| Version | Description |
|---|---|
| 0.1 | Initial future-state process based on stakeholder decisions |
