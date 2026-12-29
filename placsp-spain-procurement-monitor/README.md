# Spain Public Procurement & Minor Contracts Monitor (PLACSP 643/1044/1143)

Monitor Spain's official **Plataforma de Contratación del Sector Público (PLACSP)** public procurement ATOM/XML feeds — including **sub-threshold Minor Contracts (`1143`) that EU TED does not cover** — with zero browsers, zero residential proxies, CPV/NUTS/budget filtering, awardee **NIF/CIF** enrichment, and stateful delta tracking per `watchlistId`.

Built by **`datafoundry-io`** as a lightweight HTTP/XML Apify Actor (`256–512 MB RAM`).

---

## Why Use This Actor?

- **Covers what EU TED misses:** Pulls official Spain minor contracts / direct awards (`sindicacion_1143`) alongside central state buyer profiles (`643`) and aggregated regional/local platforms (`1044`).
- **True stateful delta monitoring:** Persists a compressed cursor per `watchlistId` in a named Apify Key-Value Store (`placsp-state-{sanitized_id}`) so scheduled runs emit only `new` or `updated` tenders (`onlyNewSinceLastRun: true`).
- **Competitive intelligence built in:** Extracts winning supplier names, Spanish **NIF/CIF** identifiers, and awarded EUR amounts when a `TenderResult` block is present.
- **Fast & predictable costs:** Pure async `httpx` + streaming `lxml` XML parsing with hard volume caps (`maxPagesPerFeed`, `maxTenders`) and Pay-Per-Event billing.

---

## Official Verified PLACSP Feeds

| Code | Feed Name | Coverage | Official Syndication URL |
| :--- | :--- | :--- | :--- |
| **`643`** | Licitaciones PLACSP | Direct tenders & awards on the central Spanish procurement platform | `https://contrataciondelsectorpublico.gob.es/sindicacion/sindicacion_643/licitacionesPerfilesContratanteCompleto3.atom` |
| **`1044`** | Plataformas Agregadas | Regional (CCAA) and local aggregated platforms (excluding minor contracts) | `https://contrataciondelsectorpublico.gob.es/sindicacion/sindicacion_1044/PlataformasAgregadasSinMenores.atom` |
| **`1143`** | Contratos Menores | Sub-threshold direct awards / minor contracts missing from EU TED | `https://contrataciondelsectorpublico.gob.es/sindicacion/sindicacion_1143/contratosMenoresPerfilesContratantes.atom` |

> All three feeds are public, free, and require no API key. Feed `1143` uses the verified official endpoint from Hacienda (`contratosMenoresPerfilesContratantes.atom`).

---

## Pricing (Pay-Per-Event)

| Event key | Display name | Price (Free tier) | When it is billed |
| :--- | :--- | :--- | :--- |
| **`tender-processed`** | PLACSP Tender Delivered | **`$0.004`** (`$4.00 / 1,000`) | Only when a tender matches your filters and is pushed to the dataset |
| **`awardee-nif-enriched`** | Awardee & NIF Enriched | **`$0.002`** (`$2.00 / 1,000`) | Only when `includeAwardeeNif: true` **and** awardee name or NIF/CIF was actually extracted |

- **You never pay for** downloaded ATOM pages, filtered-out tenders, empty runs, or HTTP errors from PLACSP.
- **Try it for free:** New and existing Apify accounts include **`$5/month` in free platform credits** — enough to deliver over **800–1,200 Spanish public tenders** every month while evaluating this Actor.

---

## Input Example

```json
{
  "watchlistId": "spain-it-tenders-daily",
  "feeds": ["643", "1143"],
  "cpvPrefixes": ["72", "48"],
  "minBudgetEur": 5000,
  "maxBudgetEur": null,
  "nutsPrefixes": ["ES30", "ES51"],
  "keywords": [],
  "onlyNewSinceLastRun": true,
  "lookbackHours": 48,
  "includeAwardeeNif": true,
  "maxPagesPerFeed": 15,
  "maxTenders": 200
}
```

### Tip for Feed `1143` (Minor Contracts)
Many Spanish minor contracts in feed `1143` do **not** declare CPV codes. If you want full coverage of minor contracts, leave `cpvPrefixes` empty (`[]`) and filter using `keywords`, `nutsPrefixes`, or `minBudgetEur` instead.

---

## Output Example

```json
{
  "entryId": "https://contrataciondelestado.es/sindicacion/licitacionesPerfilContratante/21211629",
  "feed": "643",
  "deltaType": "new",
  "contractFolderId": "2948132D (Lote 2)",
  "title": "Servicio de conectividad de sedes (conexiones públicas)...",
  "status": "RES",
  "updatedAt": "2026-12-28T19:57:15.745+01:00",
  "contractingAuthority": "Director de la Agencia de Prevención y Lucha contra el Fraude y la corrupción de la Comunidad Valenciana",
  "authorityNif": "Q4601431B",
  "cpvCodes": ["64200000"],
  "nutsCode": "ES523",
  "budgetExclVatEur": 23370.0,
  "budgetInclVatEur": 28278.0,
  "submissionDeadline": null,
  "awardeeName": "TELEFÓNICA DE ESPAÑA S.A.U.",
  "awardeeNif": "A82018474",
  "awardedAmountEur": 23370.0,
  "tenderUrl": "https://contrataciondelestado.es/wps/poc?uri=deeplink:detalle_licitacion&idEvl=..."
}
```

The dataset includes a ready-to-use **`overview`** table view exposed via the Actor Output Schema (`tenders` and `overview`).

---

## AI Agent & MCP Integration

Connect this Actor directly to Claude, Cursor, Windsurf, or any MCP-compatible AI agent.

### Hosted MCP Endpoint (Streamable HTTP / SSE)

```text
https://mcp.apify.com/?actors=datafoundry-io/placsp-spain-procurement-monitor
```

Pass your Apify API token as `Authorization: Bearer <APIFY_TOKEN>` in your MCP client config.

### Local `stdio` MCP Configuration

```json
{
  "mcpServers": {
    "placsp-spain-procurement": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "datafoundry-io/placsp-spain-procurement-monitor"
      ],
      "env": {
        "APIFY_TOKEN": "your_apify_api_token"
      }
    }
  }
}
```

Example agent prompt:
> *"Check PLACSP feeds 643 and 1044 for new IT services tenders (CPV 72, 48) in Madrid (ES30) above €15,000, max 25 results, and summarize the deadlines and contracting authorities."*

---

## n8n Automation Blueprint

Import [`examples/n8n-workflow.json`](./examples/n8n-workflow.json) into n8n to automate alerts:

1. **Apify Run Succeeded Webhook** (`ACTOR.RUN.SUCCEEDED`).
2. **HTTP Request** fetches the run's clean JSON dataset items (`defaultDatasetId`).
3. **IF Filter** keeps qualified new tenders (`deltaType == "new"` and `budgetExclVatEur >= 10000`).
4. **Slack Alert** posts tender title, authority, CPV, NUTS, budget, deadline, awardee/NIF, and link.
5. **CRM Webhook** forwards qualified leads to HubSpot, Pipedrive, Salesforce, or your internal API.

---

## Local Development

```bash
python -m venv .venv
.venv\Scripts\pip install -e ".[dev]"
.venv\Scripts\pytest -v
```

---

## Notes & Compliance

- Data is sourced strictly from the official public open-data ATOM syndication feeds published by Spain's Ministry of Finance (`contrataciondelsectorpublico.gob.es` / `contrataciondelestado.es`).
- No authentication bypass, no HTML scraping, and no browser automation are used.
- For support or custom European procurement monitors, contact **`datafoundry-io`**.
