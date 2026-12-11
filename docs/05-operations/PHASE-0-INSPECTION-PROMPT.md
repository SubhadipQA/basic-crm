# Phase 0 — Repository and Laravel CRM Suitability Inspection

**Mode: PLAN-ONLY. Do not modify application code.**

Read `AGENTS.md` and all relevant documentation.

Inspect the actual local repository and report:

1. Current branch and clean/dirty working tree.
2. PHP version and composer platform requirements.
3. Laravel version.
4. Exact Laravel CRM package name/version and license.
5. Livewire, Tailwind, UI component, permission, PDF, database and queue versions.
6. Existing modules and how they are registered/enabled.
7. Existing migrations, tables, models and relationships.
8. Existing leads, contacts, organisations, deals, products, quotes, orders, invoices.
9. Existing role/permission implementation and record-scope support.
10. Existing layouts, components, design tokens and customisation mechanisms.
11. Routes, policies, service providers, observers, events and extension points.
12. Existing tests and test commands.
13. Package update strategy and risks of customisation.
14. Potential duplicate entities in the proposed logical schema.
15. License implications for the intended use and distribution model.
16. Docker compatibility and required service versions.

For each requested capability, classify:
- Existing and reusable.
- Existing but requires configuration.
- Extensible through documented hooks.
- Requires application-level custom module.
- Requires controlled fork.
- Not suitable / high risk.

Deliver:
- `docs/PHASE-00-FOUNDATION-REPORT.md`
- Existing-to-proposed feature mapping.
- Package/version compatibility table.
- Risks and recommendations.
- Proposed next task plan.

Do not install, upgrade, migrate, edit, commit, push, merge, or deploy anything. Ask the owner to approve the next phase.
