# Roles, Permissions and Record Scope

## Principles

- Deny by default.
- Assign permissions through roles; allow direct exceptions only if explicitly approved.
- Separate role permissions from record visibility.
- Enforce access on the server for UI, routes, APIs, exports, background jobs, and services.
- Do not rely on hiding menu items.

## Proposed roles

| Role | Typical scope |
|---|---|
| Owner / System Administrator | All business modules and configuration |
| Sales Manager | Sales team records, sales reports, quotation approval if granted |
| Sales Executive | Own/assigned leads, contacts, deals, quotations |
| Accountant | Invoices, payments, expenses and finance when enabled |
| Purchase Manager | Suppliers, purchase orders and receiving when enabled |
| Inventory User | Stock operations when enabled |
| HR Manager | Employee, attendance, leave and payroll when enabled |
| Employee | Own profile and permitted self-service actions |
| Read-only Auditor | Read-only access explicitly granted |

Roles are templates, not immutable hard-coded identities. An owner can create custom roles.

## Permission naming proposal

Use consistent names, adapting to package conventions:

- contacts.view / contacts.create / contacts.update / contacts.archive
- leads.view / leads.create / leads.update / leads.assign / leads.convert
- deals.view / deals.create / deals.update / deals.close
- products.view / products.create / products.update / products.archive
- quotations.view / quotations.create / quotations.update
- quotations.issue / quotations.approve / quotations.cancel
- invoices.view / invoices.create / invoices.issue
- finance.reports.view
- modules.manage
- users.manage
- roles.manage
- audit.view

## Record scopes

A permission may be constrained by one of:
- Own records.
- Assigned records.
- Team records.
- All company records.

Do not encode record scope only in the role name. Define a consistent scope policy and test it.

## Example Sales Executive matrix

| Action | Suggested access |
|---|---|
| View assigned leads | Yes |
| Create leads | Yes |
| Edit assigned leads | Yes |
| Edit all leads | No |
| Delete/archive leads | No by default |
| View quotations | Own/assigned |
| Create quotations | Yes |
| Issue quotations | Configurable |
| Approve quotations | No by default |
| View finance reports | No |
| Manage users/roles | No |

## Permission test requirements

Test both allowed and denied cases, including:
- Direct URL access.
- Modified record IDs.
- API requests.
- Exports.
- Background jobs.
- Cross-team record access.
- Deactivated user.
- Disabled module.
- Permission removed after login/session creation.
