# Business Management System — Development Blueprint

**Document set:** v1.0 (baseline draft)  
**Product:** Modular Business Management System for Indian small businesses  
**Development model:** Human-controlled, AI-assisted, approval-first  
**Initial repository:** Local Git  
**Initial agent model:** One agent, sequential responsibilities  
**Deployment model:** One installation per customer/company

## Purpose

This repository contains the product, architecture, engineering, security, testing, and AI-governance instructions for building a modular business management application on top of Laravel CRM, subject to a Phase 0 technical suitability assessment.

This is a controlled specification, not permission to begin implementation. The AI agent must not modify application code until the owner approves the Phase 0 report and the specific implementation task.

## Read this first

1. `AGENTS.md` — mandatory instructions for every coding agent.
2. `docs/00-governance/AI-WORKFLOW.md` — approval gates and agent behaviour.
3. `docs/00-governance/DECISION-LOG.md` — decisions and unresolved items.
4. `docs/01-product/PRODUCT-OVERVIEW.md` — product definition and scope.
5. `docs/02-architecture/ARCHITECTURE.md` — target architecture.
6. `docs/02-architecture/DATA-MODEL.md` — logical data model, not final migrations.
7. `docs/05-operations/LOCAL-DOCKER-GIT.md` — local environment and Git rules.

## Important status labels

- **APPROVED:** Explicitly approved by the owner.
- **PROPOSED:** Recommended, but not yet approved.
- **TO VERIFY:** Must be confirmed by inspecting the actual Laravel CRM version/source.
- **OUT OF SCOPE:** Must not be implemented in the current release.
- **BLOCKED:** Cannot proceed until a dependency or decision is resolved.

The package intentionally marks many technical details as `TO VERIFY`. The AI must inspect the installed repository and must not invent package capabilities, table names, extension points, or version compatibility.

## Current baseline

| Area | Baseline |
|---|---|
| Deployment | One installation per customer/company |
| Business types | Product-selling and service businesses |
| Foundation | Laravel CRM hybrid; suitability must be verified |
| UI | Adapt existing CRM UI and components |
| AI authority | Approval mode |
| Git | Local Git initially; no remote push |
| Agent workflow | One agent, sequential roles |
| Runtime | Docker required |
| Initial business focus | Core platform, products/services, contacts, manual leads, deals, quotations |
| E-commerce | Out of scope |
| Indian finance | Later phase; requires domain review |
| HR/payroll | Later phase; requires statutory review |

## How to use this blueprint

Treat these documents as controlled project requirements. If implementation findings conflict with this blueprint, the agent must stop, document the conflict, propose options, and wait for an owner decision. Do not silently rewrite the specification.

The owner should update the decision log and approval records as decisions are made.
