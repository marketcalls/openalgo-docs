# Security Practices

This page is an operator checklist for the current implementation. It avoids fixed security ratings and source line numbers, which become stale as the code changes.

### Installation Secrets

Protect these values and files:

* `APP_KEY`, `API_KEY_PEPPER`, and `FERNET_SALT` in `.env`;
* broker API credentials and callback configuration in `.env`;
* `db/openalgo.db`, `db/logs.db`, `db/latency.db`, `db/health.db`, `db/sandbox.db`, and `db/historify.duckdb`;
* the signing keys in `keys/`, used by Remote MCP and by device sign-in;
* strategy environment variables, source files, and backups.

Official first-run and install paths replace sample placeholders with random values. Never restore placeholder secrets over an existing deployment. Do not rotate the pepper or Fernet material without following a migration procedure that accounts for hashes and ciphertext.

### Account Authentication

* Use a unique application password and enable login TOTP.
* The current TOTP implementation does not generate recovery codes. Preserve the setup secret securely before replacing an authenticator device.
* Review active sessions from the Security dashboard and change the password to revoke browser sessions after suspected compromise. A password change also signs out every phone and TV app signed in with device sign-in.
* Treat broker TOTP/PIN flows as separate credentials from OpenAlgo TOTP.

### REST API Keys

* OpenAlgo generates one current 64-character hexadecimal API key per user.
* Store it in a secret manager or environment variable, not in strategy source.
* Regeneration invalidates the old key immediately; update every client together.
* Most `/api/v1` schemas require `apikey` in the JSON body. Do not assume generic Bearer or header authentication: a Bearer header is accepted only from a phone or TV signed in with device sign-in, and only when no API key is present.
* The current key has no per-operation scopes. Possession authorizes the public REST surface subject to validation, mode, Action Center behavior, and rate limits. Prefer device sign-in over pasting the key into the OpenAlgo mobile or TV app. OpenAlgo Mobile (from 0.2.0) and OpenAlgo TV sign in only with device sign-in.
* Test order workflows in Analyzer Mode before using the same key with live mode.

### Public Deployment

* Terminate TLS at a maintained reverse proxy.
* Restrict direct access to Flask, port 8765 WebSocket, and port 5555 ZeroMQ.
* Keep `ZMQ_HOST` on loopback unless a deliberately protected multi-host topology is required.
* Configure the host firewall or cloud security group; OpenAlgo has no CIDR allowlist.
* Set `TRUST_PROXY_HEADERS=True` only when the reverse proxy is the sole path to the app.
* Keep debug mode disabled on any non-loopback deployment.
* Review CORS and CSP settings after adding an external frontend or integration.

### Device Sign-in

* Leave device sign-in off until you use the mobile or TV app; it is off on a new install and after an upgrade.
* Approve only a sign-in you started yourself, on a device in front of you. Never approve a code someone sent you, and press **Deny** when the approval page warns that the request came from a different network you do not recognise.
* Tick **Trading** only for a device that should place orders, or turn off **Allow devices to trade** to allow read-only devices only.
* Behind Docker, a tunnel or another reverse proxy, set **Trusted proxies** and **Client IP header** on **Admin**, **Device sign-in**, so the approval page can tell your network from the internet. See [Docker, Reverse Proxies and Tunnels](../new-features/device-sign-in/proxies-docker-and-tunnels.md).
* Review **Connected devices** from time to time and sign out anything you do not recognise.

### Rate Limits and IP Bans

Endpoint limits come from the deployment environment. `.sample.env` defaults include separate login, reset, general API, order, smart-order, webhook, strategy, and MCP limits.

Automatic IP banning is off by default. Before enabling it:

1. verify the proxy/IP boundary;
2. review legitimate 404 and invalid-key traffic;
3. choose temporary or permanent durations deliberately;
4. retain host-console access for recovery;
5. test manual unban and tracker clearing.

Rate limits and IP bans are complementary; neither replaces upstream denial-of-service controls.

### Traffic and Logs

Traffic logging captures metadata only. It excludes request/response bodies and headers, so it should not contain body-carried API keys. Other application logs can still contain broker error strings or operator-provided data; review logs before sharing them.

Set retention values according to operational and privacy needs, preserve evidence before cleanup, and keep `logs.db` access restricted. Traffic retention defaults to `TRAFFIC_LOG_RETENTION_DAYS=30` in `.sample.env`.

### Remote MCP

* Leave `MCP_HTTP_ENABLED` off unless hosted clients are required.
* Keep client approval on and `MCP_OAUTH_WRITE_SCOPE_ENABLED` off initially.
* Enable MCP TOTP before granting `write:orders`.
* Verify requested redirect URI and scopes on every approval.
* Use the kill switch after suspected token exposure; refresh-token reuse revokes the entire token family.
* Keep MCP signing keys and audit logs in the backup and incident-response plan.

### Updates and Backups

Use `bash install/update.sh` for the supported native update path. Back up all six stores, `.env`, signing keys, and strategy files before upgrading. The current updater omits `health.db` from its automatic database loop, so copy it separately when retaining health history matters.

After an update:

1. review migration output and service logs;
2. verify `/auth/app-info`;
3. sign in and reconnect the broker;
4. test a read-only REST call and WebSocket authentication;
5. test Analyzer Mode before live order execution.

### Incident Response

When credentials or the host may be compromised:

1. stop automated strategies and retain broker-terminal access;
2. isolate public access at the proxy or firewall;
3. regenerate the OpenAlgo API key;
4. revoke application sessions and MCP tokens, and sign out every device on **Connected devices** (regenerating the API key does not sign devices out); if a device's sign-in may have been stolen, use **Sign out all devices** with **Also replace the signing key**, which also ends every Remote MCP access token at once;
5. revoke or rotate broker credentials through the broker;
6. preserve and inspect application, proxy, OS, and broker logs;
7. rebuild or restore from a known-good revision and matching backups when host integrity is uncertain.
