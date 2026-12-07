---
name: bravabase-agency-client-weekly-prospect-pack
description: Generate a read-only weekly client prospect, signal evidence, and draft approval pack from a bravabase workspace over MCP.
compatibility: Remote MCP (Streamable HTTP) at https://app.bravabase.ai/mcp
allowed-tools: list_campaigns list_leads list_signals list_drafts
---

# Agency Weekly Client Prospect Pack

Compile a client-ready weekly report strictly from verified workspace records.

## Workflow
1. Call `list_campaigns` with `includeArchived: false` and `limit: 30` to get active campaigns, lead lists, and discovery agents with current counts.
2. Call `list_signals` with `sinceDays: 7`, `minFitScore: 70`, and `limit: 30` to collect this week’s dated buying signals.
3. Call `list_leads` with `approvalStatus: "unreviewed"`, `minFitScore: 70`, and `limit: 25` to build the new-prospect review table.
4. Call `list_drafts` with `kind: "all"`, `status: "draft"`, and `limit: 25` (and optionally `status: "needs_review"`) to tally drafts waiting on client sign-off.
5. Format the weekly client pack with:
   - **Executive Summary:** Active campaigns, new high-fit leads surfaced this week, and drafts waiting for approval.
   - **Top Buying Signals Captured:** Table of Company, Lead, Signal Type, Date, and Source URL.
   - **Approval Queue Action Items:** Exact count of outbound drafts and Setter replies awaiting review inside bravabase.

## Guardrails
- Strictly read-only: 0 AI credits used, zero mutations, zero messages sent.
- Respect workspace isolation: never mix data from different client workspaces or invent metrics.
