# Business Requirements Document (BRD)

## 1. Business problem

Small businesses often use disconnected spreadsheets, documents, and messaging tools to track customers, leads, product/service pricing, and quotations. The product aims to provide one manageable system with optional modules.

## 2. Business objectives

- Centralise customer and sales information.
- Standardise quotations.
- Reuse a shared catalogue of goods and services.
- Control employee access.
- Allow businesses to start small and enable modules later.
- Provide a foundation for Indian finance and HR modules.

## 3. Stakeholders

| Stakeholder | Interest |
|---|---|
| Business owner/admin | Configuration, oversight, approvals |
| Sales manager | Team pipeline and sales reporting |
| Sales executive | Assigned leads, customers, quotations |
| Accountant | Invoices, payments, finance when enabled |
| Operations/purchase user | Purchase and inventory when enabled |
| HR manager | Employee and payroll functions when enabled |
| System maintainer | Updates, backup, security |

## 4. Business requirements

- BR-001: Each installation represents one company.
- BR-002: Goods and service businesses are supported.
- BR-003: Optional modules can be activated by an authorised administrator.
- BR-004: Disabling a module does not erase its data.
- BR-005: Leads can be entered manually without an external source.
- BR-006: Leads can be assigned and followed up.
- BR-007: Quotations can be created without a lead.
- BR-008: Products and services are reusable across sales documents.
- BR-009: Access can be restricted by role, action, and record ownership/team.
- BR-010: Commercial documents retain issued values as historical snapshots.
- BR-011: Future finance functionality must support Indian business requirements after professional validation.
- BR-012: No e-commerce capability is required in the initial release.

## 5. Business constraints

- One-company installation.
- Local Docker development.
- Local Git only at first.
- No AI commit/push/merge/deploy without separate explicit approval.
- Existing Laravel CRM functionality must be inspected before replacement.
- Production hosting is undecided.

## 6. Assumptions requiring validation

- Exact Laravel CRM package version and license.
- PHP and Laravel compatibility.
- Existing model/table suitability.
- Existing quotation/invoice tax calculation behaviour.
- Whether package customisation can be achieved without a maintained fork.
- Exact GST and accounting requirements.
