# US-003 — Sequential Multi-Level Approvals

**Epic:** Request Approval and Fulfilment Management  
**Priority:** Must Have  
**Status:** Draft

## User Story

As an IT Service Management Process Owner, I want the system to process multiple approval levels sequentially, so that each request receives approval from the required stakeholders in the correct order before fulfilment begins.

## Acceptance Criteria

### AC1 — First-Level Approval
Given a service request requires approval from multiple stakeholders, when the request is submitted, then the system must send it to the first designated approver.

### AC2 — Sequential Approval Routing
Given the first approver has approved the request, when the approval decision is recorded, then the system must route the request to the next designated approver in the approval sequence.

### AC3 — Approval Dependency
Given a request requires multiple approvals, when an earlier approval is still pending, then the system must not send the request to the subsequent approver.

### AC4 — Complete Approval
Given a request requires multiple approvals, when all designated approvers have approved it, then the system must mark the approval process as approved and allow the request to proceed to fulfilment.

### AC5 — Rejection Handling
Given a request is awaiting approval, when any designated approver rejects it, then the system must stop the remaining approval sequence and prevent the request from proceeding to fulfilment.

### AC6 — Approval Status Visibility
Given a request is undergoing a multi-level approval process, when an authorised user views the request, then the system should display its current approval status and pending approval stage.

### AC7 — Approval Decision Recording
Given an approver makes an approval decision, when the decision is submitted, then the system must record the approver identity, decision, timestamp, and comments where provided.

### AC8 — No Self-Approval
Given a user is both the requester and a designated approver, when the request enters the approval process, then the system must not allow that user to approve their own request.
