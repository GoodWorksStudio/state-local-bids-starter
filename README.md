# State & Local Government Bids Monitor: New RFP & Bid Alerts — Starter Kit

More Good Works Studio tools & free sample: https://goodworksstudio.github.io

**By Good Works Studio**

Starter kit for **[State & Local Government Bids Monitor: New RFP & Bid Alerts](https://apify.com/goodworksstudio/state-local-bids-monitor)** on Apify Store: ready-to-import n8n workflow, Make.com setup guide, pinned MCP config, and verified sample output (JSON + CSV).

Monitor open solicitations from **Texas ESBD**, **BidNet Direct** (public listings), and **NYC City Record Online** in one flat schema—with **Recurring Monitor** delta mode so you only pay for brand-new bids.

## Cost Math (Pay-Per-Event, No Subscription)

- **100 new bids (summary):** **$1.205** ($0.005 run start + $0.012 × 100)
- **100 new bids with detail pages extracted (`fetchDetails: true`):** **$1.805** ($0.005 + $0.018 × 100)
- **Recurring Monitor repeat run with no new bids:** $0.005 run start only
- **Recurring Monitor (`onlyNewSinceLastRun: true`):** Repeat bids seen in an earlier run for the same `monitorKey` are skipped before push and **not charged**.

## Portal listings vs. our output

Real bids from a verified 512 MB run on December 27, 2026 (run `4FVMIMZdcuREGCgSe`, `fetchDetails: true`).

| Portal | Solicitation | Title | Due | Urgency | Priority score | Buyer contact |
| --- | --- | --- | --- | --- | ---: | --- |
| Texas ESBD | `601340000067335` | Exercise Equipment, Installation and Training (TxDOT) | 2026-12-28 | `CRITICAL`, 0 days | 100 | Jane Graf, Jane.Graf@txdot.gov, 682-217-4624 |
| Texas ESBD | `601320000072626` | Modular Building Rental (TxDOT) | 2026-12-28 | `CRITICAL`, 0 days | 100 | Meagan McKusker, Meagan.McKusker@txdot.gov, 409-383-4197 |
| NYC City Record | `20261217024` | Solutions for In-Person Payments (Finance) | 2027-01-25 | `STANDARD`, 28 days | 47 | Not published on the listing |

### Recurring Monitor, verified live

| Run | Bids returned | `bid-record` charged |
| --- | ---: | ---: |
| First run `BVEhUYAedcE3gxpRe` | 10 | 10 |
| Second run, same input `XbK0v3GJxhFcdGHnj` | 0 | **0** |
| Repeat on the current build `9DVPxei2l7VdL7LtF` | 0 | **0** |

See [`sample-output.csv`](./sample-output.csv) and [`sample-output.json`](./sample-output.json) for full verified rows.

## What's Included

- [`n8n-workflow.json`](./n8n-workflow.json) — Bid monitor with a dry-run sample lane, manual and weekday triggers, settings for portals, keywords, states and deadlines, dedupe against a Google Sheets bid log, deadline grouping, one Slack and email digest, and error alerts (uses an `httpHeaderAuth` credential, no hardcoded token).
- [`make-blueprint-guide.md`](./make-blueprint-guide.md) — Step-by-step Make.com HTTP + Iterator + Google Sheets setup.
- [`mcp-config.json`](./mcp-config.json) — Pinned Apify MCP server config for Claude Desktop, Cursor, or any MCP client.
- [`sample-input.json`](./sample-input.json) — Example Recurring Monitor input.
- [`llms.txt`](./llms.txt) — Concise machine-readable summary for AI agents.

## Links

- **Apify Store:** https://apify.com/goodworksstudio/state-local-bids-monitor
- **Apify MCP:** `https://mcp.apify.com?tools=goodworksstudio/state-local-bids-monitor`
