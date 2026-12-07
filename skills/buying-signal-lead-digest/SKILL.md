---
name: bravabase-buying-signal-lead-digest
description: Compile a daily source-cited B2B buying-signal digest from bravabase over MCP using read-only tools.
compatibility: Remote MCP (Streamable HTTP) at https://app.bravabase.ai/mcp
allowed-tools: list_signals list_leads get_lead
---

# Daily Buying-Signal Lead Digest

Run a strictly read-only morning briefing across your bravabase workspace.

## Workflow
1. Call `list_signals` with `sinceDays: 7`, `minFitScore: 70`, and `limit: 25`.
2. Call `list_leads` with `approvalStatus: "unreviewed"`, `minFitScore: 70`, and `limit: 25`.
3. Deduplicate by `leadId`, prioritizing leads with multiple fresh signals or a fit score >= 80.
4. For the top 5 leads only (to stay inside the 48 KB response budget), call `get_lead` with `leadId` to pull full ICP criteria checks, CRM notes, and existing email/phone enrichment status.
5. Output a concise morning digest grouped into:
   - **Act today (Fit 80+ with dated trigger)**
   - **Review next (Fit 70–79)**
   - **Missing contact info** (flag which top leads still lack a verified work email before running any paid lookup)

## Guardrails
- Read-only run: 0 AI credits used and zero workspace mutations.
- Cite only `observedOn` dates, `sourceUrl` links, and fit checks returned by `list_signals` and `get_lead`. Never invent timing or pain points.
- Never claim any message was sent.
