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
