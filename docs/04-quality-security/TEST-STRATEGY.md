# Test Strategy

## Test layers

1. Unit tests — calculation and domain rules.
2. Feature tests — user workflows and HTTP/Livewire actions.
3. Authorization tests — roles, scopes, denied access.
4. Integration tests — database, PDF, queue, mail fakes.
5. Regression tests — existing CRM functionality.
6. Security tests — IDOR, validation, upload, module enforcement.
7. UI smoke tests — key screens and responsive behaviour.
8. Release tests — clean install, migration, backup/restore.

## Required test cases by module

### Core
- User activation/deactivation.
- Role assignment.
- Permission denial.
- Module activation with dependencies.
- Module deactivation retains data.
- Disabled module direct route/API access denied.

### Products
- Create goods.
- Create service.
- Duplicate SKU handling.
- Archive and selection behaviour.
- Historical document snapshot unaffected by product edits.

### Sales
- Manual lead creation.
- Required field validation.
- Assignment and reassignment.
- Own/team/all record scope.
- Duplicate warning.
- Lead conversion and duplicate prevention.
- Direct quotation without lead.

### Quotations
- Create draft.
- Add goods/service lines.
- Quantity and price validation.
- Discount calculations.
- Tax calculation test vectors approved by owner.
- Issue and PDF generation.
- Revision and history.
- Prevent silent modification after issue.
- Unauthorized issue/approve/cancel denied.

## Test data

Use synthetic data only. Do not copy production personal/financial data into tests or AI prompts.

## Test evidence

For each run record:
- Date/time.
- Commit/hash if applicable.
- Environment/container versions.
- Command.
- Pass/fail/skip count.
- Failure details.
- Known limitations.

## Definition of Done

A task is done only when:
- Approved requirements are implemented.
- Required tests pass.
- Authorization tests pass.
- Security review has no unresolved critical/high finding.
- Documentation is updated.
- No unrelated files are changed.
- Completion report is delivered.
- Owner accepts the work.
