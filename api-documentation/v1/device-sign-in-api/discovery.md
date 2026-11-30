# Discovery

Tells an app whether this server offers device sign-in right now, and gives
every URL the app needs, built from the address the app used. It needs no
authentication.

## Endpoint URL

```http
Local Host   :  GET http://127.0.0.1:5000/.well-known/openalgo-device
LAN Address  :  GET http://<lan-address>:5000/.well-known/openalgo-device
Custom Domain:  GET https://<your-custom-domain>/.well-known/openalgo-device
```

## Sample cURL Request

```bash
curl https://<your-custom-domain>/.well-known/openalgo-device
```

## Sample API Response: Device Sign-in On

```json
{
  "device_sign_in": true,
  "device_auth_version": 1,
  "openalgo_version": "2.0",
  "device_authorization_endpoint": "https://<your-custom-domain>/oauth/device/code",
  "token_endpoint": "https://<your-custom-domain>/oauth/device/token",
  "revocation_endpoint": "https://<your-custom-domain>/oauth/device/revoke",
  "verification_uri": "https://<your-custom-domain>/device",
  "grant_types_supported": ["urn:ietf:params:oauth:grant-type:device_code", "refresh_token"],
  "token_endpoint_auth_methods_supported": ["none"],
  "clients_supported": ["openalgo-mobile", "openalgo-tv"],
  "scopes_supported": ["read:market", "read:account", "write:orders", "read:charts"],
  "scopes_reserved": ["write:charts"],
  "api_bearer": true,
  "websocket": {
    "url": "wss://<your-custom-domain>/ws",
    "auth_field": "access_token",
    "reachable_from_network": true
  },
  "chart_sync": {
    "version": 1,
    "state_endpoint": "https://<your-custom-domain>/chart-sync/api/state",
    "module_endpoint": "https://<your-custom-domain>/chart-sync/api/modules/",
    "instrument_endpoint": "https://<your-custom-domain>/chart-sync/api/instrument"
  },
  "watchlists": {
    "version": 1,
    "lists_endpoint": "https://<your-custom-domain>/watchlist/api/device/lists"
  }
}
```

## Sample API Response: Turned Off or Not Ready

```json
{
  "device_sign_in": false,
  "device_auth_version": 1,
  "reason": "turned_off"
}
```

## Response Fields

| Field | Description |
| --- | --- |
| `device_sign_in` | `true` when an app may sign in now |
| `device_auth_version` | The device sign-in protocol version, `1`. An app decides by this and `device_sign_in`, not by version strings |
| `reason` | Only when `device_sign_in` is `false`: `turned_off` (the admin turned it off on **Admin**, **Device sign-in**) or `server_not_ready` (an `API_KEY_PEPPER` shorter than 32 characters, or the server could not prepare its signing key or tables) |
| `openalgo_version` | Major and minor only, for example `"2.0"` |
| `device_authorization_endpoint`, `token_endpoint`, `revocation_endpoint` | The three sign-in endpoints |
| `verification_uri` | The approval page, `/device` |
| `clients_supported` | `openalgo-mobile`, `openalgo-tv` |
| `scopes_supported` | Scopes a device may be granted now. `write:orders` is left out while the admin has **Allow devices to trade** off |
| `scopes_reserved` | Known scopes that are not grantable yet, so an app can tell "not yet" from "unknown" |
| `api_bearer` | `true`: `/api/v1` accepts the device's Bearer token |
| `websocket.url` | The live feed for this address: `WEBSOCKET_URL` as configured when its host is the address the app used (a domain install), otherwise `ws://<that host>:<WEBSOCKET_PORT>` (`wss://` when the request came over https) |
| `websocket.auth_field` | `access_token`, the field the `authenticate` message carries |
| `websocket.reachable_from_network` | `false` only when `WEBSOCKET_HOST` is a loopback address, so the app can say "Set WEBSOCKET_HOST to 0.0.0.0 in .env and restart OpenAlgo" |
| `chart_sync` | Where a device with `read:charts` reads the chart setup, its modules and instrument facts. See [Chart Sync Device Reads](chart-sync.md) |
| `watchlists` | From OpenAlgo 2.0.3.9: where a device with `read:charts` reads the web's watchlists. `version` is the reply's version (`1`) and `lists_endpoint` is the route, built from the address the app used. A server older than 2.0.3.9 has no such block, and an app should then not call the route. See [Watchlists for Devices](watchlists.md) |

## Notes

* **Every URL is built from the request's `Host` header** (never `X-Forwarded-Host`), and the scheme is https when the request arrived over TLS, came through a trusted proxy that sent `X-Forwarded-Proto: https`, or used the host of an https `HOST_SERVER`. `HOST_SERVER` itself is never used for these URLs. A malformed `Host` is a 400 `invalid_request`.
* The reply is sent with `Cache-Control: no-store` and `Vary: Host`.
* Limited to 30 requests a minute per client address.
* **An older server** has no such route and answers 404. `/.well-known/*` is on the 404 tracker's safe list, so probing it never counts toward an IP ban. An app should then say the server has no device sign-in.
* The answer reflects the admin's switch at the moment of the request; no restart is involved.

**Back to**: [Device Sign-in API](README.md)
