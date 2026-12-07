---
name: bravabase-funded-hiring-vp-sales-sourcing
description: Surface newly funded companies actively hiring sales roles and run quote-first verified work email lookups over bravabase MCP.
compatibility: Remote MCP (Streamable HTTP) at https://app.bravabase.ai/mcp
allowed-tools: list_signals list_leads enrich_lead
---

# Funded + Hiring VP Sales Sourcing

Identify accounts showing both funding and sales-hiring momentum, then quote before enriching.

## Workflow
1. Call `list_signals` with `signalType: "funding"`, `sinceDays: 30`, `minFitScore: 70`, `limit: 30`.
2. Call `list_signals` with `signalType: "hiring"`, `sinceDays: 30`, `minFitScore: 70`, `limit: 30`.
3. Call `list_leads` with `approvalStatus: "unreviewed"`, `minFitScore: 75`, and `limit: 30` (optionally pass `search: "VP Sales"` or `campaignId`).
4. Rank leads whose companies appear in both funding and hiring signals first, followed by single-signal leads with Fit >= 85.
5. For leads missing a work email, call `enrich_lead` with `leadId`, `kind: "work_email"`, and `quoteOnly: true`.
6. Present the ranked table plus the exact quoted credit total and remaining balance. Only call `enrich_lead` without `quoteOnly: true` after the user confirms (or if the user explicitly authorized enrichment upfront).

## Guardrails
- `enrich_lead` charges 1 credit for `work_email` and 10 credits for `phone` ONLY when a new verified result is saved; misses and already-saved contacts cost 0 credits.
- Never enrich unconfirmed phone numbers without explicit approval.
- Cite only verified signal dates and source URLs returned by bravabase.
