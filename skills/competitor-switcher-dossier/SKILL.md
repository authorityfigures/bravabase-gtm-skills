---
name: bravabase-competitor-switcher-dossier
description: Build a cited competitor-switcher dossier for a target lead and stage an unapproved outreach draft via prepare_draft.
compatibility: Remote MCP (Streamable HTTP) at https://app.bravabase.ai/mcp
allowed-tools: list_leads get_lead enrich_lead prepare_draft
---

# Competitor Switcher Dossier & Approval-First Draft

Build an evidence-backed account brief and queue one unapproved draft for human sign-off.

## Workflow
1. If you only have a name or company, call `list_leads` with `search` (limit 10) to find the exact `leadId` and `campaignId`.
2. Call `get_lead` with `leadId` (or `profileUrl`) to inspect all dated buying signals, ICP fit checks, enrichment status, existing draft, and CRM notes.
3. If `work_email` is missing and the user plans to use Brava Mail, call `enrich_lead` with `leadId`, `kind: "work_email"`, and `quoteOnly: true` to report credit cost before running any lookup.
4. Build a concise **Switcher Dossier**:
   - **Account & Buyer:** Name, title, company, ICP fit score, CRM notes.
   - **Verified Buying Signals:** Exact `observedOn` dates, signal kinds, and clickable `sourceUrl` links.
   - **Angle (No Fabricated Claims):** One crisp observation tying their verified signal to why an approval-first workflow fits.
5. Call `prepare_draft` with `campaignId`, `leadId`, `text` (plain-text, under 90 words, zero fluff), and optional `connectionNote` (max 200 chars) or `subject` (max 200 chars).
6. Confirm the draft is saved as unapproved inside bravabase and remind the user to review and click Approve there.

## Guardrails
- `prepare_draft` NEVER sends messages; it only stages an unapproved draft in the bravabase review queue.
- Never invent competitor contract dates, renewal windows, or pain points not present in `get_lead`.
