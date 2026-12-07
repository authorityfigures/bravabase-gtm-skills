---
name: bravabase-linkedin-post-engager-icp-triage
description: Triage LinkedIn post engagers in bravabase into interested, save_for_later, not_interested, or permanent suppress buckets.
compatibility: Remote MCP (Streamable HTTP) at https://app.bravabase.ai/mcp
allowed-tools: list_signals list_leads update_lead_status
---

# LinkedIn Post Engager ICP Triage

Separate ICP buyers from peers and competitors engaging with tracked LinkedIn posts.

## Workflow
1. Call `list_signals` with `signalType: "post"`, `sinceDays: 14`, and `limit: 30`.
2. Call `list_leads` with `signalType: "post"`, `approvalStatus: "unreviewed"`, and `limit: 30`.
3. Propose four buckets with one-line rationale per person (citing their exact headline and post signal):
   - `interested`: Matches ICP title + company profile + relevant comment/engagement.
   - `save_for_later`: Right company or future champion, but wrong timing or junior role.
   - `not_interested`: Off-ICP peer, consultant, or unrelated industry.
   - `suppress`: Direct competitor, current customer, or opt-out (permanent workspace block).
4. Wait for user confirmation before calling `update_lead_status`.
5. On confirmation, call `update_lead_status` for each approved change with `leadId`, `status`, optional `campaignId`, and a concise `note` (max 600 chars) explaining why.

## Guardrails
- `suppress` adds a permanent workspace block so the person is never contacted again—always highlight `suppress` candidates clearly before applying.
- Zero AI credits used and zero messages sent.
