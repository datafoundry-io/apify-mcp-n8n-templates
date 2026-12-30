# OpenAPI, SaaS Pricing & SLA Diff Monitor

Monitor vendor **OpenAPI / Swagger specs (JSON & YAML)** and public **SaaS pricing, SLA, or changelog pages** with **zero headless browsers**, **HTTP conditional caching (`ETag` / `If-Modified-Since` → `304`)**, and **compact persistent Key-Value Store fingerprints**.

Built for **Engineering Managers, DevOps/SRE teams, RevOps, IT Procurement, and AI Agent workflows** that need accurate alerts for breaking API changes, price increases, and SLA downgrades—without CSS/timestamp false positives.

---

## Key Capabilities

- **OpenAPI Structural Diff Engine (`JSON` & `YAML`):**
  - Resolves local `$ref` pointers and builds a compact canonical fingerprint per `path + method`.
  - Classifies **`breaking_api_change`** (`severity: "high"`): removed endpoints/methods, new required parameters or request body fields, optional-to-required promotions, type changes, removed `2xx` responses, and `2xx` response schema changes.
  - Classifies **`api_changed`** (`severity: "medium"`): added endpoints, newly deprecated operations, optional parameter/field changes, added `2xx` responses, or `info.version` bumps.
- **SaaS Pricing & SLA HTML/Markdown Diff Engine:**
  - Strips dynamic noise (`<script>`, `<style>`, `<nav>`, `<footer>`, nonces, build hashes, ISO timestamps) using `selectolax`.
  - Extracts normalized currencies/prices (`$`, `€`, `£` — including split React/Next.js DOM tags like `$` / `20` / `/ mo`) and SLA uptime commitments (`99.9%`, `99.95%`, `99.99%`).
  - Flags price or SLA modifications as **`pricing_or_sla_changed`** (`severity: "high"`) and other meaningful copy changes as **`content_changed`** (`severity: "medium"`).
- **100% HTTP-First & Anti-WAF Safe:**
  - Runs in lightweight `256–512 MB` containers with zero Chromium or residential proxies.
  - Respects `ETag` and `Last-Modified` conditional requests (`HTTP 304 Not Modified`).
  - Detects HTTP `403`, exhausted `429`, and Cloudflare/anti-bot JS challenges—marks them `blocked_or_js_required`, **never overwrites** your last good KVS snapshot, and **never charges PPE**.
- **Anti-Bloat Persistent State:**
  - Stores only gzipped structural fingerprints (`state.json.gz`) inside a named Key-Value Store (`diff-state-{sanitized}`), never raw specs or full HTML.

---

## Pay-Per-Event (PPE) Pricing

You can test this Actor for free using Apify's **$5/month free platform credit**.

| Event | Event Key | Free Base Price | When Charged |
| :--- | :--- | :--- | :--- |
| **API / SaaS Target Checked** *(Primary)* | `target-checked` | **`$0.006`** (`$6.00 / 1,000`) | Each target fetched successfully (`fetchStatus: "ok"`) and emitted to the dataset (baseline, diff, or unchanged when `onlyChangedSinceLastRun: false`). |
| **Structural Diff Detected** *(Additional)* | `structural-diff-detected` | **`$0.004`** (`$4.00 / 1,000`) | Only when a real change is detected vs. the previous KVS snapshot (`breaking_api_change`, `api_changed`, `pricing_or_sla_changed`, or `content_changed`). |

**Never billed:**
- Unchanged targets skipped by `onlyChangedSinceLastRun: true` (including `HTTP 304` responses).
- Baselines silently seeded with `includeBaselineOnFirstRun: false`.
- Network errors, timeouts, `4xx/5xx`, size limit violations, or WAF/JS challenge blocks.
- Runs gracefully stop and persist processed state if `event_charge_limit_reached` is hit.

---

## Example Input

```json
{
  "watchlistId": "core-saas-vendors-daily",
  "targets": [
    {
      "name": "Swagger Petstore OpenAPI (JSON)",
      "url": "https://petstore3.swagger.io/api/v3/openapi.json",
      "targetType": "auto"
    },
    {
      "name": "Twilio Accounts API OpenAPI (YAML)",
      "url": "https://raw.githubusercontent.com/twilio/twilio-oai/main/spec/yaml/twilio_accounts_v1.yaml",
      "targetType": "auto"
    },
    {
      "name": "Resend Pricing & SLA",
      "url": "https://resend.com/pricing",
      "targetType": "pricing_sla"
    },
    {
      "name": "Amazon S3 SLA",
      "url": "https://aws.amazon.com/s3/sla/",
      "targetType": "pricing_sla"
    }
  ],
  "onlyChangedSinceLastRun": true,
  "includeBaselineOnFirstRun": true,
  "maxDiffLines": 30,
  "maxTargets": 50
}
```

Use the optional secret `bearerToken` field to monitor private OpenAPI specs or authenticated vendor changelogs.

---

## Example Output

### OpenAPI Breaking Change

```json
{
  "targetName": "Vendor API OpenAPI",
  "url": "https://api.example.com/openapi.json",
  "detectedType": "openapi",
  "deltaType": "breaking_api_change",
  "severity": "high",
  "httpStatus": 200,
  "fetchStatus": "ok",
  "specVersion": "2.1.0",
  "previousSpecVersion": "2.0.0",
  "endpointsCount": 42,
  "breakingChanges": [
    "REMOVED operation DELETE /v1/legacy_tokens/{id}",
    "NEW required query param 'api_version' on GET /v1/charges"
  ],
  "nonBreakingChanges": [
    "ADDED operation POST /v1/billing/meters"
  ],
  "detectedPrices": [],
  "previousPrices": [],
  "detectedSlas": [],
  "previousSlas": [],
  "diffSummary": "[BREAKING] REMOVED operation DELETE /v1/legacy_tokens/{id}\n[BREAKING] NEW required query param 'api_version' on GET /v1/charges\n[INFO] ADDED operation POST /v1/billing/meters",
  "contentHash": "8f3c2a1d9b...",
  "checkedAt": "2026-12-30T20:45:00Z"
}
```

### SaaS Pricing & SLA Diff

```json
{
  "targetName": "Resend Pricing & SLA",
  "url": "https://resend.com/pricing",
  "detectedType": "pricing_sla",
  "deltaType": "pricing_or_sla_changed",
  "severity": "high",
  "httpStatus": 200,
  "fetchStatus": "ok",
  "specVersion": null,
  "previousSpecVersion": null,
  "endpointsCount": 0,
  "breakingChanges": [],
  "nonBreakingChanges": [],
  "detectedPrices": ["$0/mo", "$29/mo", "$150/mo"],
  "previousPrices": ["$0/mo", "$20/mo", "$150/mo"],
  "detectedSlas": ["99.95%"],
  "previousSlas": ["99.99%"],
  "diffSummary": "Price added: $29/mo\nPrice removed: $20/mo\nSLA added: 99.95%\nSLA removed: 99.99%",
  "contentHash": "c1f94ab012...",
  "checkedAt": "2026-12-30T20:45:00Z"
}
```

---

## AI Agent & MCP Integration

Connect this Actor directly to Claude, Cursor, Windsurf, or any MCP-compatible agent.

### Hosted Streamable HTTP Endpoint

```text
https://mcp.apify.com/?actors=datafoundry-io/saas-openapi-pricing-diff
```

Include your Apify token as an `Authorization: Bearer <APIFY_API_TOKEN>` header.

### Local `stdio` MCP Configuration

```json
{
  "mcpServers": {
    "saas-openapi-pricing-diff": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "datafoundry-io/saas-openapi-pricing-diff"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

---

## n8n Automation Blueprint

Import [`examples/n8n-workflow.json`](examples/n8n-workflow.json) into n8n to automate instant alerts:

1. **Webhook (`ACTOR.RUN.SUCCEEDED`)** receives the finished Apify run payload.
2. **HTTP Request** fetches the run's dataset items (`defaultDatasetId`).
3. **IF Filter** keeps only high-impact changes (`severity == "high"` or `deltaType` in `["breaking_api_change", "pricing_or_sla_changed"]`).
4. **Slack Alert** posts a formatted summary (swap for PagerDuty, Linear, Jira, or Microsoft Teams as needed).

---

## Support & Feedback

Maintained by **datafoundry-io**. Open an issue on the Actor page in Apify Store if you want support for a specific OpenAPI extension, custom auth header, or SaaS pricing structure.
