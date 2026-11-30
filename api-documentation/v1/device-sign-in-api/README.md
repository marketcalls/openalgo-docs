# Device Sign-in API

Device sign-in lets the OpenAlgo mobile and TV apps sign in to an OpenAlgo
server with a short code instead of the API key. It is an OAuth 2.0 device
authorization grant (RFC 8628) with rotating refresh tokens. The signed-in
device then calls `/api/v1` and the WebSocket proxy with a short-lived access
token, and the server uses the account's own API key on its behalf, so the
device never holds the key.

This page is for developers. For traders, see
[Device Sign-in (Mobile and TV Apps)](../../../new-features/device-sign-in/README.md).

{% hint style="info" %}
**Nothing changes for API-key clients.** A request that carries an API key is
handled exactly as before, and a Bearer header next to it is ignored. Device
sign-in is an extra way in, available from OpenAlgo 2.0.3.7, and off until an
admin turns it on in **Admin**, **Device sign-in**.
{% endhint %}

***

## The flow

1. **Discovery.** The app reads `GET /.well-known/openalgo-device`, which says whether device sign-in is on and gives every URL it needs, built from the address the app used.
2. **Device code.** The app calls `POST /oauth/device/code` and shows the user code (for example `BDKF-QRTW`) and a QR code of `verification_uri_complete`.
3. **Approval.** The trader opens `/device` on the OpenAlgo web, signed in, and approves with the permissions they tick. This is a web page, not an API.
4. **Token.** Meanwhile the app polls `POST /oauth/device/token` every `interval` seconds. After approval it receives an access token and a refresh token.
5. **Use.** The app calls `/api/v1/*` with `Authorization: Bearer <access_token>`, authenticates on the WebSocket with `access_token`, and, with Charts, reads the chart setup from `/chart-sync/api/*` and (from OpenAlgo 2.0.3.9) the web watchlists from `/watchlist/api/device/lists`.
6. **Refresh.** Before the access token expires, the app refreshes it with the refresh token, which rotates on every use.
7. **Sign out.** The app's own sign-out calls `POST /oauth/device/revoke`. The trader can also sign the device out on **Connected devices** (`/devices`).

***

## Endpoints

These endpoints live outside `/api/v1` and are not counted in the
[77-pair v1 inventory](../README.md).

| Method | Path | While device sign-in is off | Page |
| --- | --- | --- | --- |
| GET | `/.well-known/openalgo-device` | Answers `"device_sign_in": false` with `reason` | [Discovery](discovery.md) |
| POST | `/oauth/device/code` | 404 `turned_off` | [Device Code](device-code.md) |
| POST | `/oauth/device/token` | 404 `turned_off` | [Token and Refresh](device-token.md) |
| POST | `/oauth/device/revoke` | Works | [Revoke (Sign Out)](revoke.md) |
| any | `/api/v1/*` with `Authorization: Bearer` | 401 `invalid_token` | [Bearer Tokens on /api/v1](bearer-tokens.md) |
| WS | `authenticate` with `access_token` on port 8765 or `/ws` | `AUTHENTICATION_ERROR` | [WebSocket with a Device Token](websocket.md) |
| GET | `/chart-sync/api/state`, `/chart-sync/api/modules/<sha256>`, `/chart-sync/api/instrument` | 401 `invalid_token` | [Chart Sync Device Reads](chart-sync.md) |
| GET | `/watchlist/api/device/lists` (from 2.0.3.9) | 401 `invalid_token` | [Watchlists for Devices](watchlists.md) |

The four sign-in endpoints take `application/x-www-form-urlencoded` bodies, as
RFC 8628 and RFC 6749 require; a JSON body is refused with `invalid_request`.
They answer JSON with `Cache-Control: no-store`, set no cookie, need no CSRF
token and send no CORS headers (they are for native apps). While device sign-in
is off or not ready, `code` and `token` answer `404` with
`{"error": "turned_off", ...}` (or `server_not_ready`), as a server without the
feature does; the app then reads discovery to tell why. Such a refusal is never
`invalid_grant`, so no device signs itself out while an admin has the feature
off.

***

## Clients

There is no client registration. Two first-party public clients are built in:

| `client_id` | Shown to the trader as | Permissions asked for when `scope` is omitted |
| --- | --- | --- |
| `openalgo-mobile` | OpenAlgo Mobile | `read:market read:account write:orders read:charts` |
| `openalgo-tv` | OpenAlgo TV | `read:market read:account read:charts` |

A public client cannot prove who it is, so the approval page says "This request
says it is OpenAlgo Mobile". The protection against a stranger's device is the
approval rules (a recent password check, a typed code from a different network,
Trading never pre-ticked), not the client id.

## Scopes

| Scope | Approval page label | Covers |
| --- | --- | --- |
| `read:market` | Market data | Quotes, depth, history, option chains and Greeks, symbol search, expiries, holidays and timings, research tools; WebSocket market data |
| `read:account` | Account | Orders, trades, positions, holdings, funds, margin, analyzer status, strategy runs; WebSocket order updates |
| `write:orders` | Trading | Place, modify and cancel orders, close positions, GTT orders, strategy start, stop and close. Not grantable while the admin has **Allow devices to trade** off |
| `read:charts` | Charts | The chart setup saved by `/trading`, through `/chart-sync/api/*`, and from 2.0.3.9 your web watchlists, through `/watchlist/api/device/lists` |
| `write:charts` | Change charts | Reserved: listed under `scopes_reserved`, refused as `invalid_scope`, never in a token |

`read:market`, `read:account` and `write:orders` have the same names and
meaning as Remote MCP's scopes. The full endpoint-to-scope map is on
[Bearer Tokens on /api/v1](bearer-tokens.md#scope-map).

## Lifetimes

| What | Lifetime |
| --- | --- |
| Device code and user code | 600 seconds; polling interval 5 seconds |
| Access token | 900 seconds (RS256 JWT, `typ` `at+jwt`) |
| Refresh token | Rotates on every use; lapses 30 days after it was issued, so a device unused for 30 days must be approved again |
| A grant that includes `write:orders` | Ends 90 days after approval, however often it is refreshed |
| The trader's approval password check | Within the last 10 minutes |

These are fixed, not configurable. The daily 03:00 broker logout does not sign
a device out; see [Bearer Tokens on /api/v1](bearer-tokens.md#after-the-daily-0300-logout).

## Security notes for app developers

* Read every URL from discovery. Never build paths yourself, and never use `HOST_SERVER`: a phone cannot reach `127.0.0.1`.
* From an internet address, `code` and `token` require https ("Use this server's https address to sign in."). From OpenAlgo 2.0.3.8 they also require it from a client the server cannot place (`unknown`: an untrusted Docker gateway, or a trusted proxy that did not name the client), with "This server cannot tell which network this device connects from, so it needs its https address. An admin can set Trusted proxies in Admin, Device sign-in." Plain http is accepted from a local-network address only. `revoke` accepts plain http on purpose: by then the token has crossed the network, and accepting ends the device.
* Send the access token only in the `Authorization` header. An `access_token` in a query string or a body is never read.
* Refresh single-flight: one refresh in flight at a time. Presenting a refresh token twice outside the 60-second retry grace is treated as theft and signs the device out.
* Open the approval link in the system browser or a Custom Tab, never an in-app WebView that could read the trader's OpenAlgo password and session.
* Store tokens in the platform keystore. Never log them.

Design: [56 - Device Sign-in and Chart Sync](../../../developers/design-documentation/56-device-sign-in-and-chart-sync.md).
