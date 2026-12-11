# Product and Service Module Specification

## Objective

Provide a reusable business catalogue for goods and services. This is not an e-commerce catalogue.

## Scope

- Create, view, update, archive and search items.
- Classify item as Goods or Service.
- Categories and units of measure.
- SKU/item code, description, status.
- Purchase and selling price where relevant.
- Tax classification and HSN/SAC reference fields where configured.
- Reuse items in quotations and later sales/purchase documents.

## Exclusions initially

- Public product pages.
- Shopping cart or checkout.
- Online payment.
- Marketplace synchronisation.
- Complex variants/bundles unless approved.
- Stock ledger/warehouse operations until Inventory phase.

## Data rules

- Reuse existing CRM product model/table where suitable.
- Goods and services share catalogue identity but have explicit type.
- Service items do not create inventory movements.
- Do not hard-delete items referenced by issued documents.
- Issued document lines store snapshots, not just live product references.
- Monetary values use exact decimal handling.

## Acceptance criteria

- User with permission can create a good.
- User with permission can create a service.
- Required fields and uniqueness are validated.
- Archived products cannot be newly selected unless an approved exception exists.
- Existing quotation snapshots remain unchanged after catalogue edits.
- Users without permission cannot access product management endpoints.
