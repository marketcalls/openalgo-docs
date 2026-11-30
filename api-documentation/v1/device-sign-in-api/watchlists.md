# Watchlists for Devices

From OpenAlgo 2.0.3.9, a device given Charts (`read:charts`) reads the
watchlists the trader keeps on the OpenAlgo web (the lists in the `/trading`
watchlist panel), with the same Bearer header it sends to `/api/v1`. The read
is one way: a device cannot create, rename, reorder or delete a list or an
instrument. OpenAlgo TV shows these lists.

For traders, see [Approve a Device](../../../new-features/device-sign-in/approve-a-device.md).

## Endpoint

Read the URL from the `watchlists` block of [Discovery](discovery.md), which is
built from the address the device used. A server older than 2.0.3.9 has no
block, and an app should not call the route there.

| Method | Path | Who | Purpose |
| --- | --- | --- | --- |
| GET | `/watchlist/api/device/lists` | A device with Charts only | The account's watchlists and their symbols, with an ETag |

Every other route under `/watchlist/api/` stays web-only: it takes the signed-in
web session, and a device token reaches none of them (on `/watchlist/api/lists`
it gets the session's 401).

***

## GET /watchlist/api/device/lists

The account is the token's subject. There is no request body and no parameter.

```bash
curl https://<your-custom-domain>/watchlist/api/device/lists \
  -H 'Authorization: Bearer <access_token>' \
  -H 'Accept: application/json' \
  -H 'If-None-Match: "wl1-<etag>"'
```

### Sample reply

```json
{
  "version": 1,
  "lists": [
    {"id": 7, "name": "Banks", "items": [
      {"symbol": "HDFCBANK", "exchange": "NSE"},
      {"symbol": "BANKNIFTY", "exchange": "NSE_INDEX"}
    ]},
    {"id": 3, "name": "Nifty 50", "items": []}
  ]
}
```

* The reply is the JSON object above, not wrapped in `status` and `data`.
* The lists are in the order the web shows them, and each list's instruments in their order. Another account's lists never appear.
* At most 50 lists and 250 instruments a list, the web's own limits. An account with no lists gets `"lists": []`.
* **ETag** `"wl1-<32 hex>"` names the exact reply. Any change to a list, its name, its instruments or their order changes it. `If-None-Match` answers `304` with the ETag and no body when nothing changed, so an unchanged read costs almost nothing.
* Headers: `Cache-Control: private, no-cache`, `Vary: Authorization, Cookie, Accept-Encoding` and `X-Content-Type-Options: nosniff`.
* Readers ignore fields they do not know.

## Refusals

A refusal of a Bearer request is JSON with `Cache-Control: no-store`, and the 401 and 403 carry a `WWW-Authenticate: Bearer realm="openalgo"` header.

| Status | When |
| --- | --- |
| 401 `invalid_request` | No Bearer header, whatever session cookie or API key comes with it. An API key is not accepted here |
| 401 `invalid_token` | A signed-out device, a bad or expired token, device sign-in turned off, or a Remote MCP access token |
| 403 `insufficient_scope` | A token without Charts; `WWW-Authenticate` names `scope="read:charts"`: "This device was not allowed to read charts. Sign it out and sign it in again with Charts ticked." |
| 429 | Over the rate limit: "Too many watchlist requests. Try again in a minute." with `reason: "rate_limited"` and `Retry-After: 60` |
| 500 | The lists could not be read: "Your watchlists could not be read. Try again in a minute." A failed read is never answered as an account with no lists |

## Rate limit

60 requests a minute per device.

## Who can read

| Caller | Reads the lists |
| --- | --- |
| Device token with `read:charts` | Yes |
| Device token without it | No (403) |
| Remote MCP access token | No (401) |
| API key | No (401) |
| Web session | Through the web's own `/watchlist/api/*` routes, not this one |

Devices approved before 2.0.3.9 keep Charts, so from 2.0.3.9 they can read the
lists. To withhold them from a device, sign it out on **Connected devices** and
approve it again with Charts unticked.

**Back to**: [Device Sign-in API](README.md)
