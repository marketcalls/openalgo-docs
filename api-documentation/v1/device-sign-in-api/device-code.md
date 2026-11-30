# Device Code

Starts a sign-in (RFC 8628 device authorization request). The app receives a
device code to poll with and a short user code to show the trader.

## Endpoint URL

```http
Local Host   :  POST http://127.0.0.1:5000/oauth/device/code
LAN Address  :  POST http://<lan-address>:5000/oauth/device/code
Custom Domain:  POST https://<your-custom-domain>/oauth/device/code
```

Use the `device_authorization_endpoint` from [Discovery](discovery.md) rather
than building this URL.

## Request Parameters

Form-encoded (`application/x-www-form-urlencoded`).

| Parameter | Required | Description |
| --- | --- | --- |
| `client_id` | Yes | `openalgo-mobile` or `openalgo-tv`. Anything else is `invalid_client` |
| `scope` | No | Space-delimited scopes from `scopes_supported`. When omitted, the client's defaults that are grantable now. A reserved or unknown scope is `invalid_scope` |
| `device_name` | No | The device's own name, shown on the approval page in quotes, for example `Pixel 8`. Trimmed to 40 characters; letters, digits, spaces and `-_.()'` only, otherwise the app's display name is shown instead |

## Sample cURL Request

```bash
curl -X POST https://<your-custom-domain>/oauth/device/code \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'client_id=openalgo-mobile' \
  --data-urlencode 'scope=read:market read:account read:charts' \
  --data-urlencode 'device_name=Pixel 8'
```

## Sample API Response

```json
{
  "device_code": "<device_code>",
  "user_code": "BDKF-QRTW",
  "verification_uri": "https://<your-custom-domain>/device",
  "verification_uri_complete": "https://<your-custom-domain>/device?user_code=BDKF-QRTW",
  "expires_in": 600,
  "interval": 5
}
```

## Response Fields

| Field | Description |
| --- | --- |
| `device_code` | 43 URL-safe characters (256 bits). Secret to the app: it polls the token endpoint with it. Never show or log it |
| `user_code` | 8 letters from `BCDFGHJKLMNPQRSTVWXZ` (no vowels, no look-alike characters), shown as `XXXX-XXXX`. Matching ignores case and anything outside the alphabet, so `bdkf qrtw` is the same code |
| `verification_uri` | The approval page |
| `verification_uri_complete` | The approval page with the code filled in: open it, or show it as a QR code |
| `expires_in` | 600: the code lasts ten minutes |
| `interval` | 5: the minimum seconds between token polls |

## Errors

RFC 6749 section 5.2 bodies, `{"error": "...", "error_description": "..."}`.

| Status | `error` | When |
| --- | --- | --- |
| 400 | `invalid_client` | Unknown `client_id` |
| 400 | `invalid_scope` | A reserved, unknown or not grantable scope ("The app asked for a permission this server does not offer.") |
| 400 | `invalid_request` | A missing `client_id`, a body that is not form-encoded, an unreadable `Host`, or plain http from an internet address ("Use this server's https address to sign in.") or, from 2.0.3.8, from a client the server cannot place ("This server cannot tell which network this device connects from, so it needs its https address. An admin can set Trusted proxies in Admin, Device sign-in.") |
| 404 | `turned_off` or `server_not_ready` | Device sign-in is off or not ready; read [Discovery](discovery.md) |
| 429 | `temporarily_unavailable` | Too many requests or too many sign-ins waiting, with `Retry-After: 60` |

## Limits

* 10 requests a minute and 30 an hour per client address, and 120 an hour for the whole install.
* At most 20 sign-ins may be waiting for approval on the install, and 3 per client address.
* The client address comes from device sign-in's own resolver (the **Trusted proxies** and **Client IP header** settings on **Admin**, **Device sign-in**), not from `TRUST_PROXY_HEADERS`.

The server records the client address and its network, the `Host` the app
used, the first 200 characters of its User-Agent and the time, to show the
trader on the approval page. Codes are stored only as keyed digests.

**Back to**: [Device Sign-in API](README.md)
