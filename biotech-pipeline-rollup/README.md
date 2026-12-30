# Biotech Clinical Trials & FDA Pipeline Monitor

Monitor **ClinicalTrials.gov API v2** studies cross-checked against **openFDA Drugs@FDA** (NDA/BLA approvals & latest submissions) and **openFDA Drug Enforcement** (drug recalls) — with **zero browsers**, **zero residential proxies**, **in-memory openFDA caching**, and **persistent catalyst delta tracking** per `watchlistId`.

Built by **`datafoundry-io`** for biotech VCs, buy-side healthcare analysts, pharma competitive intelligence teams, and CROs (`256–512 MB RAM`).

---

## Why Use This Actor Instead of $100–$10,000+/yr Platforms?

Enterprise biotech trackers (BioPharmaCatalyst, Citeline, Evaluate) charge **$99/month to $10,000+/year** per seat, while generic Apify scrapers dump raw ClinicalTrials JSON with no FDA cross-check and no change detection across runs.

- **True catalyst delta monitoring:** Stores a compact gzipped baseline per `watchlistId` in a named Apify Key-Value Store (`biotech-state-{sanitized}`). Scheduled runs emit only `new_trial`, `status_changed`, `phase_changed`, `completion_date_shifted`, `fda_activity_matched`, or `trial_updated` — skipping unchanged studies automatically.
- **Official openFDA regulatory cross-check:** Automatically normalizes trial intervention names (stripping dosages, routes, formulations, and placebos), queries `drugsfda.json` for branded `NDA*`/`BLA*` innovator approvals (filtering out generic `ANDA` noise), sorts submissions chronologically descending, and checks `enforcement.json` for associated recalls.
- **Fault isolation & rate-limit protection:** Caches openFDA responses in memory across the entire run to prevent duplicate HTTP calls. HTTP `404` is treated cleanly as `"no_fda_record"` (normal for early Phase 1/2 assets), and HTTP `429`/`5xx` marks `"rate_limited"` while **preserving prior known FDA data** in the KVS and skipping the enrichment charge.
- **Strict Pay-Per-Event cost control:** Pure async `httpx` + Pydantic v2, hard `maxStudies` cap, and `event_charge_limit_reached` safety stop.

---

## Official Verified Sources (100% HTTP/JSON)

| Official Source | Endpoint | Limits & Auth |
| :--- | :--- | :--- |
| **ClinicalTrials.gov API v2** | `https://clinicaltrials.gov/api/v2/studies` | Free, no API key, no proxy. Supports `query.cond`, `query.spons`, `query.intr`, `filter.overallStatus`, `filter.advanced`, `sort`, and `pageToken`. |
| **openFDA Drugs@FDA** | `https://api.fda.gov/drug/drugsfda.json` | 1,000 req/day/IP anonymous; **120,000 req/day** with optional free `openFdaApiKey`. HTTP `404` = no prior FDA filing. |
| **openFDA Drug Enforcement** | `https://api.fda.gov/drug/enforcement.json` | Same limits as Drugs@FDA. Reports recall counts and latest recall date (`report_date`). |

---

## Pricing (Pay-Per-Event)

| Event key | Display name | Price (Free tier) | When it is billed |
| :--- | :--- | :--- | :--- |
| **`trial-record-delivered`** *(Primary)* | `Biotech Trial Rollup Delivered` | **`$0.020`** (`$20.00 / 1,000`) | Only when a validated trial record is delivered to the default dataset |
| **`fda-regulatory-enriched`** *(Additional)* | `FDA Regulatory Match Enriched` | **`$0.010`** (`$10.00 / 1,000`) | Only when `includeFdaCrossCheck: true` and a real openFDA match (NDA/BLA approval or recall) is attached |

- **Compare:** Tracking 25 active pipeline trials weekly costs well under **$1–$2/month** vs. **$99/month – $10,000+/year** legacy subscriptions.
- **You never pay for** unchanged trials filtered out by `onlyChangedSinceLastRun`, `no_fda_record` (`404`), `rate_limited` (`429`/`5xx`), or network errors.
- **Try it for free:** Every Apify account includes **`$5/month` in free credits** — enough to deliver **up to 250 trials** (or ~166 fully FDA-enriched matched trials) per month during evaluation.

---

## Input Example

```json
{
  "watchlistId": "oncology-phase3-catalysts",
  "conditions": ["Non-Small Cell Lung Cancer"],
  "sponsors": [],
  "interventions": [],
  "phases": ["PHASE2", "PHASE3"],
  "overallStatuses": ["RECRUITING", "ACTIVE_NOT_RECRUITING", "COMPLETED", "TERMINATED"],
  "updatedWithinDays": 30,
  "includeFdaCrossCheck": true,
  "includeFdaRecalls": true,
  "onlyChangedSinceLastRun": true,
  "maxStudies": 25
}
```

> **Optional `openFdaApiKey` (`isSecret: true`):** Provide a free openFDA API key to raise limits from 1,000/day to 120,000/day. It is never logged or included in dataset output.

---

## Output Example

```json
{
  "nctId": "NCT05432109",
  "briefTitle": "Phase 3 Study of Tirzepatide in Metabolic Disease",
  "deltaType": "phase_changed",
  "changedFields": ["phases", "primaryCompletionDate"],
  "leadSponsor": "Eli Lilly and Company",
  "sponsorClass": "INDUSTRY",
  "overallStatus": "ACTIVE_NOT_RECRUITING",
  "phases": ["PHASE3"],
  "conditions": ["Obesity"],
  "interventions": ["Tirzepatide", "Placebo"],
  "enrollmentCount": 420,
  "startDate": "2024-03-01",
  "primaryCompletionDate": "2027-06-15",
  "completionDate": "2028-01-30",
  "lastUpdatePostDate": "2026-12-28",
  "hasResults": false,
  "fdaMatchStatus": "matched",
  "fdaApprovedApplications": [
    {
      "applicationNumber": "NDA217806",
      "brandName": "ZEPBOUND",
      "sponsorName": "ELI LILLY AND CO",
      "latestSubmissionStatus": "AP",
      "latestSubmissionDate": "2026-08-26"
    }
  ],
  "fdaRecallsCount": 5,
  "latestFdaRecallDate": "2024-04-24",
  "clinicalTrialsUrl": "https://clinicaltrials.gov/study/NCT05432109"
}
```

### `deltaType` Values
- `new_trial`: First time this `nctId` is recorded for the `watchlistId`.
- `status_changed`: `overallStatus` changed (highest priority — e.g. `RECRUITING` → `TERMINATED` / `SUSPENDED` / `COMPLETED`).
- `phase_changed`: `phases` changed.
- `completion_date_shifted`: `primaryCompletionDate` or `completionDate` shifted.
- `fda_activity_matched`: New/updated NDA/BLA submission or recall count/date from openFDA.
- `trial_updated`: Enrollment, `hasResults`, or `lastUpdatePostDate` updated.
- `unchanged`: No material delta (only emitted when `onlyChangedSinceLastRun: false`).

---

## AI Agent & MCP Integration

Connect this Actor directly to Claude, Cursor, Windsurf, or any MCP-compatible AI agent.

### Hosted MCP Endpoint (Streamable HTTP)

```text
https://mcp.apify.com/?actors=datafoundry-io/biotech-pipeline-rollup
```

Authenticate with `Authorization: Bearer <APIFY_API_TOKEN>`.

### Local `stdio` MCP Configuration

```json
{
  "mcpServers": {
    "biotech-pipeline-rollup": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "datafoundry-io/biotech-pipeline-rollup"
      ],
      "env": {
        "APIFY_TOKEN": "your_apify_api_token"
      }
    }
  }
}
```

Example agent prompt:
> *"Check Eli Lilly's Phase 2/3 tirzepatide clinical trials, cross-check against openFDA NDA/BLA approvals and recalls, and highlight any status changes or completion date shifts."*

---

## n8n Automation Blueprint

Import [`examples/n8n-workflow.json`](./examples/n8n-workflow.json) into n8n to automate biotech catalyst alerts:

1. **Apify Run Succeeded Webhook** (`ACTOR.RUN.SUCCEEDED`).
2. **HTTP Request** fetches clean JSON items from `defaultDatasetId`.
3. **IF Filter** keeps high-signal catalyst deltas (`deltaType` in `["status_changed", "phase_changed", "completion_date_shifted", "fda_activity_matched"]`).
4. **Slack Alert** posts NCT ID, title, sponsor, status, phases, completion date, changed fields, FDA match status, recall count, and ClinicalTrials.gov URL.
5. **CRM / Notion Webhook** forwards actionable catalysts to your research database, Slack, Telegram, or Airtable.

---

## Local Development

```bash
python -m venv .venv
.venv\Scripts\pip install -e ".[dev]"
.venv\Scripts\pytest -v
```

---

## Support & Custom Data Monitors

Built and maintained by **`datafoundry-io`**. For custom biotech/pharma intelligence pipelines, MCP integrations, or enterprise volume inquiries, open an issue in Apify Store.
