# ATS Hiring Delta Monitor (Greenhouse, Lever & Ashby)

**Stateful B2B hiring-signal monitor for Greenhouse, Lever, and Ashby career boards.**  
Detect **newly opened roles**, **closed positions**, and **compensation band changes** across target accounts using direct public JSON APIs — with built-in watchlist persistence, zero browser overhead, and native **Model Context Protocol (MCP)** support.

---

## Why Use a Stateful Delta Monitor Instead of Raw Job Scrapers?

Public ATS endpoints only expose a point-in-time snapshot of active postings. They do not tell you **when a company quietly closes a search**, **when a new role goes live**, or **when salary ranges are revised**.

* **True State Diffing (`delta` mode):** Automatically persists compressed board snapshots in Apify Key-Value Store per `watchlistId` and emits only actionable changes (`opened`, `closed`, `compensation_changed`).
* **Failure-Safe Closure Detection:** Transient HTTP `404`, `429`, or `5xx` responses never corrupt your watchlist state or trigger false `closed` alerts.
* **Compensation Tracking:** Captures structured salary bands (`min`, `max`, `currency`, `interval`) natively from Ashby (`includeCompensation=true`) and parsed pay metadata from Greenhouse and Lever.
* **MCP & LLM Token Optimized:** Sets `includeDescriptions: false` by default so AI agents (Claude, Cursor, LangGraph, n8n) receive compact, structured hiring signals without blowing up context windows.
* **Fast & Cost-Predictable:** Pure async HTTPX engine running in 256–512 MB RAM with a built-in `maxBoards` guardrail and Pay-Per-Event run budget enforcement.

---

## Supported ATS Platforms & Endpoints

| ATS Platform | Public Endpoint Used | Notes |
| :--- | :--- | :--- |
| **Greenhouse** | `https://boards-api.greenhouse.io/v1/boards/{board}/jobs` | Fetches full job index in a single JSON call; appends `?content=true` only when `includeDescriptions` is enabled. |
| **Lever (US & EU)** | `https://api.lever.co/v0/postings/{board}?mode=json` | Automatically paginates `limit`/`skip` and supports European boards (`region: "eu"` via `api.eu.lever.co`). |
| **Ashby** | `https://api.ashbyhq.com/posting-api/job-board/{board}?includeCompensation=true` | Filters out unlisted internal drafts (`isListed: false`) and extracts compensation tiers cleanly. |

---

## Transparent Pay-Per-Event Pricing

You pay only for verified work—never for failed HTTP requests or idle browser compute:

| Event Name | Unit Price (USD) | Per 1,000 Events | When It Is Charged |
| :--- | :--- | :--- | :--- |
| `board-checked` | **$0.012** | $12.00 | Charged once per company board successfully fetched (`HTTP 200`) and diffed. |
| `job-delta-delivered` | **$0.003** | $3.00 | Charged per actionable delta item (`opened`, `closed`, `compensation_changed`) or snapshot record delivered. |

### Cost Comparison vs. Managed SaaS Alternatives
Monitoring **100 target accounts daily** (3,000 board checks + ~1,200 job delta events/month):
* **ATS Hiring Delta Monitor:** **$39.60 / month** (`3,000 × $0.012 + 1,200 × $0.003`)
* **Managed ATS Monitoring SaaS:** **$499.00+ / month**  
**Savings: >92%** with full API, webhook, and MCP automation.

---

## Input Example

```json
{
  "targets": [
    {
      "ats": "greenhouse",
      "board": "stripe",
      "companyName": "Stripe"
    },
    {
      "ats": "lever",
      "board": "palantir",
      "companyName": "Palantir",
      "region": "us"
    },
    {
      "ats": "ashby",
      "board": "ashby",
      "companyName": "Ashby"
    }
  ],
  "watchlistId": "tier1-ai-accounts",
  "mode": "delta",
  "emitClosedJobs": true,
  "includeCompensation": true,
  "includeDescriptions": false,
  "titleKeywords": ["AI", "Machine Learning", "Data", "Staff"],
  "maxBoards": 25,
  "commitState": true
}
```

---

## Output Example

Each delivered delta event is pushed as a structured JSON object to the run's default dataset:

```json
{
  "watchlistId": "tier1-ai-accounts",
  "deltaType": "opened",
  "ats": "ashby",
  "board": "ashby",
  "companyName": "Ashby",
  "jobId": "9f3b2c1a-4d5e-6789-abcd-ef0123456789",
  "title": "Staff Machine Learning Engineer",
  "department": "Engineering",
  "team": "AI & Automation",
  "location": "San Francisco, CA / Remote (US)",
  "isRemote": true,
  "employmentType": "FullTime",
  "jobUrl": "https://jobs.ashbyhq.com/ashby/9f3b2c1a-4d5e-6789-abcd-ef0123456789",
  "compensation": {
    "min": 210000,
    "max": 245000,
    "currency": "USD",
    "interval": "YEAR"
  },
  "previousCompensation": null,
  "publishedAt": "2026-12-27T14:10:00Z",
  "detectedAt": "2026-12-27T16:25:12Z"
}
```

### Possible `deltaType` Values

* `opened` — New job ID detected on a board compared to the last committed snapshot (also emitted on initial baseline creation for a new `watchlistId`).  
* `closed` — Previously active job ID is no longer present on a verified `HTTP 200` board response (`emitClosedJobs: true`).  
* `compensation_changed` — Active job ID updated its salary range (`min`, `max`, `currency`, or `interval`).  
* `snapshot` — Returned when `mode` is set to `"snapshot"`.

---

## Data Hygiene & Reliability Guarantees

* **Zero False Closures:** If a target board rate-limits (`429`) or times out, its previous state snapshot is preserved untouched so active jobs are never falsely marked as `closed`.  
* **Unlisted Job Filtering:** Ashby postings with `isListed: false` are strictly excluded before diffing or billing.  
* **Dry-Run Support:** Set `commitState: false` to test keyword filters or preview deltas without mutating your stored `watchlistId` state.

---

## 🤖 AI Agent & MCP Integration (Claude, Cursor, Windsurf, LangGraph)

This Actor is natively compatible with the **Model Context Protocol (MCP)**. AI agents can query hiring changes across Greenhouse, Lever, and Ashby boards on demand with stateful deduplication and strict run-budget caps (`maxBoards`).

### Option A: Hosted Apify MCP Server (Recommended)
Connect your MCP client directly to Apify's hosted endpoint:

```text
https://mcp.apify.com/?actors=datafoundry-io/ats-hiring-delta-monitor
```

### Option B: Local `stdio` Config (Claude Desktop / Cursor)
Add the following entry to your `claude_desktop_config.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "ats-hiring-delta-monitor": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "datafoundry-io/ats-hiring-delta-monitor"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

### Example Agent Prompt
> *"Check hiring deltas for Stripe (Greenhouse), Palantir (Lever), and Ashby using `watchlistId: "revops-daily"`. Summarize newly opened roles and any compensation band updates."*

---

## ⚡ n8n Automation Blueprint (Webhook → Slack / CRM)

Automate daily hiring alerts without polling:

1. **Schedule the Actor in Apify:** Create a daily Schedule in Apify Console with a fixed `watchlistId` (e.g., `"sales-signals-prod"`) so only genuine `opened`, `closed`, or `compensation_changed` deltas are emitted.
2. **Attach an n8n Webhook:** In the Actor's **Integrations** tab, add a Webhook triggered on `ACTOR.RUN.SUCCEEDED` pointing to your n8n Webhook URL.
3. **Import the Workflow JSON:** Copy the JSON template in `examples/n8n-workflow.json` and paste it directly onto your n8n canvas (`Ctrl+V` / `Cmd+V`). It fetches the run's dataset items, filters out empty/irrelevant events, and posts formatted alerts to Slack.

---

Built and maintained by **datafoundry-io**. Need custom ATS connectors (SmartRecruiters, Workable, Personio, Teamtailor) or dedicated high-frequency watchlists? Open an issue in the **Issues** tab.
