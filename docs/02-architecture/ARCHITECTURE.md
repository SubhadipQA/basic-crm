# Target System Architecture

## Status

PROPOSED target architecture. Confirm after Phase 0 inspection.

## Architectural style

A modular monolith: one Laravel application and one relational database, with clear module boundaries. Do not introduce microservices for the initial small-business product.

## Layers

1. **Presentation:** Existing CRM Blade/Livewire components, adapted using approved UI conventions.
2. **Application:** Controllers, Form Requests, actions/use cases, policies.
3. **Domain/module:** Sales, Products, Quotations, Finance (future), Inventory (future), HR (future).
4. **Infrastructure:** Eloquent persistence, queues, cache, PDF, mail, file storage.
5. **Core platform:** Company settings, users, roles, permissions, module registry, audit, document sequences.

## Package strategy

- Inspect the exact Laravel CRM release and extension points.
- Prefer supported extension mechanisms and application-level code.
- Do not edit `vendor/`.
- Reuse existing CRM entities when they meet requirements.
- Do not duplicate organisations, contacts, leads, deals, products, quotations, orders, or invoices without a documented reason.
- If the package cannot safely support a required change, submit options and wait for owner approval.
- A fork is a last-resort, explicitly approved strategy with an update/maintenance plan.

## Proposed application organisation

Actual namespaces must follow repository conventions after inspection.

```text
app/
  Core/
    Modules/
    Company/
    Audit/
    Documents/
    Support/
  Modules/
    Products/
    Sales/
    Quotations/
    Finance/       # future
    Inventory/     # future
    HR/            # future
  Policies/
  Providers/
```

Do not create this structure blindly if the package already has a better established module structure.

## Module contracts

Each optional module should define:
- Stable module key and display name.
- Version.
- Dependencies (hard and optional).
- Activation requirements.
- Routes/navigation registration.
- Permissions.
- Migrations owned by the module.
- Jobs/events/listeners owned by the module.
- Tests.
- Data retention/deactivation behaviour.

## Cross-module communication

Prefer explicit service contracts, domain events, and well-defined application services. Avoid circular dependencies. Example: Quotations may reference Products through an application-level product lookup, but should store immutable line snapshots for issued documents.

## Reliability

- Use database transactions for multi-table state changes.
- Use idempotency for retried jobs and conversion actions.
- Use queues for slow non-interactive tasks.
- Provide safe error handling and observability.
- Avoid external integrations until approved.

## Architecture decisions requiring Phase 0

- Exact package extension APIs.
- Whether package modules can be selectively disabled at runtime.
- Whether package models can be extended safely.
- Existing tax/rounding behaviour.
- Existing PDF/template mechanisms.
- Migration ownership and package update strategy.
