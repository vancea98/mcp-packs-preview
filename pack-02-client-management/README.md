# Pack 02 — Client Management
## Claude AI + n8n + HubSpot + Notion

> Every new client deal auto-creates a Notion project workspace. Weekly status updates write themselves. Manage 10 clients with the admin overhead of 2.

**[$39 on Gumroad →](https://gumroad.com)** — _Coming soon_

---

## What's in the Stack

| Tool | Role |
|---|---|
| **n8n** | Automation — triggers when deal stages change in HubSpot |
| **HubSpot** | CRM — source of truth for client status and deal stage |
| **Notion** | Project workspaces — docs, briefs, deliverables per client |
| **Sequential Thinking** | Multi-step reasoning for complex client queries |

---

## The Two Workflows

### Workflow 1 — New Client Kickoff
When a deal is marked **Closed Won** in HubSpot → Notion project workspace created automatically with client name, tier, start date, and onboarding checklist pre-filled.

### Workflow 2 — Weekly Client Digest
Every Monday morning → pulls all active client deals from HubSpot → formats a plain-English status summary per client → appends to a Notion weekly log page.

---

## Sample Prompts

```
"Set up the workspace for my new client, Acme Corp"
"What's the status on all my active clients?"
"Draft a monthly update for Acme Corp to send to the client"
"Which clients haven't had any activity this week?"
```

---

## Get Notified

Watch this repo to be notified when Pack 02 ships.

**[Browse available packs →](../README.md)**
