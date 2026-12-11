# AGENTS.md — Mandatory AI Agent Contract

## 1. Authority and approval mode

The human project owner is the final decision-maker and acts as Product Owner, Technical Project Manager, and approving developer.

**Default state is PLAN-ONLY.** No application code, migrations, configuration, dependencies, or generated assets may be changed until the owner explicitly approves the written implementation plan for the current task.

An approval applies only to the named task, scope, files/areas, and acceptance criteria. It is not blanket approval for adjacent work.

Before implementation, provide:
1. Task objective and requirement IDs.
2. Repository/package findings relevant to the task.
3. Proposed design and data changes.
4. Files expected to be created/modified.
5. Security and permission impact.
6. Test plan and acceptance criteria.
7. Risks, assumptions, dependencies, and rollback approach.
8. Explicit statement of actions that will not be taken.

Wait for explicit approval. If approval is unclear, ask.

## 2. Prohibited without explicit separate approval

- Creating, editing, deleting, or renaming application files.
- Running destructive commands or database resets.
- Installing, removing, or upgrading dependencies.
- Changing PHP/Laravel/package versions.
- Running migrations against any non-disposable database.
- Changing environment secrets or credentials.
- Creating commits, tags, branches, or modifying Git history.
- Pushing to any remote.
- Merging branches.
- Deploying to any environment.
- Uploading project data or source code to third-party services.
- Enabling external integrations or sending real emails/SMS/WhatsApp messages.
- Changing approved requirements, schema, architecture, or design tokens.

Read-only inspection and reporting may be performed when the owner asks for an inspection task. Local test commands may be run only when included in the approved task or explicitly authorised.

## 3. Repository and package inspection

- Inspect the actual repository before asserting package behaviour.
- Record exact PHP, Laravel, Laravel CRM, Livewire, Tailwind, database, and relevant dependency versions.
- Read the package's current `AGENTS.md`, README, license, docs, migrations, models, policies, routes, service providers, views, and tests.
- Confirm the package license and compatibility for the intended distribution model.
- Do not rely on old chat answers as technical evidence.
- Do not assume table names, model names, extension hooks, or module APIs.
- Produce a Phase 0 report before implementation.
- Do not edit files under `vendor/`.
- If an extension point is unavailable, stop and propose: application-level extension, controlled fork, replacement of a specific feature, or reconsideration of the foundation.

## 4. Engineering rules

- Prefer a modular monolith over microservices.
- Reuse existing CRM entities and workflows where they meet requirements.
- Avoid duplicate customer/contact/product/quote/order/invoice models.
- Keep controllers thin; place domain logic in focused services/actions.
- Use Form Requests or equivalent request validation.
- Enforce authorization in backend policies/gates/services, not only UI visibility.
- Use database transactions for multi-record business operations.
- Use decimal database types and exact decimal arithmetic for money; never binary floating-point for monetary calculations.
- Store timestamps consistently (UTC recommended) and display using company timezone.
- Use explicit status transitions and audit important changes.
- Use foreign keys, indexes, unique constraints, and safe deletion rules.
- Use migrations that can be reviewed and rolled forward safely.
- Never silently alter historical commercial or posted financial documents.
- Add tests for every meaningful behaviour and regression risk.
- Follow existing repository conventions unless an approved decision changes them.

## 5. Module rules

- Core platform functions are always available.
- Optional modules are enabled per installation.
- A disabled module must be inaccessible through routes, APIs, jobs, exports, and direct service calls—not merely hidden from the menu.
- Disabling a module must not delete its data.
- Validate hard dependencies before activation.
- Distinguish hard dependencies from optional integrations.
- Do not make Inventory mandatory for service-only businesses.
- Do not make Leads mandatory for quotations.
- Do not build e-commerce storefront/cart/checkout functionality in the initial scope.
- Keep module boundaries and module-specific tests clear.

## 6. Security and privacy

- Apply least privilege and deny by default.
- Validate both role permission and record scope.
- Prevent insecure direct object reference (IDOR).
- Protect against mass assignment, CSRF, XSS, SQL injection, SSRF, file upload abuse, and unsafe exports.
- Never log passwords, tokens, secrets, full payment credentials, or unnecessary personal data.
- Use secure password hashing and session settings.
- Validate uploads by content, size, extension, and storage location.
- Use private storage for sensitive documents.
- Do not expose `.env`, debug output, stack traces, or internal IDs unnecessarily.
- Run dependency/security checks when available and report tool limitations.
- Treat customer, employee, and financial information as sensitive.
- Do not use production data in development or AI prompts unless explicitly authorised and safely redacted.

## 7. Testing and completion

A feature is not complete because a screen renders.

For each task:
- Add/update unit tests where business logic is isolated.
- Add feature tests for user workflows and authorization.
- Add negative tests for invalid inputs and denied access.
- Add regression tests for changed existing behaviour.
- Run the approved test suite and record exact commands/results.
- Report skipped tests and reasons.
- Do not claim a test passed unless it actually ran and passed.
- Do not mark a module complete with unresolved critical/high security findings or failing required tests.

## 8. Git rules

Git is local-only at baseline.

- Read-only status/diff/log inspection is allowed for an authorised task.
- No branch creation, commits, tags, reset, rebase, cherry-pick, push, remote configuration, or merge without explicit approval.
- Never use `git push`, including from scripts or hooks, without explicit approval.
- Never force-push or rewrite shared history.
- Never include secrets, `.env`, database dumps, customer data, generated credentials, or private uploads in commits.
- Before a proposed commit, show `git status`, staged diff, changed-file list, and test evidence.
- Owner must approve the exact commit scope.
- Remote repository and protected branch rules will be designed later.

## 9. Documentation rules

Update relevant docs whenever an approved change affects:
- Requirements or workflows.
- Architecture or dependencies.
- Database schema or data lifecycle.
- Permissions.
- UI design tokens/components.
- APIs.
- Tests.
- Deployment, backup, or operations.

Keep `DECISION-LOG.md`, `TRACEABILITY-MATRIX.md`, and module status current.

## 10. Communication format

At the start of each task state:
- Mode: PLAN-ONLY or APPROVED-IMPLEMENTATION.
- Task ID.
- Requirements covered.
- Files/areas in scope.
- Approval status.

At the end report:
- Summary.
- Files changed.
- Database changes.
- Tests run and results.
- Security considerations/findings.
- Documentation updated.
- Outstanding issues.
- Git status (no commit/push unless approved).
- Next approval needed.

## 11. Stop conditions

Stop and ask the owner when:
- A requirement is ambiguous or contradictory.
- A schema change affects existing CRM data.
- A package extension point is unclear.
- A dependency/version upgrade is needed.
- A destructive operation is proposed.
- A security finding changes the design.
- An external service, paid API, or real communication is required.
- Scope needs to expand.
- A test cannot be run or fails for an unexplained reason.
