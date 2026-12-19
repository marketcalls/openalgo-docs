# Install with Docker

From version 1.0.14, OpenAlgo Desktop's server build is also published as a
Docker image for x64 and ARM64 servers:
`ghcr.io/marketcalls/openalgo-server`. It is the same app as the
[native install](install-on-your-own-server.md), with the same addresses,
sign-in rules and `openalgo-ctl` commands; only the packaging differs. Use it
if you prefer containers, or on an Ubuntu or Debian release the native
package does not support.

## What you need

The same as for the [native install](install-on-your-own-server.md#what-you-need):
an Ubuntu or Debian server (Ubuntu 22.04 or 24.04 and Debian 12 or 13 are
tested; other releases of the two continue with a warning), a domain whose
DNS points at it, and ports 22, 80 and 443 open at your cloud provider.
Docker itself is installed for you if it is missing.

## Install

Over SSH on the server:

```bash
wget https://raw.githubusercontent.com/marketcalls/openalgo-desktop/master/server/install/install-docker.sh
chmod +x install-docker.sh
sudo ./install-docker.sh
```

It asks for your domain, whether to switch the server to IST, whether to turn
on fail2ban for SSH, and your OpenAlgo login, then:

1. Installs a pinned copy of `cosign`, the tool that checks the image's signature, checked by its own SHA-256.
2. Installs Docker (from get.docker.com) if it is missing, and nginx, certbot and the firewall on the server.
3. Pulls the image of the latest release and uses it only if cosign confirms that OpenAlgo's release workflow signed it. The image is then pinned by its digest, so it cannot change under you.
4. Writes the instance's `docker-compose.yaml` in `/opt/openalgo-server/<instance>/`. The instance is named after its domain with dashes for dots: `algo-example-com` for `algo.example.com`.
5. Creates your login with the container stopped, gets a Let's Encrypt certificate, writes the nginx site, lets in only SSH, HTTP and HTTPS, starts the container and waits until Docker reports it healthy.

It ends with the same addresses as the native install:
`https://algo.example.com` for the app and the API,
`wss://algo.example.com/ws` for the feed, and
`https://algo.example.com/<broker>/callback` for your broker. Continue with
[First sign-in](install-on-your-own-server.md#first-sign-in).

**For a second trader** on the same server, run `install-docker.sh` again
with their domain. Each gets its own container, ports, Docker network,
certificate and login.

**Options:** `--domain`, `--email` (the Let's Encrypt address, asked when
not given), `--version` and `--yes` as for the native installer; `--image <ref>` to use an image already on the server;
`--skip-verify` to skip the signature check (it warns, and the install log
records it: only for an image you built yourself).

## Managing it

The same commands as the native install, with the instance's name:

| Command | What it does |
| --- | --- |
| `sudo openalgo-ctl list` | Every instance, native and Docker |
| `sudo openalgo-ctl status algo-example-com` | Container state and health, locked or signed in |
| `sudo openalgo-ctl logs algo-example-com` | The container's log |
| `sudo openalgo-ctl restart algo-example-com` | Restart; sign in again afterwards |
| `sudo openalgo-ctl backup algo-example-com` | Copy the data to `/var/backups/openalgo/algo-example-com/` |
| `sudo openalgo-ctl setup` / `reset` | Create the login, or start fresh after a forgotten password |

`update.sh` and `change-domain.sh` work as described for the
[native install](install-on-your-own-server.md#updating); `update.sh` pulls
and verifies the new image, backs up the data and rolls back an instance that
does not come up. After a domain change a Docker instance keeps its first
name.

**Your own changes** (more memory, for example) go in
`docker-compose.override.yaml` beside the instance's `docker-compose.yaml`;
the installers rewrite the main file:

```yaml
services:
  openalgo-server:
    mem_limit: 4g
```

Then `sudo openalgo-ctl restart <instance>`.

## The container's security defaults

| Default | Why |
| --- | --- |
| A distroless image: no shell, no package manager | Nothing in the container to run an attacker's commands with |
| Runs as user 1000, never root, with no Linux capabilities and `no-new-privileges` | A fault in the app cannot take over the container or the host |
| Read-only file system; only the data volume and a small `/tmp` are writable | Nothing can be planted in the image's files |
| Ports published on `127.0.0.1` only | Only nginx on the host reaches the app; Docker's own firewall rules cannot open ports 5000 and 8765 to the internet |
| Limits: 512 processes, 2 GB of memory, 2 CPUs, 65536 open files, logs rotated at 5 x 10 MB | One runaway cannot exhaust the server or fill its disk |
| A healthcheck built into the app (`openalgo-server status --health`), healthy while it waits for your sign-in | No `curl` in the image |
| No `.env`, no secrets in the image or its environment | Settings live in the app's database on the data volume; keys stay encrypted with your password |
| Signed image, with an SBOM and build provenance, verified before use | A tampered image is refused |

## Checking the image yourself

The installers check every image's signature for you. To check one by hand
with [cosign](https://github.com/sigstore/cosign):

```bash
cosign verify \
  --certificate-identity-regexp '^https://github\.com/marketcalls/openalgo-desktop/\.github/workflows/server\.yml@refs/heads/master$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  ghcr.io/marketcalls/openalgo-server:1.0.14
```

A good signature prints the verified claims; anything else is an error. The
release notes list each image's digest.

| Tag | What |
| --- | --- |
| `1.0.14` | A release |
| `1.0` | The newest 1.0.x release |
| `latest` | The newest release |
| `edge` | The newest build of the main branch, for testing only |

When a check fails, the installer and `update.sh` change nothing and say
why: see [Troubleshooting and FAQ](troubleshooting-and-faq.md#on-your-own-server).

## Without the installer

On another distribution, or to try it with Docker Desktop on your own
computer, the reference
[docker-compose.yaml](https://github.com/marketcalls/openalgo-desktop/blob/master/docker-compose.yaml)
runs as it is. Settings and the login are made with the container stopped:

```bash
wget https://raw.githubusercontent.com/marketcalls/openalgo-desktop/master/docker-compose.yaml
docker compose run --rm openalgo-server config --data /data set host_server https://algo.example.com
docker compose run --rm openalgo-server config --data /data set websocket_url wss://algo.example.com/ws
docker compose run --rm openalgo-server setup --data /data
docker compose up -d
```

The app is then on `127.0.0.1:5000` and the feed on `127.0.0.1:8765`, without
HTTPS: put your own reverse proxy with a certificate in front. For daily
trading on your own Windows or Mac computer, the desktop app is simpler.

### What your own reverse proxy must do

OpenAlgo reads a visitor's address from one header, and only on a
connection from the address the compose file gives as `--trusted-proxy`:
the compose network's gateway, `172.30.0.1`, because Docker's published
ports reach the container from there. From any other address the headers
are ignored. So the proxy must:

* **Overwrite the header, never append to it.** By default OpenAlgo reads
  `X-Real-IP` (`--client-ip-header x-real-ip`): set it to the address that
  connected to the proxy, as nginx's `proxy_set_header X-Real-IP
  $remote_addr;` does. With `--client-ip-header x-forwarded-for` in the
  compose file's command, OpenAlgo reads the last `X-Forwarded-For` entry,
  the one your proxy added. A proxy that passes on what the visitor sent
  lets anyone choose the address their limits and bans count against.
* **Be the only way to the app.** Keep the published ports on `127.0.0.1`
  as the compose file does. Every program on the server that connects to
  `127.0.0.1:5000` reaches the container from the gateway, so it counts as
  the proxy; that is safe only because nothing outside the server can.
* **Pass `Host` and `X-Forwarded-Proto: https`**: OpenAlgo answers only
  its own domain, and marks the session cookie `Secure` and sends HSTS only
  over https.

Behind Cloudflare's proxy (orange cloud), set the record to **DNS only**
for 1.0.14: the proxy would see only Cloudflare's addresses.

## Removing it

In `/opt/openalgo-server/<instance>`, `sudo docker compose down` removes the
container and keeps the data volume; `sudo docker compose down -v` deletes the
data too.
