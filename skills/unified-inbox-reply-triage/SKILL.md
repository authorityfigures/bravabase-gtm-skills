---
name: bravabase-unified-inbox-reply-triage
description: Triage unread LinkedIn inbox replies and stage needs_review reply drafts over bravabase MCP while respecting Hybrid Inbox E2EE.
compatibility: Remote MCP (Streamable HTTP) at https://app.bravabase.ai/mcp
allowed-tools: list_replies get_conversation draft_reply
---

# Unified Inbox Reply Triage & Drafting

Prioritize replies waiting on you and prepare human-reviewed response drafts.

## Workflow
1. Call `list_replies` with `awaitingReplyOnly: true` and `limit: 20` (or `unreadOnly: true` for unread-only triage).
2. Inspect each returned thread’s `e2eeStatus`:
   - If `e2eeStatus === "metadata_only"` (`encryptedMetadataOnly: true`), do NOT guess message contents. List those threads separately and direct the user to open the bravabase Inbox in their browser.
3. For readable threads needing full context (up to 5 per pass), call `get_conversation` with `threadId` and `limit: 15`.
4. Classify each readable thread:
   - **Interested / Ready to book**
   - **Question / Soft objection**
   - **Timing / Refer to colleague**
   - **Not interested / Stop** (do not draft a pushy follow-up; recommend marking `suppress` or closing politely)
5. For Interested, Question, and Timing threads, call `draft_reply` with `threadId`, `draftText` (concise, natural, under 80 words), and a short `reason` explaining the intent classification.
6. Present a clean summary of staged `needs_review` reply drafts and any `metadata_only` threads that need browser review.

## Guardrails
- `draft_reply` ALWAYS writes in `needs_review` state and NEVER sends a message.
- Never fabricate message content when `e2eeStatus` is `metadata_only`.
- Zero AI credits used.
