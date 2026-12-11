# User Stories and Acceptance Criteria

## US-CORE-01 Enable a module
As a company administrator, I want to enable an optional module so that the application exposes only the business capabilities my company needs.

Acceptance:
- The module's hard dependencies are checked.
- Missing prerequisites are shown clearly.
- Only an authorised administrator can activate it.
- Activation is audited.
- Routes/actions become available only after successful activation.
- Repeated activation is safe/idempotent.

## US-CORE-02 Disable a module
As a company administrator, I want to disable a module without losing its data.

Acceptance:
- Confirmation explains operational impact.
- Active dependencies are checked.
- Data is retained.
- Module routes/actions/jobs are blocked or paused safely.
- Re-enabling restores access to retained data.
- Action is audited.

## US-PROD-01 Create a service
As an authorised user, I want to create a service item so that it can be added to a quotation without stock tracking.

Acceptance:
- Type is Service.
- SKU/code can be optional or unique according to approved rules.
- Unit and selling price can be configured.
- No inventory movement is created.

## US-SALES-01 Create a manual lead
As a sales user, I want to enter a lead manually.

Acceptance:
- No external integration is required.
- Required fields are validated.
- Owner/assignment is set according to permission.
- The user can add notes and next follow-up.
- Unauthorized users cannot view/edit the record.

## US-QUOTE-01 Create a quotation
As a sales user, I want to create a quotation for a customer.

Acceptance:
- Lead is optional.
- At least one valid line is required before issue.
- Totals are calculated server-side.
- Issued content is snapshotted.
- User can preview/print PDF.
- Unauthorized approval/issue actions are denied.

## US-QUOTE-02 Preserve quotation history
As a business owner, I want issued quotation details preserved even when the product catalogue changes.

Acceptance:
- Issued line description, SKU, unit, price, discount and tax snapshot remain unchanged.
- A revision is traceable to the prior version.
- Audit history records the actor and timestamp.

## US-SEC-01 Restrict records
As a sales manager, I want users to see only records within their permitted scope.

Acceptance:
- Own/team/all scopes are enforced server-side.
- Changing a record ID in a URL/API does not bypass access.
- Exports and background jobs apply the same scope.
