# 06 - WebSocket Architecture

## Two Real-Time Channels

OpenAlgo uses two different real-time mechanisms:

| Channel | Purpose | Client |
|---|---|---|
| Socket.IO | Order lifecycle, analyzer refresh, sandbox engine events, UI notifications | React app |
| WebSocket proxy on port 8765 | Normalized broker market data | SDKs, React market-data manager, risk monitor, the OpenAlgo mobile and TV apps |

They are not interchangeable. Socket.IO events originate from the in-process EventBus; market-data messages originate from broker adapters and the ZMQ bus.

## Market-Data Topology

<figure><img src="../../.gitbook/assets/diagram-websocket-zmq-topology.png" alt="ZMQ fan-in: broker adapters and the Flask SharedZmqPublisher (cache invalidation, order updates and DEVICE_REVOKE device sign-out messages) connect to tcp 5555 where the WebSocket proxy SUB binds under either production worker, then route through the subscription index to clients on port 8765, which sign in with an API key or a signed-in device's token, including the mobile and TV apps"><figcaption></figcaption></figure>

The SUB side binds and publisher sockets connect. This permits multiple broker/worker publishers to fan into one proxy under either Gunicorn worker. Every publisher, including cache invalidation, order updates and device sign-out messages (`DEVICE_REVOKE`) in the web process, connects to that fixed endpoint. Publishers must not bind or scan for another port: a bind race can acknowledge subscriptions while dropping ticks in production.

## Proxy Lifecycle

`websocket_proxy/app_integration.py` chooses the execution model:

- Under Gunicorn with eventlet or gthread, start the asyncio WebSocket proxy as a child process.
- Under direct development startup, run it in a real OS thread.
- Docker or standalone-proxy modes can suppress embedded startup.

The server listens on `WEBSOCKET_HOST`/`WEBSOCKET_PORT` (default port 8765), uses explicit `WS_MAX_QUEUE`, `WS_PING_INTERVAL`, and `WS_PING_TIMEOUT`, and closes clients, adapters, ZMQ sockets, and the server socket during shutdown.

## Protocol

Clients send JSON action envelopes. Supported actions are:

| Action | Purpose |
|---|---|
| `authenticate` (alias `auth`) | Verify `api_key` or `apikey`, or a signed-in device's `access_token`, and resolve broker |
| `subscribe` | Subscribe one `symbol` or a `symbols` array |
| `unsubscribe` | Remove selected subscriptions |
| `unsubscribe_all` | Remove all subscriptions for the client |
| `subscribe_orders` | Account-scoped order-update stream, no symbol or mode |
| `unsubscribe_orders` | Stop the order-update stream |
| `get_broker_info` | Return active broker/capability information |
| `get_supported_brokers` | Return proxy-supported brokers |
| `ping` | Protocol keepalive/diagnostic |

`server.py` reads the action from either `action` or `type`, so both spellings work for the same envelope.

Authentication must complete within the configured grace period (15 seconds by default); otherwise the socket is closed with 4401 `auth timeout`. Subscription modes accept `LTP`, `Quote`, or `Depth`, with integer modes 1, 2, and 3 normalized to those values. Responses report per-symbol success or failure.

## Signed-In Devices

The OpenAlgo mobile and TV apps authenticate with `{"action": "authenticate", "access_token": "<access_token>"}`, the token they send to `/api/v1` (`websocket_proxy/device_auth.py`). A message that carries `api_key` or `apikey` takes the API-key path whatever else it carries, so API-key clients see no change.

- **How the socket signed in.** Every signed-in socket records `auth_kind` (`api_key` or `device`) beside `user_mapping`; a device socket also records `device_sockets` (grant id, user, scopes, token expiry). They are recorded before any broker step and removed in `cleanup_client`. A signed-in socket with no known `auth_kind` is refused every action.
- **Permissions per action** are checked once at the dispatch point on the derived action (`action`, else `type`), against the table below. Anything else is refused for device sockets with `NOT_PERMITTED`. A socket cannot switch between the API key and a token.
- **Renewal.** Before `expires_at`, the app sends `authenticate` again with a new token of the same device; expiry and scopes change, the adapter and subscriptions stay, and subscriptions a narrower token no longer allows are dropped and reported.
- **Revocation.** A sign-out in the web process publishes `DEVICE_REVOKE` through `SharedZmqPublisher`, handled before market-data parsing; a 15 s sweep is the fallback, reading the revocation state of every connected grant and, while device sockets are open, the admin switch.

| Action | A device needs |
|---|---|
| `authenticate`, `ping`, `get_broker_info`, `get_supported_brokers` | Any valid device token |
| `subscribe`, `unsubscribe`, `unsubscribe_all` | `read:market` |
| `subscribe_orders`, `unsubscribe_orders` | `read:account` |

| Close code | Reason |
|---|---|
| 4401 | `sign-in expired` (more than 30 s past expiry), `sign-in failed` (three refused tokens), or `auth timeout` (any client) |
| 4403 | `device signed out`, or `device sign-in turned off` on Admin, Device sign-in (nobody is signed out) |
| 1012 | Broker credentials changed, for every socket, including the daily 03:00 logout |

The proxy reads the public halves of the trusted signing keys from the keys directory, and every device `authenticate` reads the admin switch from the database, so a change on Admin, Device sign-in needs no proxy restart. See [56 Device Sign-in and Chart Sync](56-device-sign-in-and-chart-sync.md).

## Subscription And Adapter Model

The proxy indexes subscribers by normalized symbol, exchange, and mode, and constructs broker adapters through `websocket_proxy/broker_factory.py`. Connection pooling limits are controlled by environment settings, with defaults of 1000 symbols per broker connection and three connections.

Public market data is fanned out to matching clients by symbol, exchange and mode. Order updates are a separate, account-scoped channel: a client must explicitly send `subscribe_orders`, and the stream is never fanned out as part of a market-data subscription. Order-update ingestion itself is governed by `ORDER_UPDATES_ENABLED` (default `TRUE`), with `ORDER_POLL_INTERVAL` (default 5 seconds) used for brokers that have no push mechanism. Position and margin topics are not published on the proxy at all.

## Shared Broker Feed

All app sessions share one installation-level broker feed. Re-authenticating another browser with unchanged broker and feed tokens does not publish teardown invalidation. A material token/broker/revoke change still invalidates caches and feed state.

## Frontend Use

`frontend/src/lib/MarketDataManager.ts` centralizes client subscriptions. Hooks acquire and release subscriptions rather than opening independent connections per component. Page visibility and stale-tick fallbacks limit unnecessary traffic. The scalping server risk monitor uses `services/websocket_client.py` so stop evaluation survives browser navigation.

## Key Files

| File | Purpose |
|---|---|
| `websocket_proxy/server.py` | Protocol, auth, subscription index, delivery |
| `websocket_proxy/device_auth.py` | Device tokens on the socket, action permissions, sweep reads |
| `websocket_proxy/app_integration.py` | Thread/process startup choice |
| `websocket_proxy/broker_factory.py` | Adapter creation |
| `websocket_proxy/connection_manager.py` | Pooling and connection state |
| `services/websocket_service.py` | ZMQ publisher used by broker data paths |
| `services/websocket_client.py` | Internal proxy client |
| `frontend/src/lib/MarketDataManager.ts` | Browser subscription manager |

See the [WebSocket API](../../api-documentation/v1/websockets.md) for client messages, and [WebSocket for Signed-in Devices](../../api-documentation/v1/device-sign-in-api/websocket.md) for the device protocol.
