# Indian Finance and GST — Future Module Specification

## Status

Future phase. Not approved for implementation until scope, accounting policy, tax rules, and professional review are complete.

## Design principles

- Double-entry accounting.
- Immutable posted transactions with reversal/correction.
- Financial year support (typically April–March; configurable where required).
- INR and exact decimal arithmetic.
- GST registration and place-of-supply aware design.
- Traceable tax calculations.
- Audit trail and controlled period closing.
- Import/export and reconciliation requirements defined before build.

## Potential scope

- Chart of accounts.
- Journal entries and ledger.
- Customer receivables.
- Supplier payables.
- Payment receipt and payment allocation.
- Expenses.
- Purchase bills.
- Credit notes and debit notes.
- Bank accounts and reconciliation.
- GST tax summaries and reports.
- Trial balance, profit and loss, balance sheet, cash flow as approved.

## GST considerations to specify

- GSTIN and registration state.
- Registered/unregistered customer handling.
- Place of supply.
- Intra-state/inter-state classification.
- CGST/SGST/IGST and applicable cess.
- HSN/SAC.
- Tax-inclusive/exclusive prices.
- Exempt, nil-rated, zero-rated, and non-GST treatment where applicable.
- Reverse charge where applicable.
- Credit/debit note handling.
- Document numbering and invoice requirements.
- Return/report reconciliation and export.

Do not implement legal tax rules from assumptions. Validate against current official GST material and an Indian Chartered Accountant.

## Accounting invariants

- Journal debits equal credits.
- Posted entries are not silently edited/deleted.
- Reversal links to original entry.
- Payment allocation cannot exceed available unapplied amount unless an approved credit/refund workflow exists.
- Closed periods reject unauthorised backdated postings.
- Reports reconcile to underlying ledger entries.

## Explicit exclusions until separately approved

- Claim of automatic statutory compliance.
- Direct GST portal filing.
- E-invoice/e-way bill integrations.
- Tax advice or automatic legal interpretations.
- Payroll statutory calculations.
