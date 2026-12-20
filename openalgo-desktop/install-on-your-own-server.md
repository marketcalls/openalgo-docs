# Install on Your Own Server

From version 1.0.14, OpenAlgo Desktop also runs on your own Linux server as
`openalgo-server`: the same app, the same screens, API and market data feed,
built without a window. You open it in a browser on your own domain over
HTTPS, it keeps trading with your computer switched off, and TradingView,
Chartink and GoCharting alerts reach it directly, with no tunnel.

It is still one trader per installation (called an **instance**), with one
broker logged in at a time. One server can hold several instances, one per
trader, each with its own domain, login and data.

This page installs the `.deb` package with the installer scripts. To run the
Docker image instead, see [Install with Docker](install-with-docker.md).

## What you need

| | |
| --- | --- |
| Server | Ubuntu 22.04 or 24.04, or Debian 12 or 13, on x64 (amd64) or ARM64, with an SSH login that can use `sudo` |
| Memory | Servers under 2 GB get a 3 GB swap file from the installer |
| Domain | A domain or subdomain for OpenAlgo, for example `algo.example.com`, whose DNS points at the server **before** you install |
| Ports | 22, 80 and 443 open in your cloud provider's firewall (often called a security group). The installer sets up the server's own firewall |
| Nothing else on ports 80 and 443 | If another web server or a hosting panel holds them, the installer stops and names it |

### Point your domain at the server

At your DNS provider, add an `A` record from `algo.example.com` to the
server's public IPv4 address (and an `AAAA` record to its IPv6 address, if it
has one). Check it from your own computer with `nslookup algo.example.com`;
it must answer with the server's address. Let's Encrypt checks this when the
installer asks for the certificate.

**On Cloudflare**, set the record to **DNS only** (grey cloud) unless you
want Cloudflare in front. Behind Cloudflare's proxy (orange cloud) every
visitor reaches your server from a Cloudflare address, and OpenAlgo counts
request limits and sign-in attempts per address, so visitors would share
them: the installed nginx site does not read the visitor's address from
Cloudflare's headers. If you use the proxy, add the small nginx file the
[user guide](https://github.com/marketcalls/openalgo-desktop/blob/master/docs/user/own-server.md#dns-and-cloudflare)
gives, which takes the visitor's address from Cloudflare's own addresses
only, set **SSL/TLS** to **Full (strict)** (never **Flexible**, which loops
with "too many redirects") and leave **Always Use HTTPS** off, so that
certificate renewals still reach the server.

## Install

Over SSH on the server:

```bash
wget https://raw.githubusercontent.com/marketcalls/openalgo-desktop/master/server/install/install.sh
chmod +x install.sh
sudo ./install.sh
```

It asks:

1. **Your domain**, for example `algo.example.com`.
2. **An email address for Let's Encrypt**, the contact of the server's Let's
   Encrypt account. Press Enter for `admin@` your domain. It is not asked
   again once the server has a Let's Encrypt account
   (`sudo certbot show_account` shows its address;
   `sudo certbot update_account --email <address>` changes it).
3. **Whether to switch the server to IST** (Asia/Kolkata), if it is not
   already. OpenAlgo keeps market times in IST whatever the server's time
   zone; IST only makes logs easier to read.
4. **Whether to turn on fail2ban** to block repeated failed SSH logins. The
   default is no.
5. **Your OpenAlgo login**: user name, email and password, typed on the
   server, then **two-factor sign-in**: scan the QR code drawn in the
   terminal with an authenticator app (Google Authenticator, Microsoft
   Authenticator, Authy or similar; the key is printed too, to type in by
   hand) and type the 6-digit code the app shows. Nothing is saved until
   that code is right. Keep your phone at hand when you install. The
   account and its authenticator cannot be set up from a browser, so
   nobody who finds your domain can claim a fresh server.

Then it installs nginx, certbot and the firewall, downloads the
`openalgo-server` package for your processor from the latest
[release](https://github.com/marketcalls/openalgo-desktop/releases/latest)
(checked against the release's checksums), creates the instance `main`, gets
a Let's Encrypt certificate, lets in only SSH, HTTP and HTTPS, and starts
OpenAlgo. It ends with your addresses:

```text
OpenAlgo for algo.example.com is running.
  Open:                  https://algo.example.com
  Broker redirect URL:   https://algo.example.com/<broker>/callback (for example https://algo.example.com/zerodha/callback)
  SDK and API base URL:  https://algo.example.com   feed: wss://algo.example.com/ws
  Manage it:             sudo openalgo-ctl status|logs|restart|backup|setup|reset main
After every restart of the server, sign in again: until then the API, webhooks and bots wait.
```

Running the installer again changes nothing that is already set up, and says
so. For unattended installs it takes `--domain`, `--email` (the Let's
Encrypt address; without it, `admin@` your domain), `--version`, `--yes`
and `--deb <file>`; see `sudo ./install.sh --help`. certbot renews the
certificate by itself; Let's Encrypt no longer emails expiry warnings
(since June 2025).

## First sign-in

1. In your broker's developer console, set the redirect URL to
   `https://algo.example.com/<broker>/callback` (for example
   `https://algo.example.com/zerodha/callback`). **Broker Configuration** in
   OpenAlgo shows the exact address.
2. Open `https://algo.example.com` and sign in with your login and the
   code your authenticator app shows. On a server the code is required at
   every sign-in.
3. Enter your broker keys on **Broker Configuration** and log in from
   **Select Broker**, as in [First Run and Broker Login](first-run-and-broker-login.md).

## Your addresses

| What | Address |
| --- | --- |
| Dashboard and REST API (`/api/v1`) | `https://algo.example.com` |
| Market data WebSocket | `wss://algo.example.com/ws` |
| Broker redirect URL | `https://algo.example.com/<broker>/callback` |
| AI clients (MCP), once **Remote MCP** is on under **Admin** | `https://algo.example.com/mcp` |

These are the same addresses as OpenAlgo web's server install, so tools set
up for a web server on this domain only need the new API key.

```python
from openalgo import api

client = api(
    api_key="your-api-key",
    host="https://algo.example.com",
    ws_url="wss://algo.example.com/ws",
)
print(client.funds())
```

Copy webhook addresses for TradingView, GoCharting, Chartink, strategies and
Flow from their pages in OpenAlgo; they start with
`https://algo.example.com`. No tunnel is needed.

## Sign in after every restart

Your broker keys and API key are encrypted with your password, and the server
never keeps the key that opens them on disk. So **after every restart (a
reboot, an update, a crash) OpenAlgo is locked until you sign in**. Until
then the API answers "Sign in to OpenAlgo to use the API", webhooks are
refused, and the bots and your broker session wait. When you sign in, your
broker session from today comes back.

OpenAlgo cannot send you a Telegram, Slack or Discord message while it is
locked, since their keys are locked too. It writes one line to its log
instead ("OpenAlgo server started and is waiting for you to sign in ... Sign
in at https://algo.example.com."), which `sudo openalgo-ctl logs` shows. If
you rely on TradingView alerts, check after any server restart that you
are signed in. `sudo openalgo-ctl status` says whether it is locked.

## Managing it: openalgo-ctl

| Command | What it does |
| --- | --- |
| `sudo openalgo-ctl list` | Every instance, its domain, ports and state |
| `sudo openalgo-ctl status` | Running or not, locked or signed in |
| `sudo openalgo-ctl logs` | The log (follows new lines; Ctrl+C to leave) |
| `sudo openalgo-ctl restart` | Restart; sign in again afterwards |
| `sudo openalgo-ctl backup` | Stop, copy the data folder to `/var/backups/openalgo/<instance>/<date>_<time>`, start again |
| `sudo openalgo-ctl setup` | Create the OpenAlgo login, if the installer did not |
| `sudo openalgo-ctl reset` | Start fresh after a forgotten password: account, settings and history stay; you set up a new authenticator on the spot, and broker keys and the API key are added again after you sign in |

Add the instance name (for example `main`) when the server has more than one.

## Several traders on one server

```bash
wget https://raw.githubusercontent.com/marketcalls/openalgo-desktop/master/server/install/install-multi.sh
chmod +x install-multi.sh
sudo ./install-multi.sh
```

It asks how many instances, then a short name and a domain for each, and
each trader's login. Or give them directly:

```bash
sudo ./install-multi.sh --site trader1=t1.example.com --site trader2=t2.example.com
```

Each instance has its own domain, certificate, login, data folder
(`/var/lib/openalgo/<name>`) and service (`openalgo@<name>`). Each trader
opens only their own domain. Run it again with a new `--site` to add a trader
later.

## Updating

OpenAlgo on a server does not update itself. Use `update.sh`, which updates
every instance on the server:

```bash
wget https://raw.githubusercontent.com/marketcalls/openalgo-desktop/master/server/install/update.sh
chmod +x update.sh
sudo ./update.sh
```

* It runs only between 00:30 and 08:00 IST, because an update restarts OpenAlgo, which then waits for you to sign in: after MCX's evening session (to 23:55) and before the morning's pre-open. `--force` runs it at any time. Crypto trades around the clock, so stop crypto strategies yourself before updating.
* It only moves forward: a version older than the installed one is refused before anything stops.
* It backs up each instance's data folder to `/var/backups/openalgo/<instance>/` first.
* If an instance does not come up on the new version, it puts back the previous version and the backed-up data, starts it again and says so.
* Then sign in again.

`--version <x.y.z>` installs a given release, newer than the installed one.
`update.sh` does not go back: an older version never opens data a newer one
has used. Going back by hand needs the backup made just before the update
and the older package or image; the
[install guide](https://github.com/marketcalls/openalgo-desktop/blob/master/server/README.md#going-back-to-an-earlier-version)
has the steps.

## Changing the domain

Point the new domain at the server, then:

```bash
wget https://raw.githubusercontent.com/marketcalls/openalgo-desktop/master/server/install/change-domain.sh
chmod +x change-domain.sh
sudo ./change-domain.sh main --domain new.example.com
```

It gets the new certificate first (nothing changes if that fails), moves the
site and the instance to the new domain and restarts it. Sign in again, then
change the redirect URL at your broker, the base URL in your scripts and
tools, and your alert addresses.

## Backups

`sudo openalgo-ctl backup` copies the whole data folder (account, settings,
strategies, history, sandbox and Historify data, and the keys, still
encrypted with your password) to `/var/backups/openalgo/<instance>/`, readable
by root only. `update.sh` makes the same copy before every update. The
newest five of each instance are kept and older ones deleted;
`sudo openalgo-ctl reset` deletes them all, since they hold the login you
are replacing. They stay on the server: copy them elsewhere from time to
time. The
[install guide](https://github.com/marketcalls/openalgo-desktop/blob/master/server/README.md#backups)
explains how to restore one.

## What is different from the desktop app

* **No ngrok tunnel and no "Allow access from other devices" switch.** They are switched off on a server: nginx on your domain is the way in.
* **The restart notice is a log line**, not a Telegram, Slack or Discord message (see above).
* **Server Settings is read-only.** Ports come from the installer, and the domain changes with `change-domain.sh`.
* **Login setup and password reset only over SSH**, and two-factor sign-in is required.
* **Remote MCP is off** until you turn it on under **Admin**; on a server every AI client counts as remote, even one on the server itself.
* **No update notice in the app.** Update with `update.sh`.
* **OpenScript live runs** use the same engine as the chart, inside the server, with limits per run: a run that needs more than 256 MB of memory, more than 120 seconds to load its history, or more than 5 seconds for one bar is stopped with a message saying which, and the others carry on.

## Security defaults

* OpenAlgo listens on `127.0.0.1` only; nginx is the only way in, and ports 5000 and 8765 are never open to the internet.
* The firewall lets in only SSH, HTTP and HTTPS.
* nginx answers only your domain; a request for the server's IP address or another name gets no answer.
* HTTPS with an automatically renewed Let's Encrypt certificate, HSTS and TLS 1.2 or 1.3 only.
* Security headers on every answer, and request limits per visitor in front of OpenAlgo's own limits.
* At most 20 failed sign-ins a minute and 100 an hour at your login from the whole internet, on top of each visitor's own limit. An address or browser that signed in in the last 30 days is not held by that bound, so guessers cannot lock you out. After a restart, until you sign in again, they can delay a sign-in from a new address by up to an hour.
* Webhook addresses, which carry their secret, are not written to nginx's logs.
* The service runs as its own user with systemd's sandboxing, and its data folder is readable by that user only.

What the installer leaves to you: sign in to SSH with a key, turn off SSH
password logins once the key works, and keep the system updated (the
`unattended-upgrades` package installs security updates by itself).

## Removing it

`sudo apt remove openalgo-server` stops every instance and keeps the data in
`/var/lib/openalgo`; delete it yourself once you no longer need it.

The full install guide, with every option, is
[server/README.md](https://github.com/marketcalls/openalgo-desktop/blob/master/server/README.md)
in the repository. Problems: [Troubleshooting and FAQ](troubleshooting-and-faq.md#on-your-own-server).
