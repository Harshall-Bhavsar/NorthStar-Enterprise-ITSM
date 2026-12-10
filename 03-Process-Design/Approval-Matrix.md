# Northstar Enterprise ITSM
## Approval Matrix

| Attribute | Details |
|---|---|
| Document ID | APR-001 |
| Version | 1.0 Draft |
| Related Requirements | BR-005, BR-006, BR-007 |
| Status | Proposed — pending process-owner validation |

## 1. Purpose

Define approval requirements for selected Incident remediation activities and Service Requests.

## 2. Approved Stakeholder Decisions

| Decision ID | Decision | Status |
|---|---|---|
| TD-001 | Selected incident categories may require approval. | Superseded by TD-004 |
| TD-002 | Service Request approval depends on request type and business policy. | Approved |
| TD-004 | All incidents can be logged and investigated immediately. Approval applies only to selected sensitive remediation actions. | Approved |

## 3. Incident Approval Rules

- Incident registration must not require prior approval.
- Initial investigation and diagnosis must not be blocked by approval.
- Standard, pre-authorised recovery procedures may proceed without additional approval.
- Sensitive remediation actions must follow the applicable authorisation policy.
- Production-impacting changes must follow Change Management.

## 4. Service Request Approval Rules

| Request Type | Proposed Approval |
|---|---|
| General IT assistance | No approval |
| Standard software installation | Manager / Software Owner, according to policy |
| Laptop / hardware request | Reporting Manager; asset or budget approval where applicable |
| Standard application access | Reporting Manager + Application Owner |
| Privileged application access | Reporting Manager + Application Owner + Information Security |
| VPN access | Conditional approval based on access policy |
| Distribution list / group access | Group Owner; manager where required |

These rules are proposed and require validation by the relevant Northstar process owners.

## 5. Common Approval Controls

1. Requesters must not approve their own requests.
2. Approval decisions must retain approver identity, decision, timestamp and comments.
3. Rejections must include a reason and notify the requester.
4. Pending approvals must support reminders and escalation.
5. Multiple mandatory approvals must all be completed before fulfilment proceeds.
6. Approval requirements must be based on documented business policy.

## 6. Outstanding Decisions

- Define sensitive remediation actions requiring Information Security approval.
- Define the approval and budget thresholds for hardware.
- Confirm the software installation approval policy.
- Confirm VPN and group-access approval authorities.
- Define approval time limits, reminders and escalation paths.
- Confirm delegated approval and absence-handling rules.

## 7. Change History

| Version | Description |
|---|---|
| 1.0 | Initial approval matrix and TD-004 stakeholder decision recorded |
