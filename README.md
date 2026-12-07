# bravabase GTM Agent Skills

12 ready-to-use sales and go-to-market playbooks (`SKILL.md` files) for **Claude**, **ChatGPT**, **Claude Code**, **Cursor**, **Gemini CLI**, and **VS Code** — powered by the hosted [bravabase](https://bravabase.ai/) remote MCP server.

> **Approval-first by design:** Every skill in this repository is read-only or draft-only. Your AI assistant can pull fresh buying signals, check lead fit, verify work emails, and prepare message drafts — **nothing is ever sent automatically**. You review and approve every outreach message inside bravabase.

## Quick Start

### 1. Connect bravabase to your AI assistant
Connect your assistant to bravabase's hosted remote MCP server:

- **Server URL:** `https://app.bravabase.ai/mcp`
- **Setup guides (Claude, ChatGPT, Claude Code, Cursor, Gemini CLI, VS Code):** https://bravabase.ai/docs/mcp/
- **Full tool reference (16 approval-safe tools):** https://bravabase.ai/docs/mcp/tools/

### 2. Install all 12 skills

Using the `skills` CLI:

```bash
npx skills add authorityfigures/bravabase-gtm-skills
```

Or clone the repo and copy any skill folder into your workspace `.claude/skills/` or `.agents/skills/` directory:

```bash
git clone https://github.com/authorityfigures/bravabase-gtm-skills.git
cp -r bravabase-gtm-skills/skills/* .claude/skills/
```

For **Claude Web**, **Claude Desktop**, or **ChatGPT Projects**, open any `SKILL.md` below and paste it into your project instructions.

---

## Included Skills (12)

| Skill | What it does | Cadence | Credits | Guide |
| --- | --- | --- | --- | --- |
| [buying-signal-lead-digest](skills/buying-signal-lead-digest/SKILL.md) | Morning shortlist of top leads backed by dated buying signals and fit scores | Daily · 3 min | 0 credits (read-only) | [bravabase.ai/skills](https://bravabase.ai/skills/buying-signal-lead-digest/) |
| [funded-hiring-vp-sales-sourcing](skills/funded-hiring-vp-sales-sourcing/SKILL.md) | Find high-fit sales leaders at newly funded or actively hiring companies | Twice weekly · 5 min | 0 to quote · pay only on verified hits | [bravabase.ai/skills](https://bravabase.ai/skills/funded-hiring-vp-sales-sourcing/) |
| [linkedin-post-engager-icp-triage](skills/linkedin-post-engager-icp-triage/SKILL.md) | Triage prospects engaging with relevant LinkedIn posts and draft follow-ups | Daily · 4 min | 0 credits | [bravabase.ai/skills](https://bravabase.ai/skills/linkedin-post-engager-icp-triage/) |
| [competitor-switcher-dossier](skills/competitor-switcher-dossier/SKILL.md) | Build a quick switcher brief and tailored draft when buyers evaluate rivals | On-demand · 3 min | 0 for draft · 1 if email found | [bravabase.ai/skills](https://bravabase.ai/skills/competitor-switcher-dossier/) |
| [podcast-guest-outreach-prep](skills/podcast-guest-outreach-prep/SKILL.md) | Research podcast guests and speakers and queue personalized invite drafts | Weekly · 8 min | 0 for draft · 1 if email found | [bravabase.ai/skills](https://bravabase.ai/skills/podcast-guest-outreach-prep/) |
| [agency-client-weekly-prospect-pack](skills/agency-client-weekly-prospect-pack/SKILL.md) | Generate a clean weekly client shortlist with buying signals and fit notes | Weekly · 5 min | 0 credits (read-only) | [bravabase.ai/skills](https://bravabase.ai/skills/agency-client-weekly-prospect-pack/) |
| [unified-inbox-reply-triage](skills/unified-inbox-reply-triage/SKILL.md) | Review recent LinkedIn and email replies and draft human follow-up answers | Daily · 5 min | 0 credits | [bravabase.ai/skills](https://bravabase.ai/skills/unified-inbox-reply-triage/) |
| [brava-mail-deliverability-preflight](skills/brava-mail-deliverability-preflight/SKILL.md) | Audit connected email mailboxes, warm-up readiness, and bounce health | Weekly · 2 min | 0 credits (read-only) | [bravabase.ai/skills](https://bravabase.ai/skills/brava-mail-deliverability-preflight/) |
| [pending-email-drafts-morning-review](skills/pending-email-drafts-morning-review/SKILL.md) | Summarize and tighten pending outreach drafts before you approve them | Daily · 5 min | 0 credits | [bravabase.ai/skills](https://bravabase.ai/skills/pending-email-drafts-morning-review/) |
| [multichannel-campaign-performance-audit](skills/multichannel-campaign-performance-audit/SKILL.md) | Compare LinkedIn and email campaign reply rates and flag what to adjust | Weekly · 3 min | 0 credits (read-only) | [bravabase.ai/skills](https://bravabase.ai/skills/multichannel-campaign-performance-audit/) |
| [champion-job-change-followup](skills/champion-job-change-followup/SKILL.md) | Spot past champions who changed jobs and queue warm check-in drafts | Weekly · 4 min | 0 for draft · 1 if email found | [bravabase.ai/skills](https://bravabase.ai/skills/champion-job-change-followup/) |
| [claude-code-gtm-pipeline-brief](skills/claude-code-gtm-pipeline-brief/SKILL.md) | Pull a fast terminal briefing of active signals, pending drafts, and replies | Daily or weekly · 2 min | 0 credits (read-only) | [bravabase.ai/skills](https://bravabase.ai/skills/claude-code-gtm-pipeline-brief/) |

---

## About bravabase

**bravabase** is your personal AI sales agent that finds leads ready to buy.

- **One simple plan:** $99/month ($79/month billed yearly) for 1 LinkedIn sender, up to 3 connected email mailboxes, unlimited team members, unlimited Discovery agents (up to 15 active at once), 300 buying-signal leads/month, and 500 AI credits/month.
- **Try it free:** 7-day free trial with 50 quality leads and 100 AI credits — plus 15 free daily checks in the [Chrome Extension](https://bravabase.ai/chrome-extension/) with no account required.
- **Integrations:** [Pipedrive CRM](https://bravabase.ai/integrations/pipedrive/), LinkedIn, Brava Mail, and [Remote MCP](https://bravabase.ai/docs/mcp/).

### Useful Links
- Website: https://bravabase.ai/
- Interactive Skills Directory: https://bravabase.ai/skills/
- MCP Setup & Tool Docs: https://bravabase.ai/docs/mcp/
- Pricing: https://bravabase.ai/pricing/
- Start Free Trial: https://app.bravabase.ai/signup
- Contact & Support: hello@bravabase.ai

## License

MIT License — see [LICENSE](LICENSE).
