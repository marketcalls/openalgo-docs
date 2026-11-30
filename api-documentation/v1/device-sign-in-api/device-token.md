# Token and Refresh

One endpoint serves two grants: the device-code grant, which the app polls
while the trader approves, and the refresh grant, which renews the access
token. Both answer the same success body.

## Endpoint URL

```http
Local Host   :  POST http://127.0.0.1:5000/oauth/device/token
LAN Address  :  POST http://<lan-address>:5000/oauth/device/token
Custom Domain:  POST https://<your-custom-domain>/oauth/device/token
```

Use the `token_endpoint` from [Discovery](discovery.md).

## Device-Code Grant (polling)

| Parameter | Value |
| --- | --- |
| `grant_type` | `urn:ietf:params:oauth:grant-type:device_code` |
| `device_code` | From the [Device Code](device-code.md) response |
| `client_id` | The same client that asked for the code |

```bash
curl -X POST https://<your-custom-domain>/oauth/device/token \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'grant_type=urn:ietf:params:oauth:grant-type:device_code' \
  --data-urlencode 'device_code=<device_code>' \
  --data-urlencode 'client_id=openalgo-mobile'
```

Poll every `interval` seconds until the answer is a success or a final error.
Until the trader decides, the answer is `authorization_pending`. A poll sooner
than `interval` after the previous one is `slow_down`: that request's interval
grows by 5 seconds, to at most 60, and the new value is returned as
`interval`. A device code can be exchanged once.

## Refresh Grant

| Parameter | Value |
| --- | --- |
| `grant_type` | `refresh_token` |
| `refresh_token` | The current refresh token |
| `client_id` | The client the device signed in as |
| `scope` | Optional: a subset of the granted scopes. A refresh can keep or narrow permissions, never add one |

```bash
curl -X POST https://<your-custom-domain>/oauth/device/token \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'grant_type=refresh_token' \
  --data-urlencode 'refresh_token=<refresh_token>' \
  --data-urlencode 'client_id=openalgo-mobile'
```

## Sample API Response (both grants)

```json
{
  "access_token": "<access_token>",
  "token_type": "Bearer",
  "expires_in": 900,
  "refresh_token": "oadr_<refresh_token>",
  "scope": "read:account read:market write:orders",
  "device_id": "<device_id>"
}
```

| Field | Description |
| --- | --- |
| `access_token` | An RS256 JWT for `/api/v1`, the WebSocket and chart sync. It works on every address of the server: a token received through the LAN address also works on the domain |
| `token_type` | `Bearer` |
| `expires_in` | 900 seconds, never past the end of a Trading grant's 90 days |
| `refresh_token` | `oadr_` followed by 43 URL-safe characters. The prefix lets secret scanners recognise it. The server keeps only a keyed digest |
| `scope` | The granted scopes, space-delimited |
| `device_id` | The device's public id, as listed on **Connected devices** |

## Errors

RFC 6749 section 5.2 bodies, status 400 unless noted.

| `error` | When | What the app does |
| --- | --- | --- |
| `authorization_pending` | Not decided yet | Keep polling |
| `slow_down` | Polled too soon | Use the returned `interval` |
| `access_denied` | The trader pressed **Deny**, or typed a wrong code three times | Start again |
| `expired_token` | The ten minutes ran out before approval | Start again |
| `invalid_grant` | Unknown or already used device code; client mismatch; unknown, expired or revoked refresh token; a Trading grant past its 90 days ("This device's Trading period ended. Approve it again on the web."); a reused refresh token, which also signs the device out | Back to sign-in |
| `invalid_client` | Unknown `client_id` | |
| `invalid_scope` | A refresh asked for a scope outside the grant | |
| `invalid_request` | A missing parameter, a body that is not form-encoded, or plain http from an internet address or, from 2.0.3.8, from a client the server cannot place (`unknown`) | |
| `unsupported_grant_type` | Any other `grant_type` | |
| `turned_off`, `server_not_ready` (404) | Device sign-in is off or not ready | Keep the tokens, read discovery, and try again later. The device is not signed out |
| `temporarily_unavailable` (429) | Rate limit, with `Retry-After` | Wait |

## Rotation, retry grace and reuse

Every successful refresh issues a new refresh token and retires the one
presented. The rules:

* **Lifetime.** Each refresh token lapses 30 days after it was issued, so a device used at least once in 30 days stays signed in. A grant that includes `write:orders` also ends 90 days after approval.
* **Retry grace, once.** If the response to a refresh was lost (a mobile network drop), presenting the same token again within 60 seconds, with the same `client_id`, before its successor was ever used, is accepted once: the unused successor is discarded and a fresh one issued.
* **Reuse.** Any other second use of a retired refresh token is treated as a copied sign-in: the whole device is signed out (its tokens, and its WebSocket at once), and the answer is `invalid_grant`. **Connected devices** then shows "used from two places".
* **Refresh single-flight.** An app must run one refresh at a time; two parallel refreshes look like a replay.

## Limits

| Grant | Limit |
| --- | --- |
| Device-code grant | 20 polls a minute per device code, plus 120 a minute per client address |
| Refresh grant | 10 a minute per refresh token, with no address-wide or install-wide limit, so other traffic can never cause a 429 for a valid refresh |

**Back to**: [Device Sign-in API](README.md)
