# Security Requirements and Threat Model

## Security objectives

Confidentiality, integrity, availability, traceability, and least privilege for business, customer, employee, and financial information.

## Threat areas

- Broken access control / IDOR.
- Privilege escalation.
- Session theft and weak authentication.
- CSRF, XSS, SQL injection.
- Mass assignment.
- Unsafe file upload/download.
- Sensitive data leakage through logs, exports, PDFs, or errors.
- Dependency vulnerabilities.
- Secrets committed to Git.
- Insecure backups.
- Queue/job execution after module disablement.
- Financial document tampering.
- Unauthorised module activation.

## Required controls

- Server-side authorization on every protected operation.
- Record-level scope checks.
- Input validation and output escaping.
- CSRF protection for state-changing browser actions.
- Secure password hashing.
- Rate limiting for authentication and sensitive endpoints.
- Secure session and cookie settings.
- Upload validation and private storage.
- Secrets only in environment/secret management, never source control.
- Generic production error pages.
- Audit important security and business events.
- Regular dependency review.
- Backup encryption and access restrictions where supported.
- Safe database migration and rollback plan.

## Financial integrity

- Exact decimal arithmetic.
- Server-side calculation.
- Controlled document status transitions.
- Immutable issued/posted snapshots.
- Reversal/correction instead of silent alteration.
- Audit all approval, issue, void, and payment actions.

## Security review checklist

- [ ] Authentication and session review
- [ ] Authorization and IDOR tests
- [ ] Module enable/disable enforcement
- [ ] Role and record-scope tests
- [ ] Input validation and output escaping
- [ ] Upload/download controls
- [ ] API security
- [ ] Export/report access control
- [ ] Queue/job authorization and module state
- [ ] Secrets and environment files
- [ ] Dependency scan
- [ ] Error/log data leakage
- [ ] Backup access and restore test
- [ ] Financial immutability tests

Critical/high findings must be resolved or explicitly accepted by the owner before release.
