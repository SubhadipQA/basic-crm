# Architecture and Product Decision Log

Record decisions with date, status, rationale, and consequences. Do not silently change an approved decision.

| ID | Decision | Status | Owner decision / notes |
|---|---|---|---|
| D-001 | One installation per customer/company | APPROVED | Single-company deployment model |
| D-002 | Support goods and service businesses | APPROVED | Inventory optional |
| D-003 | Use Laravel CRM as foundation | PROPOSED | Must pass Phase 0 suitability and license review |
| D-004 | Adapt existing CRM UI | APPROVED | Preserve working UI patterns where possible |
| D-005 | AI approval mode | APPROVED | Plan approval before implementation |
| D-006 | Local Git initially | APPROVED | No remote push |
| D-007 | One agent, sequential roles | APPROVED | Multi-agent later |
| D-008 | Docker required | APPROVED | Local environment |
| D-009 | Modular monolith | PROPOSED | Confirm after package inspection |
| D-010 | MySQL | PROPOSED | Confirm package support/version |
| D-011 | PHP/Laravel versions | TO VERIFY | Must match exact package release |
| D-012 | Finance/accounting scope | TO DEFINE | Indian CA review required |
| D-013 | GST statutory behaviour | TO DEFINE | Validate current official rules |
| D-014 | HR/payroll statutory scope | TO DEFINE | Later phase and professional review |
| D-015 | Branches/multi-location | TO DECIDE | Not required in first release |
| D-016 | Backup/restore approach | TO DESIGN | Required before production |

## Decision record template

- ID:
- Date:
- Status: PROPOSED / APPROVED / REJECTED / SUPERSEDED
- Context:
- Options considered:
- Decision:
- Rationale:
- Consequences:
- Affected documents:
- Approved by:
