# Module Management Specification

## Goals

Allow each installation to enable only the modules required by its business, without dynamically creating/deleting schema or losing data.

## Module states

- Available
- Disabled
- Pending configuration
- Enabled
- Suspended (future, if needed)
- Upgrade required (future)

## Activation workflow

1. Authorise administrator.
2. Load module metadata.
3. Verify module is installed and compatible.
4. Check hard dependencies.
5. Check configuration prerequisites.
6. Show the owner what will become available.
7. Activate in a transaction where possible.
8. Register navigation/routes according to supported architecture.
9. Ensure permissions are seeded or assigned safely.
10. Audit activation.

## Deactivation workflow

1. Authorise administrator.
2. Check dependent enabled modules.
3. Show operational impact and retained data.
4. Pause or disable module-specific scheduled work safely.
5. Deny module route/API/service access.
6. Preserve records and files.
7. Audit deactivation.

## Initial module dependency proposal

| Module | Hard dependencies | Optional relationship |
|---|---|---|
| Core | None | Always enabled |
| Contacts | Core | CRM foundation |
| Products | Core | Shared catalogue |
| Leads | Core, Contacts | Sales |
| Deals | Core, Contacts | Leads optional |
| Quotations | Core, Contacts, Products | Leads/deals optional |
| Sales Orders | Core, Contacts, Products | Quotations optional |
| Sales Invoices | Core, Contacts | Products/quotes as applicable |
| Finance | Core | Sales invoices, purchases |
| Inventory | Core, Products | Purchase |
| Purchase | Core, Products/Suppliers | Inventory optional |
| HR | Core | None |
| Payroll | HR, Finance | Statutory setup |

Dependencies must be refined against actual workflows. For example, a quotation may contain a custom non-catalogue line if that is approved.

## Security requirements

Module status is not an authorization substitute. Every backend route, API, job, export, and domain action must verify both:
- The module is enabled.
- The actor has the required permission and record scope.

## Data retention

Disabling a module never deletes data. Re-enabling restores access subject to compatibility and migration checks. Data retention, archival, and deletion policies must be documented separately.
