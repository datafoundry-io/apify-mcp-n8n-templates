# US DOT / FMCSA Fleet Safety & Compliance Delta Monitor

Monitor **US Department of Transportation (FMCSA)** carrier registrations, **24-month vehicle & driver Out-of-Service (OOS) inspections**, and **crash / fatal-crash counts** directly over official US DOT **Socrata SODA JSON APIs** — with **zero browsers**, **zero residential proxies**, automatic **sole-proprietor PII redaction**, and **persistent delta tracking** per `watchlistId`.

Built by **`datafoundry-io`** for freight brokers, commercial auto insurtechs, factoring companies, and logistics compliance teams (`256–512 MB RAM`).

---

## Why Use This Actor?

- **True delta monitoring (not static dumps):** Persists a gzipped baseline per `watchlistId` in a named Apify Key-Value Store (`fmcsa-state-{sanitized_id}`). Scheduled runs emit only `new_carrier`, `safety_alert` (OOS or crash increases), or `compliance_changed` (status, power units, MCS-150 update date, MC number, or operation code changes).
- **Batched 24-month enrichment with partial-failure isolation:** Joins the daily Company Census File (`az4n-8mr2`) with aggregated `$group=dot_number` queries across the Vehicle Inspection File (`fx4q-ay7w`) and Crash File (`aayw-vxb3`), explicitly filtering the rolling 24-month window (`insp_date` / `report_date`). If an enrichment endpoint throws HTTP `429`/`503` after retries, the Actor marks `enrichmentStatus: "partial_degraded"` and **preserves prior known counts** instead of writing false zeros.
- **Privacy-by-design PII redaction:** Automatically redacts `phyStreet`, `phone`, and `emailAddress` to `"[REDACTED_PII]"` (`piiRedacted: true`) whenever `powerUnits <= 1` or the carrier is identified as an `INDIVIDUAL` / `SOLE PROPRIETOR` / `OWNER OPERATOR` without a corporate suffix (`LLC`, `INC`, `CORP`, `LTD`, `LP`, `LLP`, `PLLC`, `PC`).
- **Predictable Pay-Per-Event billing & low compute cost:** Pure async `httpx` + Pydantic v2, hard `maxResults` cap, and `event_charge_limit_reached` safety stop.

---

## Official Verified Socrata Sources (`data.transportation.gov`)

| FMCSA Dataset | Dataset ID | Endpoint | Role |
| :--- | :--- | :--- | :--- |
| **Company Census File** (daily, ~4.55M rows) | `az4n-8mr2` | `https://data.transportation.gov/resource/az4n-8mr2.json` | Primary source: USDOT, MC docket, legal/DBA name, status, operation, `power_units`, `total_drivers`, address, contact, `add_date`, `mcs150_date` |
| **Vehicle Inspection File** (daily) | `fx4q-ay7w` | `https://data.transportation.gov/resource/fx4q-ay7w.json` | Rolling 24-month `$group=dot_number` counts: `inspections24m`, `vehicleOos24m`, `driverOos24m` |
| **Crash File** (daily) | `aayw-vxb3` | `https://data.transportation.gov/resource/aayw-vxb3.json` | Rolling 24-month `$group=dot_number` counts: `crashes24m`, `fatalCrashes24m` |

> **Important Scope & Compliance Note:**
> Data reflects the official **public Socrata open-data census** and **rolling 24-month** inspection/crash filings published by the US DOT. It does **not** represent private/non-public FMCSA **CSA BASIC percentiles**, nor does it query the legacy L&I system frozen on **May 14, 2026**. FMCSA census `add_date` updates may lag by several days over weekends and US federal holidays; for scheduled `new_authorities` runs, using a slightly wider `addedWithinDays` (e.g., `7–14` days) together with `onlyChangedSinceLastRun: true` guarantees zero missed carriers without duplicate billing.

---

## Pricing (Pay-Per-Event)

| Event key | Display name | Price (Free tier) | When it is billed |
| :--- | :--- | :--- | :--- |
| **`carrier-safety-record`** *(Primary)* | `FMCSA Carrier Safety Record` | **`$0.0045`** (`$4.50 / 1,000`) | Only when a carrier record is validated and pushed to the dataset |

- **Volume discounts** apply automatically on paid Apify plans (Bronze, Silver, Gold).
- **You never pay for** empty Socrata responses, unchanged carriers filtered out by `onlyChangedSinceLastRun`, or HTTP `429`/`5xx` errors.
- **Try it for free:** Apify accounts include **`$5/month` in free credits** — enough to retrieve over **1,100 enriched US carrier records** per month during evaluation.

---

## Input Example

```json
{
  "watchlistId": "us-freight-brokers-daily",
  "mode": "new_authorities",
  "states": ["TX", "CA", "IL"],
  "dotNumbers": [],
  "minPowerUnits": 2,
  "maxPowerUnits": null,
  "carrierOperation": ["A"],
  "addedWithinDays": 14,
  "includeInspectionsAndCrashes": true,
  "redactSoleProprietorPii": true,
  "onlyChangedSinceLastRun": true,
  "maxResults": 50,
  "socrataAppToken": ""
}
```

### Modes
- **`new_authorities`**: Discovers recently added carriers matching `states`, `carrierOperation`, `minPowerUnits`/`maxPowerUnits`, and `addedWithinDays`.
- **`safety_watchlist`**: Tracks up to `500` explicit `dotNumbers` per run and emits only safety/compliance deltas versus the persistent KVS baseline.
- **`dot_lookup`**: On-demand lookup of explicit `dotNumbers` (ignoring recency and fleet-size filters) — ideal for AI agents and MCP tool calls.

> **Optional `socrataAppToken`:** Public Socrata endpoints work without a token, though DOT occasionally throttles shared pools (`429`/`503`). Provide a free Socrata App Token (`isSecret: true`) for higher sustained rate limits.

---

## Output Example

```json
{
  "dotNumber": "77949",
  "mcNumber": "MC-67234",
  "legalName": "UNITED VAN LINES LLC",
  "dbaName": "UNITED VAN LINES",
  "deltaType": "new_carrier",
  "changedFields": [],
  "operatingStatus": "ACTIVE",
  "carrierOperation": "A",
  "phyState": "MO",
  "phyCity": "SAINT LOUIS",
  "phyStreet": "1245 JJ KELLEY MEMORIAL DR STE 200",
  "phone": "(636) 305-5000",
  "emailAddress": "mike_kratzer@unigroup.com",
  "piiRedacted": false,
  "powerUnits": 4731,
  "driverTotal": 3424,
  "mcs150Date": "2024-09-30",
  "addDate": "1974-06-01",
  "inspections24m": 2068,
  "vehicleOos24m": 251,
  "driverOos24m": 68,
  "crashes24m": 70,
  "fatalCrashes24m": 0,
  "enrichmentStatus": "complete",
  "dataAsOf": {
    "census": "2026-12-29T06:21:10Z",
    "inspections24m": "2026-12-29T14:39:35Z",
    "crashes24m": "2026-12-30T06:16:23Z"
  },
  "saferSnapshotUrl": "https://safer.fmcsa.dot.gov/query.asp?searchtype=ANY&query_type=queryCarrierSnapshot&query_param=USDOT&query_string=77949"
}
```

When `redactSoleProprietorPii: true` matches a sole proprietor / individual or carrier with `powerUnits <= 1`, `phyStreet`, `phone`, and `emailAddress` are emitted as `"[REDACTED_PII]"` with `"piiRedacted": true`.

---

## AI Agent & MCP Integration

Connect this Actor directly to Claude, Cursor, Windsurf, or any MCP-compatible AI agent.

### Hosted MCP Endpoint (Streamable HTTP)

```text
https://mcp.apify.com/?actors=datafoundry-io/fmcsa-fleet-safety-delta
```

Send your Apify API token via `Authorization: Bearer <APIFY_API_TOKEN>`.

### Local `stdio` MCP Configuration

```json
{
  "mcpServers": {
    "fmcsa-fleet-safety-delta": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "datafoundry-io/fmcsa-fleet-safety-delta"
      ],
      "env": {
        "APIFY_TOKEN": "your_apify_api_token"
      }
    }
  }
}
```

Example agent prompt:
> *"Run a `dot_lookup` on USDOT 77949 and 204544 with inspections and crashes enabled, and summarize their 24-month vehicle OOS, driver OOS, and crash history with dataAsOf dates."*

---

## n8n Automation Blueprint

Import [`examples/n8n-workflow.json`](./examples/n8n-workflow.json) into n8n to automate compliance alerts:

1. **Apify Run Succeeded Webhook** (`ACTOR.RUN.SUCCEEDED`).
2. **HTTP Request** fetches clean JSON dataset items (`defaultDatasetId`).
3. **IF Filter** keeps actionable events (`deltaType == "safety_alert"` or `deltaType == "new_carrier"`).
4. **Slack Alert** posts USDOT, MC#, legal name, delta type, changed fields, fleet size, 24-month OOS/crash metrics, and SAFER snapshot URL.
5. **CRM / Underwriting Webhook** forwards records to HubSpot, Salesforce, TMS, or your underwriting API.

---

## Local Development

```bash
python -m venv .venv
.venv\Scripts\pip install -e ".[dev]"
.venv\Scripts\pytest -v
```

---

## Support & Custom Data Monitors

Built and maintained by **`datafoundry-io`**. For custom DOT/logistics compliance pipelines, MCP server integrations, or enterprise volume inquiries, open an issue in Apify Store.
