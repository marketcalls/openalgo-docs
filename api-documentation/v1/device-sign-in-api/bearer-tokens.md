# Bearer Tokens on /api/v1

A signed-in device calls the same `/api/v1` endpoints as every other client.
It sends its access token in the `Authorization` header and no API key. The
server checks the token and the device's permissions, then puts the account's
own API key into the request on the server, so every endpoint behaves for the
device exactly as for the API key, and the device never sees the key.

## Sample Request

```http
POST /api/v1/quotes
Authorization: Bearer <access_token>
Content-Type: application/json

{"symbol": "SBIN", "exchange": "NSE"}
```

```bash
curl -X POST https://<your-custom-domain>/api/v1/quotes \
  -H 'Authorization: Bearer <access_token>' \
  -H 'Content-Type: application/json' \
  -d '{"symbol": "SBIN", "exchange": "NSE"}'
```

The response is the endpoint's usual response. Leave `apikey` out of the body.

***

## Which way a request is read

| The request carries | How it is handled |
| --- | --- |
| An API key anywhere: `apikey` in the JSON body, `apikey` as a query parameter, or an `X-API-KEY` header | Exactly as before. A Bearer header next to the key is ignored, never verified |
| `Authorization: Bearer <token>` and no API key | Checked as a signed-in device's request (below) |
| Neither | As before: the endpoint's own validation refuses it |

So TradingView, Amibroker, ChartInk, Excel, Python scripts, a Flow HTTP node,
or a proxy that adds its own `Authorization: Bearer` header next to an API key
see no change. The token is read from the header only: an `access_token` in a
query string or a body is never read. `OPTIONS` requests are not checked.

## What the server does with a device's request

1. Device sign-in must be on.
2. The token must be a valid device access token: RS256 signature, `typ` `at+jwt`, issuer `urn:openalgo:device-auth`, audience `urn:openalgo:api`, not expired. A Remote MCP token is refused here, and a device token is refused by `/mcp`.
3. The endpoint must be in the [scope map](#scope-map) and the token must hold its scope. `write:orders` also needs **Allow devices to trade** on.
4. The device must still be signed in.
5. The account must have an API key. It is decrypted on the server, put into the request (`apikey` in the JSON body for a POST, in the query for a GET), and never written to the request environment, the traffic log or the order logs.

From there the request runs the API-key code path unchanged: order mode (auto,
or semi-auto through the Action Center), analyzer mode and the sandbox, rate
limits, the order logs and broker dispatch. A body that is not a JSON object is
refused with 400 `invalid_request`, because there is nowhere to put the key.

***

## Errors

Errors keep the API's shape and add the OAuth `error` field, with
`WWW-Authenticate: Bearer realm="openalgo", error="..."` (RFC 6750):

```json
{
  "status": "error",
  "message": "This device was signed out. Sign in again from the app.",
  "error": "invalid_token"
}
```

| Status | `error` | When | Sample `message` |
| --- | --- | --- | --- |
| 401 | `invalid_request` | The Bearer header is empty or malformed | |
| 401 | `invalid_token` | Device sign-in is turned off or not ready | "Device sign-in is turned off on this server." |
| 401 | `invalid_token` | The token is not valid, or has expired (the app refreshes it) | "This device's sign-in has expired. The app renews it on its own; try again." |
| 401 | `invalid_token` | The device was signed out | "This device was signed out. Sign in again from the app." |
| 403 | `insufficient_scope` | The device was not given this endpoint's permission; `WWW-Authenticate` names the `scope` | "This device was not allowed to trade. Sign it out and sign it in again with Trading ticked." |
| 403 | `insufficient_scope` | Trading from devices is turned off on this server | "Trading from signed-in devices is turned off on this server." |
| 403 | `insufficient_scope` | The endpoint is not for devices | "Signed-in devices cannot use this part of the API. Use your API key for it." |
| 403 | | The account has no API key | "Create your API key on the API Key page; signed-in devices use it on the server." |
| 400 | `invalid_request` | The body is not a JSON object | |

A token with a bad signature or unreadable contents counts toward the IP ban
for the client's address, as an invalid API key does. An expired but genuine
token does not, so a phone waking from sleep is never banned. The endpoint's
own rate limit applies to every request the check lets through.

***

## After the daily 03:00 logout

The daily logout never signs a device out. After it, a device's call is
answered exactly as the same call with the API key (for example `403`
"Invalid openalgo apikey" while the broker is logged out) until the broker is
logged in again on the OpenAlgo web. The device needs no new approval, and its
refresh keeps working across 03:00.

***

## Scope map

Every registered `/api/v1` method and path (77 pairs) is mapped, and anything
not mapped is refused: Trading 17, Account 17, Market data 25, any granted
permission 1, and not for devices 17. flask-restx's own two routes
(`GET /api/v1/swagger.json`, `GET /api/v1/`) are not for devices either. The
code is `utils/device_auth/api_scope_map.py`.

**Trading (`write:orders`)**: POST `placeorder`, `placesmartorder`,
`modifyorder`, `cancelorder`, `closeposition`, `cancelallorder`, `basketorder`,
`splitorder`, `optionsorder`, `optionsmultiorder`, `placegttorder`,
`modifygttorder`, `cancelgttorder`, `strategy/start`, `strategy/stop`,
`strategy/close_all`, `strategy/close_leg`.

**Account (`read:account`)**: POST `funds`, `orderbook`, `tradebook`,
`positionbook`, `holdings`, `orderstatus`, `openposition`, `margin`,
`analyzer` (analyzer status), `gttorderbook`, `pnl/symbols`,
`portfolio/holdings`, `strategy/list`, `strategy/status`, `strategy/runs`,
`strategy/orders`, `strategy/events`.

**Market data (`read:market`)**: POST `quotes`, `multiquotes`, `depth`,
`history`, `intervals`, `symbol`, `search`, `expiry`, `optionsymbol`,
`optionchain`, `optiongreeks`, `multioptiongreeks`, `syntheticfuture`,
`market/holidays`, `market/timings`, `charges`, `portfolio/backtest`,
`portfolio/tearsheet`, `sip/backtest`, `sectorrotation`; GET
`ticker/<symbol>`, `instruments`, `portfolio/benchmarks`, `sip/frequencies`,
`sectorrotation/options`.

**Any granted permission**: POST `ping`.

**Not for devices**, whatever the token holds:

| Endpoint | Why |
| --- | --- |
| POST `analyzer/toggle` | Switches every tool on the server (Flow, Python strategies, TradingView webhooks) between analyzer mode and live at once, which is broader than "this device may trade" |
| GET, POST `telegram/config`; POST `telegram/start`, `telegram/stop`, `telegram/broadcast`; GET `telegram/users`, `telegram/stats`; GET, POST `telegram/preferences` | Bot administration |
| POST `telegram/webhook` | Telegram's own callback, authenticated by its secret header |
| POST `telegram/notify`, `whatsapp/notify`, `slack/notify`, `discord/notify` | Sending alerts; a phone and a TV have notifications of their own |
| GET, POST `chart` | Saved TradingView chart preferences behind the API key. Devices read the chart setup from [chart sync](chart-sync.md) instead |

A device approved before a permission existed, or without it, signs in again
to get it: a refresh never adds a permission.

**Back to**: [Device Sign-in API](README.md)
