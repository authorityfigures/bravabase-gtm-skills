---
name: bravabase-brava-mail-deliverability-preflight
description: Audit Brava Mail mailbox authentication, warm-up limits, DNSBL health, and bounce circuit breakers over MCP (strictly read-only).
compatibility: Remote MCP (Streamable HTTP) at https://app.bravabase.ai/mcp
allowed-tools: list_email_mailboxes get_deliverability_health
---

# Brava Mail Deliverability Preflight Audit

Run a zero-credit, read-only health check across all connected Brava Mail senders before scaling volume.

## Workflow
1. Call `list_email_mailboxes` (no parameters).
2. Call `get_deliverability_health` (no parameters).
3. Evaluate every mailbox and workspace indicator against clear pass/warn/hold criteria:
   - **DNS Auth:** Confirm SPF, DKIM, and DMARC all pass per mailbox.
   - **DNSBL & Placement:** Report DNSBL status and weekly inbox placement score.
   - **Bounce Guardrail:** Highlight any mailbox with elevated 7-day bounce rate or an active bounce-rate circuit breaker.
   - **Capacity:** Summarize current warm-up caps and safe daily sending capacity.
4. Output a concise **Go / Fix-First Preflight Report** with exact mailbox-level remediation steps if any alert is active.

## Guardrails
- Both Brava Mail tools are strictly read-only (`readOnlyHint: true`, 0 credits) and can never send email or modify mailbox settings.
- Report only metrics returned by `list_email_mailboxes` and `get_deliverability_health`.
