# Pack 01 — Sales Prospecting
## Claude AI + n8n + HubSpot + Tavily

> Turn Claude into a senior SDR. Research any lead, auto-log to HubSpot, and get a daily pipeline digest — from a single prompt.

**[$39 on Gumroad →](https://gumroad.com)**

---

## The Problem

You spend 20 minutes researching a lead before every outreach.
You manually log calls, notes, and follow-ups into HubSpot.
You open the CRM every morning just to remember where you left off.

This pack automates all three.

---

## What's in the Stack

| Tool | Role |
|---|---|
| **n8n** | Automation engine — runs workflows triggered by your prompts |
| **HubSpot** | CRM — contacts, deals, notes, tasks |
| **Tavily** | Real-time web research — company intel, funding, news, signals |
| **Sequential Thinking** | Multi-step reasoning — Claude plans before it acts |

---

## Included Files

```
pack-01-sales-prospecting/
├── claude_desktop_config.json       ← paste once, all 4 servers configured
├── .env.example                     ← 4 API keys, with setup instructions
├── SALES-SDR.md                     ← Claude system prompt: Senior SDR persona
├── SETUP-GUIDE.md                   ← step-by-step, Mac + Windows
├── PROMPTS.md                       ← 25 sales prompts, ready to copy-paste
└── workflows/
    ├── new-lead-research.json       ← n8n workflow, import-ready
    └── daily-pipeline-digest.json  ← n8n workflow, import-ready
```

---

## The Two Workflows

### Workflow 1 — New Lead Research
**Trigger:** Fill in a form (name + company) → run

What happens:
1. Tavily searches for company overview, size, funding, recent news
2. Tavily searches for the person's professional background
3. Research is formatted into a structured note
4. Contact created in HubSpot (if not exists)
5. Deal created and linked to the contact
6. Research note logged on the contact record

**Result:** Every new lead has a full research brief in HubSpot before you write a single word of outreach.

---

### Workflow 2 — Daily Pipeline Digest
**Trigger:** Weekdays at 8:00 AM (scheduled)

What happens:
1. Pulls all open deals from HubSpot
2. Groups by stage, calculates total pipeline value
3. Surfaces deals closing in the next 14 days
4. Flags deals not touched in 7+ days
5. Sends a plain-text digest to your email

**Result:** You start every day knowing exactly where to focus — without opening HubSpot.

---

## The SDR Persona (`SALES-SDR.md`)

Drop this into your Claude Desktop Project instructions. Claude will then know:

- Your **ICP** — industry, company size, target titles, pain points
- Your **pipeline stages** — mapped to HubSpot stage IDs
- Your **outreach style** — tone, personalisation rules, what makes a good first email
- Your **research protocol** — what to look for, what to ignore
- Your **follow-up rules** — when to chase (day 3, day 7), when to let go

Fill in the `[FILL IN]` placeholders once. Claude operates within your rules from that point on.

---

## Sample Prompts (from the included 25)

```
"Research Sarah Chen at Acme Corp and add her to HubSpot"
```
→ Claude researches via Tavily, creates contact + deal, logs research note. 30 seconds.

```
"What's in my pipeline today? Anything overdue?"
```
→ Claude pulls open deals from HubSpot, flags stalled ones, suggests priorities.

```
"Draft a cold email to Sarah based on what you found"
```
→ Claude uses the research note it already logged to write a personalised first email.

```
"Find all contacts I haven't touched in 30 days"
```
→ Claude queries HubSpot and returns a list with last activity date and suggested next action.

```
"Research these 3 leads and add them all to HubSpot: [Name 1] at [Co], [Name 2] at [Co], [Name 3] at [Co]"
```
→ Claude uses Sequential Thinking to work through all three in one session.

---

## Setup Time

| Step | Time |
|---|---|
| Get API keys (HubSpot, Tavily, n8n) | 15 min |
| Install config + import workflows | 15 min |
| Set up SDR persona in Claude Desktop | 10 min |
| First test prompt | 2 min |
| **Total** | **~45 min** |

---

## Requirements

- [Claude Desktop](https://claude.ai/download) — free plan works
- [Docker Desktop](https://www.docker.com/products/docker-desktop) — free
- [n8n](https://n8n.io) — Cloud free trial or self-hosted (free)
- HubSpot account — free plan works
- Tavily account — free tier: 1,000 searches/month

---

## Get the Pack

**[$39 on Gumroad →](https://gumroad.com)**

Includes all files above + step-by-step setup guide for Mac and Windows.
