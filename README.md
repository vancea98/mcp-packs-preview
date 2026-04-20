# MCP Packs — Claude AI Automation Bundles

> Pre-built config files, n8n workflows, and Claude system prompts that wire your AI to the tools you already use.

No coding. No guesswork. Import, paste, done.

---

## What's in a Pack

Every pack includes:

| File | What it does |
|---|---|
| `claude_desktop_config.json` | Pre-built, version-pinned — paste once into Claude Desktop |
| `.env.example` | All API key placeholders in one place |
| `workflows/*.json` | Import-ready n8n workflows, no build required |
| `PERSONA.md` | System prompt that gives Claude a specialised role for your use case |
| `SETUP-GUIDE.md` | Step-by-step for Mac and Windows |
| `PROMPTS.md` | 25+ ready-to-use Claude prompts for that pack's use case |

---

## Available Packs

| Pack | Stack | Workflows Included | Price |
|---|---|---|---|
| [Pack 01 — Sales Prospecting](./pack-01-sales-prospecting/) | n8n + HubSpot + Tavily | New Lead Research, Daily Pipeline Digest | [$39](https://gumroad.com) |
| [Pack 02 — Client Management](./pack-02-client-management/) | n8n + HubSpot + Notion | New Client Kickoff, Weekly Client Digest | [$39](https://gumroad.com) |
| [Pack 06 — Agency Ops](./pack-06-agency-ops/) | n8n + HubSpot + Slack + Notion | Client Onboarding Sprint, Retainer Renewal Radar | [$49](https://gumroad.com) |

More packs shipping monthly. Watch this repo to get notified.

---

## How it Works

```
1. Buy the pack on Gumroad → download the ZIP
2. Paste claude_desktop_config.json into Claude Desktop (one file, one path)
3. Import the n8n workflow JSONs (Workflows → Import from file)
4. Add your API keys to .env.example → rename to .env
5. Paste PERSONA.md into your Claude Desktop Project instructions
6. Run your first prompt
```

Setup time: 60 minutes first time. Under 20 for any repeat.

---

## Why n8n in Every Pack

n8n is the automation layer that makes these packs actually useful.
Without it, Claude can *read* your tools. With n8n, Claude can *trigger actions* — workflows that run in the background, automations that fire when deals change, digests that land in your inbox every morning.

Self-hosted n8n is free. n8n Cloud has a free trial. Every pack works with both.

---

## Questions

Open an issue in this repo or reach out via the Gumroad product page.
