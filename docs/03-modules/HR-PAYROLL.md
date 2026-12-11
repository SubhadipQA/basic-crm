# HR and Payroll — Future Module Specification

## Status

Future phase. Do not implement in the initial sales release.

## Potential HR scope

- Employee profile and employment history.
- Department and designation.
- Employee documents.
- Attendance and shifts.
- Leave types, balances, requests, and approvals.
- Holiday calendar.
- Employee self-service.

## Potential payroll scope

- Salary structures and components.
- Payroll periods and runs.
- Earnings and deductions.
- Payslips.
- Reimbursements.
- Statutory deductions and employer contributions.
- Payroll accounting export/posting.

## India-specific considerations

PF, ESI, professional tax, TDS, minimum wage, state-specific rules, eligibility thresholds, and filing requirements change and depend on employee/company circumstances. Do not hard-code assumptions. Maintain effective dates and configuration, and obtain qualified Indian payroll/legal review.

## Security

Employee and payroll information is highly sensitive. Apply separate permissions, field-level restrictions where necessary, private document storage, audit logging, and strict export controls.
