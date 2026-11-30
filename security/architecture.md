# Security Architecture

OpenAlgo is a self-hosted trading application. Its controls protect the application boundary, but operators remain responsible for host security, TLS, proxy configuration, secret handling, backups, and broker-account controls.

### Authentication and Sessions

* Application passwords are Argon2-hashed with the installation pepper.
* TOTP can be required independently for login, Remote MCP write authorization, and password reset.
* Application sessions use HTTP-only, SameSite cookies; the Secure attribute is enabled for HTTPS deployments.
* A user can have at most five active application sessions.
* Session-status polling refreshes `last_seen` no more than once every 30 seconds.
* Broker-session expiry preserves a valid application session and redirects the user to reconnect the broker.
* Password changes revoke active browser sessions and sign out every phone and TV app signed in with device sign-in.

The application session and the installation-wide active broker session are distinct.

### API Keys and Broker Tokens

OpenAlgo generates one current 64-character hexadecimal API key per user. The database stores an Argon2 hash for verification and an encrypted copy for authenticated retrieval. Regenerating the key invalidates the previous value immediately.

Broker authentication/feed tokens and broker keys saved through **Broker Configuration** are encrypted before database storage. A configured `.env` broker still takes precedence for its own keys, and those file values are not database-encrypted secrets; protect `.env` with host permissions and exclude it from source control and support bundles. Back up the original installation secrets with the database.

Broker login begins with a CSRF-protected server request and a single-use pending login. The return must match that started login, using the browser marker or broker-returned state as required. A failed new login leaves the existing broker session in place; a completed switch ends the old broker session. See [Broker Configuration](../connect-brokers/broker-configuration.md).

Most `/api/v1` routes require `apikey` in the JSON body. The REST namespace is exempt from browser CSRF because it uses API-key authentication (or a signed-in device's Bearer token, below), while session-authenticated state-changing routes retain CSRF protection unless explicitly exempted for a documented callback or webhook.

### Signed-in Devices

From OpenAlgo 2.0.3.7 the OpenAlgo mobile and TV apps can sign in with a short code instead of the API key ([Device Sign-in](../new-features/device-sign-in/README.md)). It is off until an admin turns it on in **Admin**, **Device sign-in**.

* The trader approves each device on `/device`, signed in, with a password check within the last 10 minutes. A request from a different network than the approving browser must be confirmed by typing the code shown on the device, and Trading is never pre-ticked.
* The device holds a 15-minute RS256 access token and a refresh token that rotates on every use; a reused refresh token signs the device out. Codes and refresh tokens are stored only as HMAC digests keyed from `API_KEY_PEPPER`, so a database-only writer cannot plant one.
* Every `/api/v1` endpoint is mapped to a permission (market data, account, trading) or refused to devices, and anything unmapped is refused. The server puts the account's API key into a verified request itself, so the device never sees the key and the key is never logged.
* A request that carries an API key never takes the device path, so API-key clients are unaffected.
* **Connected devices** (`/devices`) lists every device and signs one or all out at once; a sign-out closes the device's WebSocket within a second. A password change or reset and a pepper rotation sign out every device; the daily 03:00 logout, API key regeneration and the Remote MCP kill switch do not.
* Device sign-in resolves the client's address with its own **Trusted proxies** and **Client IP header** settings on the Admin page, not with `TRUST_PROXY_HEADERS`, and treats any address it cannot be sure of as a different network.
* Device access tokens are signed with the same key pair as Remote MCP but carry their own issuer and audience, so neither surface accepts the other's tokens.

### Request Boundary and IP Controls

`SecurityMiddleware` checks the resolved client IP against bans stored in `logs.db` before Flask handles a request. Automatic banning is disabled by default. Current persisted defaults are:

| Setting | Default |
| --- | ---: |
| 404 threshold in 24 hours | 100 |
| 404 ban duration | 0 hours (permanent) |
| Invalid-key threshold in 24 hours | 100 |
| Invalid-key ban duration | 0 hours (permanent) |
| Repeat-offender limit | 2 bans |

The dashboard can change these values and enable automatic banning. Localhost addresses are excluded from automatic bans.

`TRUST_PROXY_HEADERS` is false by default. Enable it only when a controlled reverse proxy is the sole route to OpenAlgo; otherwise a direct client can spoof forwarded IP headers. The application does not implement a CIDR allowlist.

### Browser and Transport Controls

OpenAlgo configures CSRF, CORS, CSP, referrer, permissions, frame, and related response headers in the application. Public deployments should terminate TLS at a maintained reverse proxy and restrict direct access to Flask, WebSocket, and ZeroMQ ports.

Security cookies become HTTPS-only when the configured public URL uses HTTPS. A misconfigured HTTP deployment does not gain transport security merely because the application supports secure-cookie settings.

### Traffic and Audit Data

Traffic logging stores metadata: timestamp, client IP, method, path, status, duration, host, optional middleware error, and user ID when available. It does not store request bodies, response bodies, headers, user agents, or a processing timeline.

Order, analyzer, login, MCP, latency, health, and notification domains have their own event or persistence paths. No single traffic table is a complete audit trail of every application action.

### WebSocket and MCP Boundaries

The public market-data WebSocket requires an OpenAlgo API-key authentication message, or a signed-in device's access token, within the configured grace period. A device connection may run only the actions its permissions allow. Subscription capacity, queue size, ping interval, and timeout are bounded by configuration. The internal ZeroMQ endpoint is unauthenticated and must remain private.

Remote MCP is opt-in. Its OAuth implementation uses exact redirect-URI validation, S256-only PKCE, signed access tokens, refresh-token rotation, and token-family revocation when refresh-token reuse is detected. `.sample.env` keeps the transport off but has approval off and write scope enabled if only the master switch is changed; the Docker helper applies the stricter inverse. Write scope can require fresh TOTP.

### Data Stores

OpenAlgo uses five SQLite databases and one DuckDB store. Isolation limits unrelated lock contention and persistence scope; it is not database-wide encryption. Back up and protect all six stores together with `.env`, Fernet salt/key material, and the signing keys in `keys/`, which sign both Remote MCP and device access tokens.

### Operational Baseline

1. Use the supported installer and keep OpenAlgo, the OS, reverse proxy, and dependencies updated.
2. Enable TLS and TOTP before exposing a deployment publicly.
3. Keep `TRUST_PROXY_HEADERS` off unless the proxy boundary is enforced.
4. Protect `.env`, databases, keys, strategy files, and backups.
5. Review `/logs/security`, `/logs/traffic`, login activity, **Connected devices**, and broker activity after unexpected events.
6. Test automatic-ban thresholds before enabling permanent bans.
7. Retain direct access to the broker terminal and host console for incident response.
