# Product Overview

## Product vision

Provide small businesses and startups with a practical, modular system to manage customer relationships, sales, quotations, products/services, and progressively add finance, inventory, purchasing, and HR capabilities.

## Target customers

- Small service businesses.
- Small trading and distribution businesses.
- Startups with a small sales team.
- Businesses that need quotations and customer records without e-commerce.
- Businesses that want to activate only the modules they need.

## Deployment model

One installation per customer/company. The initial model is not multi-tenant SaaS. Do not add tenant switching or shared-customer data architecture unless the owner approves a future change.

A company may have users and, if later approved, branches or departments within its own installation.

## Product principles

1. Modular: optional business modules can be activated as needed.
2. Practical: focus on daily small-business workflows.
3. Reuse: avoid rebuilding existing Laravel CRM capabilities unnecessarily.
4. Secure: least privilege and record-level access.
5. Auditable: retain history for important commercial and financial actions.
6. Extensible: future modules must not destabilise existing modules.
7. No e-commerce initially: no public storefront, cart, checkout, marketplace, or consumer order funnel.
8. India-ready: plan for INR, Indian address formats, GST, financial years, and later statutory requirements.

## Initial release scope

### Core
- Company profile and settings.
- User administration.
- Roles and permissions.
- Module registry and activation.
- Audit trail for sensitive actions.
- Document numbering configuration.

### Sales
- Organisations/companies and contacts.
- Manual lead creation.
- Lead assignment, notes, activities, and follow-up.
- Deals/opportunities and configurable statuses.
- Lead-to-customer/deal conversion, with duplicate checks.

### Products and services
- Goods and service item types.
- Categories, units, SKU/code, descriptions.
- Purchase and selling price fields where relevant.
- Tax classification fields, subject to validated tax rules.
- Product status and search.

### Quotations
- Create quotation directly for a customer or from a deal.
- Add goods/services, quantities, rates, discounts, and taxes.
- Draft, submit/approve if configured, issue, accept, reject, expire, revise.
- PDF output and print layout.
- Convert accepted quote to order if sales order module is enabled.
- Preserve a snapshot of issued line descriptions, prices, discounts, and tax details.

## Out of scope for initial release

- E-commerce storefront/cart/checkout.
- Marketplace integration.
- Automated external lead pipelines.
- Full accounting ledger and statutory filing.
- Payroll.
- Advanced warehouse management.
- Multi-tenant SaaS.
- Automated WhatsApp/SMS/email campaigns.
- AI-generated financial or legal advice.

## Success measures

- A business can configure the company and users.
- A service business can create a service quotation without inventory.
- A trading business can quote goods.
- A user can manually add and manage leads.
- Users see only permitted records/actions.
- Modules can be disabled without deleting data.
- Quotation history remains consistent after product catalogue changes.
- Core workflows have automated tests and documented acceptance evidence.
