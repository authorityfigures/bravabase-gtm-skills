---
name: bravabase-podcast-guest-outreach-prep
description: Prepare podcast guest or webinar speaker outreach in bravabase with quote-first email enrichment and unapproved drafts via prepare_draft.
compatibility: Remote MCP (Streamable HTTP) at https://app.bravabase.ai/mcp
allowed-tools: list_leads enrich_lead prepare_draft
---

# Podcast Guest & Speaker Outreach Prep

Enrich guest candidates safely and queue human-reviewed invitations.

## Workflow
1. Call `list_leads` filtered by the target `campaignId` (or `search` term) with `approvalStatus: "unreviewed"` and `limit: 20`.
2. Ask the user for their show name, episode angle, and recording time commitment (e.g., 25 minutes) if not already provided.
3. For top candidates missing a verified work email, call `enrich_lead` with `leadId`, `kind: "work_email"`, and `quoteOnly: true`.
4. Show the guest shortlist and exact credit quote. Run `enrich_lead` (`kind: "work_email"`) only after user confirmation.
5. For each confirmed guest, call `prepare_draft` with:
   - `campaignId` and `leadId`
   - `subject`: concise invite subject (under 55 chars, no clickbait)
   - `connectionNote`: short LinkedIn invite note (under 180 chars)
   - `text`: warm 70–100 word invitation citing only real headline/signal details returned by bravabase, zero hard pitch
6. Return a summary table of drafted invites waiting for human approval in bravabase.

## Guardrails
- Zero sends over MCP: `prepare_draft` stages unapproved drafts only.
- Quote credits first with `enrich_lead(quoteOnly: true)`; misses cost 0 credits.
- Never fabricate past podcast appearances, quotes, or company metrics.
