# Chart Sync Device Reads

The chart setup that `/trading` saves (studies and their settings, chart
settings, drawings, and the OpenScript studies they use) is read by a device
given Charts (`read:charts`), with the same Bearer header it sends to
`/api/v1`. These endpoints are outside `/api/v1`. Saving is the web's alone:
nothing a device does is written back.

For traders, see [Chart Sync for Phone and TV](../../../new-features/chart-sync.md).

## Endpoints

Read the URLs from the `chart_sync` block of [Discovery](discovery.md); they
are built from the address the device used.

| Method | Path | Who | Purpose |
| --- | --- | --- | --- |
| GET | `/chart-sync/api/state?v=1&budget=<bytes>` | The signed-in web session, or a device with Charts | The chart setup and its module manifest, with an ETag |
| GET | `/chart-sync/api/modules/<sha256>` | The signed-in web session, or a device with Charts | One OpenScript source by the SHA-256 the manifest listed |
| GET | `/chart-sync/api/instrument?symbol=<symbol>&exchange=<exchange>` | A device with Charts only | The instrument facts an OpenScript study reads |
| PUT | `/chart-sync/api/state` | The signed-in web session with its CSRF token, never a device | The web's save |
| GET | `/chart-sync/api/summary` | The signed-in web session, never a device | The web's own bookkeeping, including whether a device reads charts |

***

## GET /chart-sync/api/state

```bash
curl https://<your-custom-domain>/chart-sync/api/state?v=1 \
  -H 'Authorization: Bearer <access_token>' \
  -H 'Accept-Encoding: gzip' \
  -H 'If-None-Match: "cs1-<etag>"' \
  --compressed
```

| Parameter | Description |
| --- | --- |
| `v` | The highest envelope version the app reads. The answer is the highest version the server writes that is not above it (1 today). 1 when absent; anything but a positive integer is a 400 |
| `budget` | Bounds the bytes of drawings sent: default 1,200,000, at most 8,388,608. The drawings of each on-screen pane's current instrument come first, then the pane's other instruments, newest first. `drawings_omitted` counts what was left out |

A shortened sample reply:

```json
{
  "status": "success",
  "data": {
    "format": "openalgo.chart-setup",
    "version": 1,
    "store_id": "<store_id>",
    "revision": 42,
    "saved_at": "2026-11-28T11:12:40Z",
    "writer": {"library": "2.7.5", "openalgo": "2.0.3.7"},
    "workspace_context": "grid",
    "workspace": {"activePaneId": "p0", "panes": [{"id": "p0", "symbol": "NIFTY", "exchange": "NSE_INDEX", "interval": "5m", "chartType": "candlestick", "chart": {"version": 1, "indicators": []}}]},
    "drawings": {"grid": {"p0": {"NSE_INDEX:NIFTY": {"version": 2, "drawings": []}}}},
    "drawings_omitted": 0,
    "preferences": {"timeframes": {"version": 1, "favorites": ["1m", "5m", "15m", "1h", "D"], "custom": []}},
    "custom_ids": {},
    "modules": {
      "indicators": [],
      "openscript": [{"file": "rsi_div.oscript", "id": "openscript:rsi_div", "sha256": "<sha256>", "bytes": 2210}],
      "skipped": [{"file": "vwap_bands.js", "reason": "not_on_devices"}]
    }
  }
}
```

* **ETag** `"cs1-<32 hex>"` names the exact content of the reply. `If-None-Match` answers `304` with no body when nothing changed, which is what an app open costs when the setup is unchanged.
* **gzip.** With `Accept-Encoding: gzip`, a reply of 1 KiB or more is compressed.
* **Nothing saved yet**: `200` with revision 0, `store_id: null` and `workspace: null`, plus the manifest.
* Headers: `Cache-Control: private, no-cache` and `Vary: Authorization, Cookie, Accept-Encoding`.
* Readers ignore fields they do not know; fields may be added within version 1.

***

## GET /chart-sync/api/modules/&lt;sha256&gt;

Returns one file the manifest listed, by its SHA-256 (64 lower-case hex
characters). An OpenScript source is served as `text/plain`, with
`Cache-Control: private, max-age=31536000, immutable`. The app compiles the
source itself. A changed or unknown hash is a JSON 404 ("This indicator changed
on OpenAlgo. Open the chart again to fetch it."), and the app reads the state
again on its next open.

## GET /chart-sync/api/instrument

Device only: a request without a Bearer header is a 401. Answers the facts an
OpenScript study reads (exchange, time zone, tick, lot size and session), the
same as the web's `/openscript/instrument`, from the master contract and the
market calendar.

***

## What a device never receives

* **No custom JavaScript indicator in this release** (OpenAlgo 2.0.3.7). A device's manifest lists none: each is under `skipped` with `reason: "not_on_devices"`, and asking for one by its hash is a JSON 404 with the same reason: "Custom JavaScript indicators are not sent to devices yet. They run on the OpenAlgo web." The web session gets the full listing.
* **No key or token.** Settings whose names look like a credential are removed before storage, values that contain one of the account's saved credentials are emptied, and every reply is searched for each credential the server holds before it leaves. A file that contains one is listed in `skipped` with `reason: "contains_credential"` and never served.
* **Nothing unchecked.** While those credentials cannot be read, every read answers 503 with `reason: "check_unavailable"` and serves nothing: "Chart sync is paused: a saved key or token could not be read. Generate the API key again or log in to the broker again."
* Alerts, one-click trading and the other trading preferences are never saved for devices.

## Refusals

| Status | When |
| --- | --- |
| 401 | A signed-out device, a bad or expired token, device sign-in turned off, or a Remote MCP access token. A Bearer header is decided by the token alone, even next to a signed-in web session |
| 401 | An API key: it is not accepted on these endpoints, in a query, a body or a header |
| 403 `insufficient_scope` | A token without Charts; `WWW-Authenticate` names `scope="read:charts"`: "This device was not allowed to read charts. Sign it out and sign it in again with Charts ticked." |
| 404 | An unknown or changed module hash, or a custom indicator (`not_on_devices`) |
| 429 | Over the rate limit: "Too many chart setup requests. Try again in a minute." |
| 503 `check_unavailable` | The saved credentials could not be read |
| 503 `unavailable` | The chart sync tables do not exist yet: "Chart setup cannot be saved yet. Restart OpenAlgo to finish its update." |

## Rate limits

Per device (per account for the web): state 60, modules 300 and instrument 120
requests a minute.

A device approved before Charts could be given, or with Charts unticked, signs
in again to get it: a refresh never adds a permission.

From OpenAlgo 2.0.3.9 Charts also lets a device read the web's watchlists: see [Watchlists for Devices](watchlists.md).

**Back to**: [Device Sign-in API](README.md)
