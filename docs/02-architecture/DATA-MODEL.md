# Logical Data Model and Database Rules

## Important warning

This is a conceptual/logical model, not an instruction to create these tables verbatim. First inspect Laravel CRM migrations, models, relations, and package upgrade behaviour. Reuse existing tables where suitable. Do not create duplicate CRM entities.

## Core logical entities

### Company/configuration
- company_settings
- company_fiscal_years (future finance)
- company_sequences
- company_modules
- module_registry
- module_dependencies
- audit_logs
- document_templates

One installation represents one company. A `company_id` column on every table is not automatically required in this single-company deployment model. Do not add redundant tenant columns unless a future approved requirement needs branches or multi-tenant conversion.

### Reuse from CRM where suitable
- users
- roles
- permissions
- organisations/companies
- contacts
- leads
- deals
- products
- quotations/quotes
- orders
- invoices

Actual names and fields are TO VERIFY.

### Product catalogue logical fields
- id
- name
- code/SKU
- item_type: goods | service
- category reference
- description
- unit reference
- purchase_price (nullable where not relevant)
- selling_price
- tax classification reference
- HSN/SAC reference where applicable
- active/archived state
- timestamps

Supporting concepts: product_categories, units_of_measure, tax_categories, product_prices (future if price lists are approved).

### Quotation logical entities
- quotation header: number, customer/contact, optional deal, dates, status, currency, totals, notes, template, version relationship.
- quotation lines: product reference nullable where custom line permitted, immutable description/code/unit snapshots, quantity, unit price, discount snapshot, tax classification/rate snapshot, taxable amount, tax amount, line total.
- quotation revision/version history.
- approval history if approval workflow is enabled.

The final storage design must be aligned with existing CRM quote tables.

## Future finance logical entities

- chart_of_accounts
- journal_entries
- journal_lines
- payment_records
- payment_allocations
- expenses
- expense_categories
- supplier_bills
- credit_notes
- debit_notes
- tax registrations and tax summaries
- bank accounts and reconciliation records

Double-entry rule: every posted journal entry must balance (total debits = total credits) in the transaction currency and any required base currency. Posted entries must not be silently edited or deleted; use controlled reversal/correction.

## Future inventory logical entities

- suppliers
- warehouses
- stock_locations
- stock_movements
- stock_balances (derived/cache only if justified)
- goods_receipts
- purchase_orders
- stock_adjustments

Services must not create stock movements. Inventory is optional.

## Future HR logical entities

- employees
- departments
- designations
- employee_documents
- attendance_records
- leave_types
- leave_requests
- salary_structures
- payroll_runs
- payroll_entries
- statutory_deductions

Payroll is a separate later module and must be reviewed against current Indian rules.

## Database standards

- Use primary keys and foreign keys consistently with the host application.
- Add unique constraints for document numbers within the defined sequence scope.
- Use decimal precision appropriate to currency and quantity; never float/double for money.
- Store original document snapshots.
- Use explicit status fields and transition rules.
- Index common filters, foreign keys, status, date, and lookup fields.
- Define delete behaviour deliberately; prefer archive/soft delete for business records where appropriate.
- Use migrations that are reversible where practical.
- Never run destructive migrations on real data without an approved backup and migration plan.
- Document every schema change and data backfill.
