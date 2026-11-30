# WebSocket with a Device Token

A signed-in device authenticates on the market-data WebSocket with the same
access token it sends to `/api/v1`. Everything after authentication (modes,
subscriptions, market-data messages, order updates) is the protocol described
on the [WebSocket API](../websockets.md) page.

## Connection URL

Use `websocket.url` from [Discovery](discovery.md): `wss://<your-custom-domain>/ws`
on a domain install, `ws://<lan-address>:8765` on a local network. When
discovery says `"reachable_from_network": false`, the proxy listens only on
`127.0.0.1`; set `WEBSOCKET_HOST = '0.0.0.0'` in `.env` and restart OpenAlgo.

## Authenticate

Send this within the authentication grace period (15 seconds by default):

```json
{
  "action": "authenticate",
  "access_token": "<access_token>"
}
```

`auth` is accepted as the action, as for API-key clients. A message that
carries `api_key` or `apikey` takes the API-key path whatever else it carries,
so API-key clients see no change.

## Sample Response

```json
{
  "type": "auth",
  "status": "success",
  "message": "Authentication successful",
  "broker": "zerodha",
  "user_id": "<username>",
  "auth_method": "device",
  "scopes": ["read:account", "read:market"],
  "expires_at": 1764331200,
  "supported_features": {"ltp": true, "quote": true, "depth": true}
}
```

`expires_at` is the token's expiry in epoch seconds. A refused token is
answered with `AUTHENTICATION_ERROR` and a sentence: "Your device's sign-in has
lapsed. Refresh it and connect again.", "This device was signed out. Sign in
again from the app." or "Device sign-in is turned off on this server." Three
refused tokens on one connection close it with 4401.

## Permissions per action

| Action | Needs |
| --- | --- |
| `authenticate`, `ping`, `get_broker_info`, `get_supported_brokers` | Any valid device token |
| `subscribe`, `unsubscribe`, `unsubscribe_all` | Market data (`read:market`) |
| `subscribe_orders`, `unsubscribe_orders` | Account (`read:account`) |

A refused action is answered `NOT_PERMITTED` ("This device was not given
market data access.", or account access). Any action not in the table is
refused on a device connection. The action is read from `action`, or from
`type`, and checked either way.

**No method switch.** A connection signed in with the API key that sends an
`access_token`, or one signed in with a token that sends an API key, is
answered `AUTHENTICATION_ERROR` "This connection is already signed in another
way. Open a new connection." and keeps its current sign-in.

## Renew on an open connection

Before `expires_at`, refresh the access token at the
[token endpoint](device-token.md) and send `authenticate` again with the new
token on the same connection. The subscriptions and the broker feed are kept:

```json
{
  "type": "auth",
  "status": "success",
  "reauthenticated": true,
  "expires_at": 1764332100
}
```

When the new token holds fewer permissions, the reply names them in
`"dropped": [...]` and their subscriptions are removed. A token of another
device is refused.

## Close codes

| Code | Reason | What the app does |
| --- | --- | --- |
| 4401 | `sign-in expired` (more than 30 seconds past `expires_at`; checked every 15 seconds), `sign-in failed` (three refused tokens), or `auth timeout` (no authentication in the grace period, for every client) | Refresh the token, reconnect and authenticate |
| 4403 | `device signed out`, or `device sign-in turned off` (the admin turned it off; nobody is signed out) | Do not retry the socket. One refresh tells which: `invalid_grant` is a sign-out, back to sign-in; a 404 means device sign-in is off, which discovery confirms |
| 1012 | Broker credentials changed: a broker login, logout or the daily 03:00 logout | Reconnect and authenticate, as an API-key client does |

A sign-out on **Connected devices**, or the admin turning device sign-in off,
reaches the proxy at once over the internal message bus and closes the device's
connections with 4403, normally within a second and within 15 seconds at worst.
API-key connections are never closed by any of this.

**After the daily 03:00 logout** a device connection behaves like an API-key
one: closed with 1012, then on reconnect authenticated to OpenAlgo but answered
`BROKER_ERROR` "No broker configuration found for user" while the broker is
logged out. The connection stays open and signed in; after the broker login it
is closed with 1012 again, and a reconnect streams.

**Back to**: [Device Sign-in API](README.md)
