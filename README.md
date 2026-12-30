# datafoundry-io — Apify Actors, MCP Servers & n8n Templates

Public documentation, **Model Context Protocol (MCP)** integration guides, and ready-to-import **n8n** workflow templates for Apify Actors built by **datafoundry-io**.

> Source code for each Actor lives in a private repository; this repository contains only public guides and automation templates.

## Available Actors

| Actor | Use Case | Apify Store | Hosted MCP Endpoint | Guide & n8n Template |
| :--- | :--- | :--- | :--- | :--- |
| **`ats-hiring-delta-monitor`** | Stateful hiring-signal monitor for Greenhouse, Lever & Ashby (`opened`, `closed`, `compensation_changed`) | [Apify Store](https://apify.com/datafoundry-io/ats-hiring-delta-monitor) | `https://mcp.apify.com/?actors=datafoundry-io/ats-hiring-delta-monitor` | [README](./ats-hiring-delta-monitor/README.md) · [n8n Workflow](./ats-hiring-delta-monitor/examples/n8n-workflow.json) |
| **`placsp-spain-procurement-monitor`** | Spain public procurement & sub-threshold minor contracts monitor (PLACSP 643/1044/1143) with CPV/NUTS/budget filters & awardee NIF/CIF | [Apify Store](https://apify.com/datafoundry-io/placsp-spain-procurement-monitor) | `https://mcp.apify.com/?actors=datafoundry-io/placsp-spain-procurement-monitor` | [README](./placsp-spain-procurement-monitor/README.md) · [n8n Workflow](./placsp-spain-procurement-monitor/examples/n8n-workflow.json) |
| **`fmcsa-fleet-safety-delta`** | US DOT / FMCSA carrier census, 24-month inspections/OOS & crashes delta monitor with automatic sole-proprietor PII redaction | [Apify Store](https://apify.com/datafoundry-io/fmcsa-fleet-safety-delta) | `https://mcp.apify.com/?actors=datafoundry-io/fmcsa-fleet-safety-delta` | [README](./fmcsa-fleet-safety-delta/README.md) · [n8n Workflow](./fmcsa-fleet-safety-delta/examples/n8n-workflow.json) |
| **`biotech-pipeline-rollup`** | ClinicalTrials.gov v2 + openFDA NDA/BLA approvals & recalls monitor with stateful catalyst deltas (`status_changed`, `phase_changed`, `completion_date_shifted`, `fda_activity_matched`) | [Apify Store](https://apify.com/datafoundry-io/biotech-pipeline-rollup) | `https://mcp.apify.com/?actors=datafoundry-io/biotech-pipeline-rollup` | [README](./biotech-pipeline-rollup/README.md) · [n8n Workflow](./biotech-pipeline-rollup/examples/n8n-workflow.json) |
| **`saas-openapi-pricing-diff`** | HTTP-first OpenAPI (`JSON`/`YAML`) breaking-change & SaaS pricing/SLA diff monitor with conditional `ETag`/`304` caching and compact KVS fingerprints | [Apify Store](https://apify.com/datafoundry-io/saas-openapi-pricing-diff) | `https://mcp.apify.com/?actors=datafoundry-io/saas-openapi-pricing-diff` | [README](./saas-openapi-pricing-diff/README.md) · [n8n Workflow](./saas-openapi-pricing-diff/examples/n8n-workflow.json) |

## Quick Start

1. Browse the Actor folder you want to integrate.
2. Connect the hosted MCP URL directly in Claude, Cursor, Windsurf, or LangGraph using your Apify API token.
3. For automated alerts, copy the JSON file inside `examples/n8n-workflow.json` and paste it directly onto your n8n canvas (`Ctrl+V` / `Cmd+V`).
