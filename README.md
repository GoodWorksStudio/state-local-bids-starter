# State & Local Government Bids Monitor — Starter Kit

**By Good Works Studio**

Starter kit for **[State & Local Government Bids Monitor](https://apify.com/goodworksstudio/state-local-bids-monitor)** on Apify Store: ready-to-import n8n workflow, Make.com setup guide, pinned MCP config, and verified sample output (JSON + CSV).

Monitor open solicitations from **Texas ESBD**, **BidNet Direct** (public listings), and **NYC City Record Online** in one flat schema—with **Recurring Monitor** delta mode so you only pay for brand-new bids.

## Cost Math (Pay-Per-Event, No Subscription)

- **100 new bids (summary):** **$1.21** ($0.005 run start + $0.012 × 100)
- **100 new bids with detail pages extracted (`fetchDetails: true`):** **$1.81** ($0.005 + $0.018 × 100)
- **Recurring Monitor (`onlyNewSinceLastRun: true`):** Repeat bids seen in an earlier run for the same `monitorKey` are skipped before push and **not charged**.

## Verified Output Sample (December 27, 2026)

| Portal | Solicitation ID | Title | Due Date | Urgency | Contact |
|---|---|---|---|---|---|
| Texas ESBD | `IW274886` | Herbicides (Tx Dept Crim. Justice) | `2026-12-31` | `SOON` (4 days) | Catherine Cain (email + phone lifted flat) |

See [`sample-output.csv`](./sample-output.csv) and [`sample-output.json`](./sample-output.json) for full verified rows.

## What's Included

- [`n8n-workflow.json`](./n8n-workflow.json) — Daily recurring bid monitor appending new solicitations to Google Sheets (uses `httpHeaderAuth` credential, no hardcoded token).
- [`make-blueprint-guide.md`](./make-blueprint-guide.md) — Step-by-step Make.com HTTP + Iterator + Google Sheets setup.
- [`mcp-config.json`](./mcp-config.json) — Pinned Apify MCP server config for Claude Desktop, Cursor, or any MCP client.
- [`sample-input.json`](./sample-input.json) — Example Recurring Monitor input.
- [`llms.txt`](./llms.txt) — Concise machine-readable summary for AI agents.

## Links

- **Apify Store:** https://apify.com/goodworksstudio/state-local-bids-monitor
- **Apify MCP:** `https://mcp.apify.com?tools=goodworksstudio/state-local-bids-monitor`
