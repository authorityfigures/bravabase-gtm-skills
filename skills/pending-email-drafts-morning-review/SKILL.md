---
name: bravabase-pending-email-drafts-morning-review
description: Audit pending Brava Mail and LinkedIn drafts for spam preflight flags and clarity, then refine approved edits via update_draft.
compatibility: Remote MCP (Streamable HTTP) at https://app.bravabase.ai/mcp
allowed-tools: list_pending_email_drafts list_drafts update_draft
---

# Pending Email Drafts Morning Review

Audit pending Brava Mail and LinkedIn drafts before your human approval pass.

## Workflow
1. Call `list_pending_email_drafts` with `status: "draft"` and `limit: 20` (optionally filter by `campaignId`).
2. Call `list_drafts` with `kind: "outbound"`, `status: "draft"`, and `limit: 20`.
3. Inspect each draft for:
   - Any Brava Mail **spam preflight diagnostics** (spammy wording, excessive length, shouting subjects, unnecessary links).
   - Generic openers that fail to reference the prospect’s cited buying signal.
   - Word count over 100 words for plain-text cold email.
4. Present a triage table:
   - **Ready as-is** (clean preflight + grounded signal)
   - **Needs tightening** (show exact diagnostic + proposed rewrite)
5. For drafts the user approves rewriting, call `update_draft` with `campaignId`, `leadId`, updated `text`, optional `subject` / `connectionNote`, and `expectedRevision` when available.
6. Remind the user that `update_draft` resets approval state—open bravabase to click Approve.

## Guardrails
- `list_pending_email_drafts` is strictly read-only.
- `update_draft` resets approval state and NEVER sends messages.
- Zero AI credits used.
