# NorthStar Enterprise ITSM
## As-Is Process — Current IT Support

| Attribute | Details |
|---|---|
| Project | NorthStar Enterprise ITSM |
| Organisation | NorthStar Bank Ltd. |
| Document ID | ASIS-001 |
| Related Business Requirement | BR-001 |
| Status | Draft — Pending stakeholder validation |
| Prepared By | Harshal Bhavsar |

## 1. Purpose

This document captures the current IT support process at NorthStar Bank, including how employees submit IT issues and service requests, how approvals are handled, and how support teams process and communicate the outcome.

The objective is to identify operational inefficiencies and establish a baseline for designing the future-state process.

## 2. Current Process Overview

Currently, employees initiate IT support requests through email by contacting their respective managers.

The manager reviews the submission and, where approval is required, forwards the request to the relevant support department.

The support department manually creates a ticket in the existing system and processes the request.

Certain incidents require manager approval; however, the criteria determining which incidents require approval have not yet been established.

Employees receive email communication when requests are rejected or completed. There is no central employee-facing mechanism for tracking the progress of submissions.

## 3. As-Is Process Flow

1. Employee identifies an IT issue or service requirement.
2. Employee submits the issue or service request to their respective manager through email.
3. Manager receives and reviews the submission.
4. The manager determines the review outcome:

   **A. Approved submission**
   - Manager approves the submission.
   - Manager forwards it to the relevant support department.
   - Support personnel manually create a ticket in the existing system.
   - Support team processes the ticket.

   **B. Incomplete submission**
   - Manager returns the submission to the employee for additional information or corrections.
   - Employee refines the submission.
   - Employee resends the corrected submission to the same manager.
   - Manager reviews the submission again.
   - If approved, the manager forwards it to the relevant support department.

   **C. Rejected submission**
   - Manager rejects the submission.
   - Manager communicates the rejection to the employee through email.

5. Once the support team completes the work, it emails the employee to communicate completion.

## 4. Current-State Process Characteristics

| Process Area | Current Approach |
|---|---|
| Submission | Employee sends an email to the manager |
| Manager approval | Required for selected incidents; service request approval policy requires further validation |
| Rejection communication | Manager replies to employee by email |
| Department handoff | Manager forwards approved submission by email |
| Ticket creation | Support team manually creates a ticket in the existing system |
| Fulfilment | Support department processes the ticket |
| Completion notification | Support team emails the employee |
| Employee tracking | No central tracking mechanism |

## 5. Identified Business Challenges

### 5.1 Manual Submission and Handoffs
Email-based submission and forwarding create additional administrative effort and increase the time required to initiate support activities.

### 5.2 Delayed Processing
Limited support-team capacity, combined with manual handoffs, contributes to request backlogs and delayed fulfilment.

### 5.3 Limited Process Transparency
Employees cannot independently view the current status of their submissions through a central platform.

### 5.4 Operational Inefficiency
Managers and support teams spend time handling email communication and manually transferring information between process participants.

### 5.5 Reduced Employee Confidence
Delays and limited visibility into progress can negatively affect employee confidence in the IT support function.

## 6. Business Impact

- Increased time between initial submission and support-team processing.
- Increased administrative workload for managers and support personnel.
- Reduced visibility into outstanding requests.
- Difficulty monitoring turnaround times and operational backlogs.
- Inconsistent employee experience across support interactions.

## 7. Open Questions and Assumptions

| ID | Open Question | Status |
|---|---|---|
| OQ-001 | What criteria determine which incidents require manager approval? | Open |
| OQ-002 | What approval policy applies to different categories of service requests? | Open |
| OQ-003 | Which existing ticketing system is currently used by support teams? | Open |
| OQ-004 | How are tickets prioritised and assigned after manual creation? | Open |
| OQ-005 | Are employees notified when a ticket is accepted or moved to another stage? | Open |
| OQ-006 | Are there defined response and resolution targets in the existing process? | Open |
| OQ-007 | Does the employee receive a ticket reference number after creation? | Open |

## 8. Initial Improvement Opportunities

The following are opportunities to evaluate during To-Be process design, not approved solution decisions:

- Introduce a central employee-facing IT support platform.
- Provide separate submission paths for incidents and service requests.
- Reduce unnecessary email-based handoffs.
- Standardise approval and fulfilment workflows.
- Enable employees to track submission progress.
- Introduce automated notifications and measurable service targets.
- Improve operational visibility into support-team backlogs.

## 9. Traceability

| Reference | Description |
|---|---|
| BR-001 | Central IT Support Platform |
| US-001 | Central IT Support Portal for Employees |
| Related future requirements | BR-002, BR-003, BR-005, BR-007 and BR-008 |

## 10. Change History

| Version | Description |
|---|---|
| 0.1 | Initial As-Is process documented based on stakeholder discovery and validation answers |
