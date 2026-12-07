---
name: bravabase-multichannel-campaign-performance-audit
description: Audit LinkedIn, Brava Mail, and multichannel reply performance, objection splits, and campaign bottlenecks over bravabase MCP.
compatibility: Remote MCP (Streamable HTTP) at https://app.bravabase.ai/mcp
allowed-tools: list_campaigns get_multichannel_performance
---

# Multichannel Campaign Performance Audit

Evaluate channel attribution, reply quality, and campaign bottlenecks using read-only MCP tools.

## Workflow
1. Call `list_campaigns` with `includeArchived: false` and `limit: 30`.
2. Call `get_multichannel_performance` with `sinceDays: 30` (or the user’s requested window from 1–90 days).
3. Compare:
   - **Channel Lift:** LinkedIn-only vs email-only vs coordinated multichannel reply rates.
   - **Reply Quality Mix:** Interested vs objection vs out-of-office (OOO) breakdown.
   - **Deliverability Guardrails:** Bounce rate and any active deliverability alerts.
   - **Operational Bottlenecks:** Campaigns with high unreviewed lead counts or stalled draft queues from `list_campaigns`.
4. Deliver a crisp 3-bullet action plan: one keep-scaling win, one messaging fix, and one operational cleanup.

## Guardrails
- Strictly read-only (`leads:read`, 0 credits, zero mutations).
- Cite exact figures returned by `get_multichannel_performance`—never extrapolate or invent conversion rates.
