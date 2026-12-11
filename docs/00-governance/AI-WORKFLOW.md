# AI Workflow and Approval Gates

## Operating mode

The project uses **approval mode**. The agent does not move directly from a user request to code changes.

### Standard task lifecycle

1. **Receive task:** Owner provides a task ID or asks for a proposal.
2. **Read context:** Read `AGENTS.md` and all relevant specifications.
3. **Inspect:** Perform only authorised read-only repository inspection.
4. **Plan:** Produce a written implementation plan.
5. **Approval gate A:** Owner approves the exact plan and scope.
6. **Implement:** Change only approved scope.
7. **Self-test:** Run approved automated checks.
8. **Independent review:** Review diff, permissions, security, and regressions.
9. **Report:** Produce evidence-based completion report.
10. **Approval gate B:** Owner accepts/rejects the work.
11. **Git gate:** A separate explicit approval is required for a commit.
12. **Release gate:** Separate approvals are required for stage/prod promotion and deployment.

## Approval language

The agent must not interpret "looks good", silence, or unrelated instructions as approval.

Recommended approval message:

> APPROVED: Task [TASK-ID], plan version [N], scope [named files/areas], acceptance criteria [IDs]. You may implement locally. No commit, push, merge, or deployment is authorised.

Commit approval:

> APPROVED COMMIT: Task [TASK-ID], exact staged diff reviewed. You may create local commit [proposed message]. No push or deployment is authorised.

## Sequential agent roles

One agent may perform these roles in sequence, but must keep the responsibilities distinct:

1. Product analyst — requirements and acceptance criteria.
2. Architect — design, dependencies, and data impact.
3. Developer — implementation.
4. QA engineer — tests and regression.
5. Security reviewer — threat and access review.
6. Documentation/release engineer — docs and completion evidence.

The agent must not approve its own plan or grant itself permission to commit. Only the owner approves.

## Parallel work policy (future)

Multiple agents are not enabled at baseline. When introduced:
- Assign separate task IDs and file ownership.
- Do not allow simultaneous edits to shared migrations, base models, shared components, or common configuration.
- Require integration plans and interface contracts.
- One integration owner reviews conflicts.
- Each agent works on a separate branch/worktree only after owner approval.
- All branches remain local unless remote use is separately approved.

## Completion report template

Use `docs/templates/COMPLETION-REPORT.md`.
