---
name: bravabase-champion-job-change-followup
description: Surface new_role job-change signals, verify new work emails with quoteOnly first, and stage warm congrats drafts via prepare_draft.
compatibility: Remote MCP (Streamable HTTP) at https://app.bravabase.ai/mcp
allowed-tools: list_signals get_lead enrich_lead prepare_draft
---

# Champion Job-Change Follow-Up

Spot job-change triggers, verify updated contact info safely, and queue warm congratulatory drafts.

## Workflow
1. Call `list_signals` with `signalType: "new_role"`, `sinceDays: 30`, `minFitScore: 65`, and `limit: 25`.
2. For the top 5 matches, call `get_lead` with `leadId` to review prior CRM notes, exact start date/signal URL, and whether their new work email is already enriched.
3. For any match missing a current work email, call `enrich_lead` with `leadId`, `kind: "work_email"`, and `quoteOnly: true`. Present the credit quote and wait for confirmation before running paid lookups.
4. For each confirmed lead in an active campaign, call `prepare_draft` with `campaignId`, `leadId`, `text` (warm 50–75 word congrats note referencing their exact new role and company, zero immediate hard pitch), and optional `subject` or `connectionNote`.
5. Output a shortlist of job-change drafts waiting for human review inside bravabase.

## Guardrails
- `prepare_draft` saves unapproved drafts only and never sends messages.
- Quote credits first via `enrich_lead(quoteOnly: true)` (1 credit for verified `work_email`, 0 on miss).
- Cite only dates, roles, and CRM notes returned by `list_signals` and `get_lead`.
