# Install with Docker

From version 1.0.14, OpenAlgo Desktop's server build is also published as a
Docker image for x64 and ARM64 servers:
`ghcr.io/marketcalls/openalgo-server`. It is the same app as the
[native install](install-on-your-own-server.md), with the same addresses,
sign-in rules and `openalgo-ctl` commands; only the packaging differs. Use it
if you prefer containers, or on an Ubuntu or Debian release older than the
native package supports.

## What you need

The same as for the [native install](install-on-your-own-server.md#what-you-need):
an Ubuntu 22.04 or newer or Debian 12 or newer server (tested on Ubuntu 22.04
and 24.04 and Debian 12 and 13; an older release of the two continues with a
warning), a domain whose
DNS points at it, and ports 22, 80 and 443 open at your cloud provider.
Docker itself is installed for you if it is
missing. If your domain is on Cloudflare, read
[If your domain is on Cloudflare](install-on-your-own-server.md#if-your-domain-is-on-cloudflare)
first: it applies to Docker installs unchanged, since nginx runs on the
server itself. Not sure which install to use? See
[The package or Docker?](install-on-your-own-server.md#the-package-or-docker)

## Install

Over SSH on the server:

```bash
wget https://raw.githubusercontent.com/marketcalls/openalgo-desktop/master/server/install/install-docker.sh
chmod +x install-docker.sh
sudo ./install-docker.sh
```

It asks for your domain, the Let's Encrypt address, whether to switch the
server to IST and whether to turn on fail2ban for SSH, all up front, as the
[native installer](install-on-your-own-server.md#install) does, and takes
the same `--admin-*` options for an unattended install. Then it:

1. Installs nginx, certbot and the firewall on the server, and a pinned copy of `cosign`, the tool that checks signatures, itself checked by its SHA-256.
2. Installs Docker from Docker's own apt repository if it is missing, checking Docker's signing key against its published fingerprint; a key that does not match stops the install.
3. Pulls the image of the latest release and uses it only if cosign confirms that OpenAlgo's release workflow signed it, and only if the image's version label is the version its tag names, so a tag moved to another build is caught. The image is then pinned by its digest, so it cannot change under you. The nginx files and the compose file come from the release's signed package, checked the same way.
4. Writes the instance's proxy secret, the key nginx proves itself to OpenAlgo with: `/etc/openalgo/proxy/<instance>.secret` for nginx, readable by root only, and a copy for the container, `proxy-secret` beside the compose file, read-only (mode 0400) and owned by the container's user 1000.
5. Writes the instance's `docker-compose.yaml` in `/opt/openalgo-server/<instance>/`, with the next free ports (5000 and 8765 for the first instance, published on `127.0.0.1` only) and its own Docker network (`172.30.0.0/24` for the first, `172.30.1.0/24` for the second, and so on). The instance is named after its domain with dashes for dots: `algo-example-com` for `algo.example.com`.
6. Lets in only SSH, HTTP and HTTPS, gets a Let's Encrypt certificate, writes the nginx site and hardens the server as the native installer does (daily security updates, kernel network settings, a size limit on the system journal). Then it starts the container and waits until Docker reports it healthy.

It ends with the same addresses as the native install:
`https://algo.example.com` for the app and the API,
`wss://algo.example.com/ws` for the feed, and
`https://algo.example.com/<broker>/callback` for your broker. Open
`https://algo.example.com/setup` at once and create your account, as on
OpenAlgo web: until you do, whoever opens the site first can. With `--setup-link` the site takes
the form only with a one-time setup link, printed at the end (a new one:
`sudo openalgo-ctl setup-link <instance>`); see
[Create your account](install-on-your-own-server.md#create-your-account).
Continue with [First sign-in](install-on-your-own-server.md#first-sign-in).

**For a second trader** on the same server, run `install-docker.sh` again
with their domain. Each gets its own container, ports, Docker network,
proxy secret, certificate and account (and setup link, with `--setup-link`). `openalgo-ctl` is installed as
`/usr/local/bin/openalgo-ctl` when the native package is not on the server.

**Options:** `--domain`, `--email` (the Let's Encrypt address, asked when
not given), `--version`, `--yes` and `--no-tls` (tests only) as for the
native installer, and:

| Option | What it does |
| --- | --- |
| `--image <ref>` | Use this image, already on the server, instead of pulling one. It must have been pulled from `ghcr.io/marketcalls/openalgo-server`, so its signature can be checked |
| `--skip-verify` | Do not check the signatures of the image and of the package its nginx and compose files come from. The only way past the check: it prints a warning and the install log records it. Only for an image you built or checked yourself |

## Managing it

The same commands as the native install, with the instance's name:

| Command | What it does |
| --- | --- |
| `sudo openalgo-ctl list` | Every instance, native and Docker |
| `sudo openalgo-ctl status algo-example-com` | Container state and health, locked or signed in |
| `sudo openalgo-ctl logs algo-example-com` | The container's log |
| `sudo openalgo-ctl restart algo-example-com` | Restart; sign in again afterwards |
| `sudo openalgo-ctl backup algo-example-com` | Copy the data to `/var/backups/openalgo/algo-example-com/`; the newest five are kept |
| `sudo openalgo-ctl setup-link algo-example-com` | Lock the setup form behind a one-time link and print it (a new one replaces the last), while there is no account |
| `sudo openalgo-ctl cloudflare on algo-example-com` | For a domain behind Cloudflare's proxy, from 1.0.15: limits and bans count your visitors, not Cloudflare. `cloudflare off` when the domain no longer goes through the proxy ([more](install-on-your-own-server.md#if-your-domain-is-on-cloudflare)) |
| `sudo openalgo-ctl setup` / `two-factor off` / `reset` | Create the account on the terminal, turn two-factor sign-in off for a lost phone (after the account's password), or start fresh after a forgotten password; with the container stopped |

`update.sh` and `change-domain.sh` work as described for the
[native install](install-on-your-own-server.md#updating). For a Docker
instance `update.sh` pulls the new image by digest, uses it only if its
signature and version label check out, copies the data first, deletes that
copy once the instance is up (or rolled back), and rolls back an instance
that does not come up; each Docker instance moves on its own. From 1.0.15 it
also brings `openalgo-ctl` and the nginx files to the new version, and removes
the images of earlier releases, which would otherwise fill the disk: it keeps
each instance's image, the one it ran before, and any image you built or tagged
yourself. Download `update.sh` again for each update, with `wget -O update.sh`
as that page shows. After a domain change a Docker instance keeps its first
name.

**Your own changes** (more memory, for example) go in
`docker-compose.override.yaml` beside the instance's `docker-compose.yaml`;
the installer and `update.sh` rewrite the main file:

```yaml
services:
  openalgo-server:
    mem_limit: 4g
```

Then `sudo openalgo-ctl restart <instance>`. Never add `privileged`, the
Docker socket, or `seccomp` or `apparmor` set to `unconfined`.

## The container's security defaults

| Default | Why |
| --- | --- |
| A distroless image: no shell, no package manager | Nothing in the container to run an attacker's commands with |
| Runs as user 1000, never root, with no Linux capabilities and `no-new-privileges` | A fault in the app cannot take over the container or the host |
| Read-only file system; only the data volume and a small `/tmp` are writable | Nothing can be planted in the image's files |
| Ports published on `127.0.0.1` only | Only nginx on the host reaches the app; Docker's own firewall rules cannot open ports 5000 and 8765 to the internet |
| nginx proves itself with the instance's proxy secret, handed to the container as a read-only Docker secret; the app refuses to start without it | A program on the server that reaches the container directly is one anonymous caller, never treated as you, and cannot choose the address its limits count against |
| Limits: 512 processes, 2 GB of memory, 2 CPUs, 65536 open files, logs rotated at 5 x 10 MB; at most five OpenScript runs at once | One runaway cannot exhaust the server or fill its disk |
| A healthcheck built into the app (`openalgo-server status --health`), healthy while it waits for your sign-in | No `curl` in the image |
| No `.env`, no secrets in the image or its environment | Settings live in the app's database on the data volume; keys stay encrypted with your password |
| Signed image, with an SBOM and build provenance, verified before use, its version label checked against its tag | A tampered or relabelled image is refused |

## Checking the image yourself

The installers check every image's signature for you. To check one by hand
with [cosign](https://github.com/sigstore/cosign):

```bash
cosign verify \
  --certificate-identity-regexp '^https://github\.com/marketcalls/openalgo-desktop/\.github/workflows/server\.yml@refs/heads/master$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  ghcr.io/marketcalls/openalgo-server:1.0.15
```

A good signature prints the verified claims; anything else is an error. The
release notes list each image's digest. The `.deb` the nginx and compose
files come from is checked as in
[Checking a package's signature yourself](install-on-your-own-server.md#checking-a-packages-signature-yourself).

| Tag | What |
| --- | --- |
| `1.0.15` | A release |
| `1.0` | The newest 1.0.x release; moves when a release is published |
| `latest` | The newest release; moves when a release is published |
| `edge` | The newest build of the main branch, for testing only |

When a check fails, the installer and `update.sh` change nothing and say
why: see [Troubleshooting and FAQ](troubleshooting-and-faq.md#on-your-own-server).
`--skip-verify` is the only way past it; use it only for an image you built
yourself (`docker build -t openalgo-server .` in the repository, then
`install-docker.sh --image openalgo-server --skip-verify`).

## Without the installer

On another distribution, or to try it with Docker Desktop on your own
computer, the reference
[docker-compose.yaml](https://github.com/marketcalls/openalgo-desktop/blob/master/docker-compose.yaml)
runs as it is. It needs the proxy's secret beside the compose file first
(the app refuses to start without it). Settings and the login are made with
the container stopped:

```bash
wget https://raw.githubusercontent.com/marketcalls/openalgo-desktop/master/docker-compose.yaml
openssl rand -hex 32 > proxy-secret
sudo chown 1000:1000 proxy-secret && sudo chmod 0400 proxy-secret
docker compose run --rm openalgo-server config --data /data set host_server https://algo.example.com
docker compose run --rm openalgo-server config --data /data set websocket_url wss://algo.example.com/ws
docker compose run --rm openalgo-server setup --data /data
docker compose up -d
```

Run `setup` in a terminal: it asks for the user name, email and password
and whether to turn on two-factor sign-in, and refuses when its input or
output is not a terminal, so an authenticator's key never goes to a pipe or
a file. The app is then on
`127.0.0.1:5000` and the feed on `127.0.0.1:8765`, without HTTPS: put your
own reverse proxy with a certificate in front (the installers' nginx site,
`server/nginx/openalgo.conf.template` in the repository, is a model). For
daily trading on your own Windows or Mac computer, the desktop app is
simpler.

### What your own reverse proxy must do

OpenAlgo reads a visitor's address from one header, and only on a
connection from the address given as `--trusted-proxy` (the compose file
gives the compose network's gateway, `172.30.0.1`, because Docker's
published ports reach the container from there; the native service gives
`127.0.0.1`) **that also carries the instance's proxy secret**. Any other
request, from any address, is one anonymous remote caller: its headers are
ignored, and it is never treated as the server's own trader. So the proxy
must:

* **Send the secret.** Set `X-OpenAlgo-Proxy-Secret` to the value of the
  secret file on every request, so a visitor's own copy is replaced (in
  Docker, the `proxy-secret` file beside the compose file; natively,
  `/etc/openalgo/proxy/<instance>.secret`). The installers' nginx site does
  this with the line in `/etc/openalgo/proxy/<instance>.nginx`. Keep the
  secret readable by root only (and, in Docker, by the container's user
  1000): anyone who has it can name any visitor address.
* **Overwrite the header, never append to it.** By default OpenAlgo reads
  `X-Real-IP` (`--client-ip-header x-real-ip`): set it to the address that
  connected to the proxy, as nginx's `proxy_set_header X-Real-IP
  $remote_addr;` does. With `--client-ip-header x-forwarded-for` in the
  compose file's command, OpenAlgo reads the last `X-Forwarded-For` entry,
  the one your proxy added. A proxy that passes on what the visitor sent
  lets anyone choose the address their limits and bans count against.
* **Be the only way to the app.** Keep the published ports on `127.0.0.1`
  as the compose file does, and closed in the firewall. A program on the
  server that connects to the app's port directly is not the proxy without
  the secret.
* **Pass `Host` and `X-Forwarded-Proto: https`**: OpenAlgo answers only
  its own domain, and marks the session cookie `Secure` and sends HSTS only
  over https.

Behind Cloudflare's proxy (orange cloud), your proxy must take the visitor's
address from `CF-Connecting-IP` for Cloudflare's
[published addresses](https://www.cloudflare.com/ips/) only, or every visitor
counts as one of Cloudflare's addresses. Do that only while the record is
**Proxied**: with **DNS only**, anyone with a Cloudflare account could name any
visitor address. On the installers' own nginx site,
`sudo openalgo-ctl cloudflare on` does this for you
([If your domain is on Cloudflare](install-on-your-own-server.md#if-your-domain-is-on-cloudflare)).

## Removing it

In `/opt/openalgo-server/<instance>`, `sudo docker compose down` removes the
container and keeps the data volume; `sudo docker compose down -v` deletes the
data too.
