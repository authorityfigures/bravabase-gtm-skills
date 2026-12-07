---
name: bravabase-claude-code-gtm-pipeline-brief
description: Generate a compact terminal GTM pipeline, buying-signal coverage, and multichannel performance brief in Claude Code or Cursor over bravabase MCP.
compatibility: Remote MCP (Streamable HTTP) at https://app.bravabase.ai/mcp
allowed-tools: list_campaigns list_signals list_leads get_multichannel_performance
---

# Claude Code GTM Pipeline Brief

Produce a terminal-friendly Markdown GTM brief using strictly read-only bravabase MCP tools.

## Setup (one-time in Claude Code)
```bash
claude mcp add --transport http bravabase https://app.bravabase.ai/mcp
```

## Workflow
1. Call `list_campaigns` with `includeArchived: false` and `limit: 25`.
2. Call `list_signals` with `sinceDays: 14`, `minFitScore: 70`, and `limit: 30`.
3. Call `list_leads` with `approvalStatus: "unreviewed"`, `minFitScore: 75`, and `limit: 20`.
4. Call `get_multichannel_performance` with `sinceDays: 30`.
5. Output a compact terminal Markdown report (under 40 lines):
   - **Pipeline Snapshot:** Active campaigns, unreviewed 75+ leads, and 14-day signal mix (`hiring`, `funding`, `new_role`, `post`, `company_news`).
   - **30-Day Channel Health:** LinkedIn vs Brava Mail vs multichannel reply rate, interested count, bounce rate, and deliverability alerts.
   - **Top 3 Immediate Actions:** Specific leads/campaigns to approve in bravabase next.

## Guardrails
- 100% read-only (`leads:read`, 0 credits, zero workspace mutations, zero sends).
- Keep all tool calls bounded (`limit <= 30`) to stay fast and well under the 48 KB response cap.
