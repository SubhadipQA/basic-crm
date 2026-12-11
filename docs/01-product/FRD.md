# Functional Requirements Document (FRD)

## Core platform

### FR-CORE-001 Company profile
The system shall store the company legal/trading name, address, contact details, logo, currency, timezone, locale, and relevant tax registration details. Sensitive fields must be protected.

### FR-CORE-002 Users
An authorised administrator shall invite/create, deactivate, and manage users. Deactivation must preserve audit history and document ownership.

### FR-CORE-003 Roles and permissions
Administrators shall assign roles and permissions. Backend routes, APIs, jobs, exports, and service actions must enforce authorization.

### FR-CORE-004 Module manager
The system shall show available modules, dependencies, current status, and activation requirements. Activation/deactivation shall be audited.

### FR-CORE-005 Audit trail
Record actor, action, entity, entity identifier, timestamp, and safe change metadata for sensitive events. Do not store secrets or excessive personal data.

## Products/services

### FR-PROD-001 Catalogue
Create, view, edit, archive and search goods/services.

### FR-PROD-002 Item classification
Each item shall be classified as goods or service. Category and unit may be configured.

### FR-PROD-003 Pricing
Store configured purchase and selling prices using exact decimal handling. Price lists or customer-specific pricing are future scope unless approved.

### FR-PROD-004 Tax classification
Store tax classification/HSN/SAC references as configured. Tax calculation rules must be implemented only after approved tax requirements.

## Sales

### FR-SALES-001 Manual lead
An authorised user can create a lead with available contact, organisation, source, owner, status, notes, and next follow-up fields. External integration is not required.

### FR-SALES-002 Lead assignment
A permitted manager/admin can assign or reassign leads. The action is audited.

### FR-SALES-003 Activity history
Users can record calls, meetings, notes, tasks, and follow-up outcomes according to permissions.

### FR-SALES-004 Deal
A lead or customer may be associated with a deal/opportunity. Direct customer deals must be possible if configured.

### FR-SALES-005 Lead conversion
Conversion must avoid accidental duplicate contacts/organisations and preserve source history.

## Quotations

### FR-QUOTE-001 Create
Create a quotation for an existing customer/contact. A lead is optional.

### FR-QUOTE-002 Lines
Add goods/services, description snapshot, quantity, unit, unit price, discount, tax classification, and calculated totals.

### FR-QUOTE-003 Status
Support at least Draft, Issued, Accepted, Rejected, Expired, and Cancelled. Additional approval states require owner approval.

### FR-QUOTE-004 Revision
Issued quotations must not be silently overwritten. Revisions should create a version or new linked quotation while preserving prior versions.

### FR-QUOTE-005 PDF
Generate a printable PDF using approved company branding and template settings.

### FR-QUOTE-006 Conversion
If the Sales Orders module is enabled, an accepted quotation can be converted to an order without duplicating or changing the approved quotation snapshot.

## Cross-cutting requirements

- Validation errors must be clear and field-specific.
- Important actions must be auditable.
- All protected actions require backend authorization.
- Use pagination and server-side filtering for large lists.
- Use accessible labels, keyboard support, and responsive layouts.
- Every workflow must have positive, negative, permission, and regression tests.
