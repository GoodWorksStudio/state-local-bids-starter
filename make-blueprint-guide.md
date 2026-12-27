# Make.com setup: State & Local Bids Monitor to Google Sheets

By Good Works Studio.

Actor: https://apify.com/goodworksstudio/state-local-bids-monitor

## Step 1 — Schedule

Add a **Schedule** trigger set to run once daily.

## Step 2 — Call the Actor

Add **HTTP → Make a request**.

- URL: `https://api.apify.com/v2/acts/goodworksstudio~state-local-bids-monitor/run-sync-get-dataset-items?memory=512`
- Method: `POST`
- Header `Authorization`: `Bearer YOUR_APIFY_TOKEN`
- Header `Content-Type`: `application/json`
- Body type: Raw, JSON
- Request content:

```json
{
  "portals": ["texas_esbd", "bidnet_direct", "nyc_crol"],
  "onlyNewSinceLastRun": true,
  "monitorKey": "daily-bids-feed",
  "fetchDetails": true,
  "maxItems": 25
}
```

Turn on **Parse response**. Because `onlyNewSinceLastRun` is true, repeat bids already delivered under `daily-bids-feed` are skipped and not charged.

## Step 3 — Append new bids to Google Sheets

Add an **Iterator** on the HTTP array, then **Google Sheets → Add a Row**.

Map these flat fields: `portal`, `state`, `solicitationId`, `title`, `agency`, `dueDateIso`, `daysUntilDue`, `urgencyTier`, `priorityScore`, `contactName`, `contactEmail`, `contactPhone`, `url`.

Cost is $0.005 per run plus $0.012 per new bid ($0.006 extra when `fetchDetails` extracts detail content).
