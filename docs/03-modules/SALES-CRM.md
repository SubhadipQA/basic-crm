# Sales CRM Module Specification

## Scope

- Organisations and contacts, reusing existing CRM models.
- Manual lead creation.
- Lead owner/assignee and team.
- Configurable lead status.
- Notes and activity timeline.
- Follow-up date/task.
- Deals/opportunities.
- Lead conversion and duplicate handling.
- Basic sales reporting.

## Manual lead fields (proposed)

- Lead name or organisation.
- Contact person.
- Phone/email (at least one contact method where business rules require).
- Source: Manual / Referral / Other configured value.
- Status.
- Owner/assignee.
- Team (if enabled).
- Interest/requirement notes.
- Next follow-up date.
- Created/updated timestamps.

Do not require external lead pipeline integrations.

## Suggested lead statuses

New, Contacted, Qualified, Unqualified, Converted, Lost. Status list must be configurable only if package support permits safely.

A quotation may be created for a customer without a lead. A lead is not a mandatory parent for all sales activity.

## Workflow

1. User manually enters lead.
2. System validates and checks possible duplicates.
3. Lead is assigned according to permission.
4. Sales user records activity and follow-up.
5. Lead may be qualified and linked to a deal.
6. Lead may be converted to organisation/contact.
7. Preserve conversion history and source reference.

## Acceptance criteria

- Manual entry works without external service credentials.
- Ownership/team scope is enforced.
- Follow-up and notes are auditable.
- Duplicate warning does not silently merge records.
- Conversion does not create accidental duplicate contacts.
- A direct customer quotation remains possible without a lead.
