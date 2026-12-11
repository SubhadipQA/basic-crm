# Quotation Module Specification

## Objective

Create professional, traceable quotations for goods and services.

## Header fields (proposed)

- Quotation number.
- Customer/organisation and contact.
- Optional lead/deal reference.
- Issue date and validity date.
- Currency (INR initially unless approved otherwise).
- Billing/shipping details if required.
- Terms and conditions.
- Notes.
- Status and revision reference.
- Subtotal, discount, tax, rounding adjustment, grand total.

## Line fields (snapshot)

- Optional product reference.
- Item code/SKU snapshot.
- Description snapshot.
- Item type snapshot.
- Unit snapshot.
- Quantity.
- Unit price.
- Discount type/value.
- Tax classification/rate snapshot.
- Taxable amount.
- Tax amount.
- Line total.

## Workflow

Draft → Issued → Accepted / Rejected / Expired / Cancelled.

Approval status may be inserted if the owner approves a quotation approval workflow.

Issued quotations must not be silently edited. Revisions preserve previous versions and show their relationship.

## Calculation rules

- All calculations run server-side.
- Use exact decimal arithmetic.
- Define rounding precision and rounding stage explicitly.
- Tax treatment is configurable only under approved tax rules.
- Do not infer GST applicability solely from a percentage field.
- Clearly distinguish inclusive and exclusive pricing if both are supported.
- Store calculation inputs/snapshots so historical totals can be explained.

## PDF and print

- Use existing package PDF capability if suitable.
- Company logo and approved branding.
- Document number/date/validity.
- Customer details.
- Item rows and totals.
- Tax breakdown where applicable.
- Terms and authorised signature block if configured.
- PDF must match stored document totals.

## Acceptance criteria

- Quotation can be created for an existing customer without a lead.
- Goods and services can be mixed if approved.
- Invalid quantities/prices are rejected.
- Server-calculated totals match the approved calculation specification.
- Issued document snapshot is immutable through normal edit routes.
- Revision history is visible to authorised users.
- PDF values match database values.
- Permission checks cover view, create, edit, issue, approve, cancel, export.
