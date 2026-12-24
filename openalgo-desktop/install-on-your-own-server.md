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

## Quick start

For a fresh Ubuntu or Debian server and a domain you control. Each step is
explained in full further down.

1. **Point your domain at the server.** Add an `A` record from
   `algo.example.com` to the server's public IP address (on Cloudflare, set it
   to **DNS only**), and open ports 22, 80 and 443 at your cloud provider.
2. **Run the installer** over SSH:

   ```bash
   wget https://raw.githubusercontent.com/marketcalls/openalgo-desktop/master/server/install/install.sh
   chmod +x install.sh
   sudo ./install.sh
   ```

   It asks for the domain and a few choices first, then sets up the firewall,
   nginx, the HTTPS certificate and OpenAlgo by itself.
3. **Create your account at once** at `https://algo.example.com/setup`. Until
   you do, anyone who opens the site can create it.
4. **Add your broker.** Set the redirect URL in your broker's developer
   console to `https://algo.example.com/<broker>/callback`, enter your keys on
   **Broker Configuration**, and log in from **Select Broker**.
5. **Point your tools at it**: `https://algo.example.com` for the API and
   `wss://algo.example.com/ws` for market data, with the key from
   **System**, **API Key**.

After every restart of the server, sign in again: until you do, the API,
webhooks and bots wait.

{% hint style="info" %}
For live orders through an Indian broker's API you need a static public IP
address registered with the broker. Orders leave from the server's own
address, so choose a server that keeps its IP. See
[Static IP](../static-ip.md).
{% endhint %}

### What runs on the server

| Part | Where | What it does |
| --- | --- | --- |
| nginx | Ports 80 and 443, open to the internet | The only way in: HTTPS, request limits and security headers |
| `openalgo-server`, one program written in Rust | `127.0.0.1:5000`, not reachable from outside | The screens, the REST API, webhooks, broker connections, strategies and the sandbox |
| The market data feed, in the same program | `127.0.0.1:8765`, reached as `wss://<your domain>/ws` | Live prices for the charts, the SDK and your tools |
| Your data | `/var/lib/openalgo/<instance>` | Databases in one folder; keys encrypted with your password |
| systemd | Service `openalgo@<instance>` | Starts OpenAlgo at boot and again after a crash |

There is no Python, Node.js or separate database server to install, and no
`.env` file.

### The package or Docker?

Both run the same program, with the same addresses, sign-in rules and
`openalgo-ctl` commands.

| | The `.deb` package (this page) | [Docker](install-with-docker.md) |
| --- | --- | --- |
| Choose it when | You want the simplest server, with nothing else to maintain | You already run containers, or your Ubuntu or Debian is older than the package supports |
| Systems | Ubuntu 22.04 or newer, Debian 12 or newer | The same; older releases continue with a warning |
| Several traders | One package, one service each | One container each |
| Memory limit for each instance | 3 GB | 2 GB, which you can raise |

## What you need

| | |
| --- | --- |
| Server | Ubuntu 22.04 or newer, or Debian 12 or newer (every release is tested on Ubuntu 22.04 and 24.04 and Debian 12 and 13; 1.0.14 has also been installed on Ubuntu 26.10), on x64 (amd64) or ARM64, with an SSH login that can use `sudo` |
| Memory | Servers under 2 GB get a 3 GB swap file from the installer |
| Domain | A domain or subdomain for OpenAlgo, for example `algo.example.com`, whose DNS points at the server **before** you install |
| Ports | 22, 80 and 443 open in your cloud provider's firewall (often called a security group). The installer sets up the server's own firewall |
| Nothing else on ports 80 and 443 | If another web server or a hosting panel holds them, the installer stops before changing anything and names it |
| Your phone (optional) | An authenticator app (Google Authenticator, Microsoft Authenticator, Authy or similar), if you turn on two-factor sign-in after the install; recommended for a server on the internet |

### Point your domain at the server

At your DNS provider, add an `A` record from `algo.example.com` to the
server's public IPv4 address (and an `AAAA` record to its IPv6 address, if it
has one). Check it from your own computer with `nslookup algo.example.com`;
it must answer with the server's address. Let's Encrypt checks this when the
installer asks for the certificate. If the domain does not point at the
server yet, the installer stops there, with OpenAlgo not started; what it did
before that stays in place, and the same command carries on once the DNS is
right.

### If your domain is on Cloudflare

Set the record to **DNS only** (grey cloud), at least for the install, and
leave it there unless you want Cloudflare in front. With **Proxied** (orange
cloud), every visitor reaches your server from one of Cloudflare's addresses.
OpenAlgo counts request limits, sign-in attempts and bans per visitor address,
so until you run the command below, all your visitors share Cloudflare's
addresses: one bad client behind the same Cloudflare address can use up the
attempts you need.

If you turn the proxy on:

- Right after you set the record to **Proxied**, tell OpenAlgo's nginx site to
  take the visitor's address from Cloudflare (from version 1.0.15; a server on
  1.0.14 gets the command with [update.sh](#updating)):

  ```bash
  sudo openalgo-ctl cloudflare on
  ```

  Add the instance's name when the server has more than one. It reads the list
  of its own addresses that Cloudflare publishes, and believes only a request
  from one of them about who the visitor is. `update.sh` brings the list up to
  date, and so does running the command again. The command refuses while the
  record is **DNS only**; after a change in Cloudflare, give DNS about five
  minutes.
- **Keep it on only while the record is Proxied.** Anyone with a Cloudflare
  account can send requests from Cloudflare's addresses. To a record that is
  **DNS only**, such a request can name any visitor, so a stranger could get
  around your request limits and use up the sign-in attempts of your own
  address. If you stop using the proxy, set the record to **DNS only** and at
  once run:

  ```bash
  sudo openalgo-ctl cloudflare off
  ```

  `sudo openalgo-ctl status` and `update.sh` tell you when it is on without the
  proxy.
- **Did you make `/etc/nginx/conf.d/cloudflare-real-ip.conf` from an earlier
  version of this page?** The same danger goes for that file, and it counts for
  every site on the server: delete it if any of them is **DNS only**. To change
  over, run `sudo openalgo-ctl cloudflare on` for each OpenAlgo domain that is
  **Proxied**, then delete the file:

  ```bash
  sudo rm /etc/nginx/conf.d/cloudflare-real-ip.conf
  sudo nginx -t && sudo systemctl reload nginx
  ```

- Set **SSL/TLS** to **Full (strict)**. **Flexible** loops with "too many
  redirects".
- Leave **Always Use HTTPS** off, so that certificate renewals still reach
  the server. nginx already sends every page to HTTPS.
- On its free plan Cloudflare waits at most 100 seconds for an answer and
  refuses uploads over 100 MB, which can cut a slow broker sign-in or a
  large Historify upload short.

## Install

Over SSH on the server:

```bash
wget https://raw.githubusercontent.com/marketcalls/openalgo-desktop/master/server/install/install.sh
chmod +x install.sh
sudo ./install.sh
```

What the script downloads besides itself comes from the release it installs,
never from newer, unreleased code.

It asks all its questions first, then runs on its own. Your OpenAlgo
account is created as on OpenAlgo web: when the installer ends, you open
your site and fill in the setup form.

1. **Your domain**, for example `algo.example.com`.
2. **An email address for Let's Encrypt**, the contact of the server's Let's
   Encrypt account. Press Enter for `admin@` your registered domain. It is
   not asked again once the server has a Let's Encrypt account
   (`sudo certbot show_account` shows its address;
   `sudo certbot update_account --email <address>` changes it).
3. **Whether to switch the server to IST** (Asia/Kolkata), if it is not
   already. OpenAlgo keeps market times in IST whatever the server's time
   zone; IST only makes logs easier to read.
4. **Whether to require a one-time setup link** to create your account. The
   default is no: the site shows its setup form to whoever opens it first,
   as OpenAlgo web does. Yes (or `--setup-link`) makes the site take the
   form only with a link printed at the end. Not asked with `--yes`,
   `--setup-link` or the `--admin-*` options.
5. **Whether to turn on fail2ban** for SSH logins (5 failures in 10 minutes
   block the address for an hour; the address you run the installer from is
   never blocked). The default is no. If you say yes, it then asks whether
   fail2ban should also watch OpenAlgo's sign-in: 10 wrong passwords or codes
   in 10 minutes block the address from your site for an hour. The default is
   no. While your domain is behind Cloudflare's proxy without
   `sudo openalgo-ctl cloudflare on`, a yes is not applied: later in the run the
   installer says "fail2ban does not watch OpenAlgo's sign-in" and why, and SSH
   logins are still watched. It never blocks Cloudflare's own
   addresses, so guesses sent through Cloudflare's network are held only by
   OpenAlgo's own sign-in limits. Answer no if any other proxy or CDN is in
   front of the server.
6. **Only when root can sign in to SSH with a password and already has an SSH
   key:** whether to turn off root's password sign-in, so root signs in with
   its key only. The default is no. Not asked with `--yes`.

Then it:

1. Installs nginx, certbot, the `ufw` firewall and a few tools from your
   system's packages.
2. Downloads `openalgo-server_<version>_<amd64 or arm64>.deb` and its
   signature from the latest
   [release](https://github.com/marketcalls/openalgo-desktop/releases/latest)
   and checks it against the release's `SHA256SUMS.txt`. Then a pinned copy
   of `cosign`, itself checked by its SHA-256, confirms that OpenAlgo's own
   release workflow signed the package, and that it is the version asked
   for. If either check fails, the package is refused and nothing is
   installed.
3. Creates the instance `main`: the app on ports 5000 and 8765 of
   `127.0.0.1` (or the next free pair, such as 5001 and 8766, when another
   program uses them), its data in `/var/lib/openalgo/main`, and a secret
   of its own that nginx proves itself to OpenAlgo with (see
   [Security defaults](#security-defaults)).
4. Sets the server's firewall to let in only SSH (on the port it uses now),
   HTTP and HTTPS, before the certificate, because Let's Encrypt checks your
   domain over HTTP.
5. Gets a Let's Encrypt certificate and writes the nginx site: HTTP goes to
   HTTPS, and a request for the server's IP address or any other name is
   closed without an answer.
6. Hardens the server itself: security updates install by themselves every
   day (security fixes only; the server never reboots by itself, and an
   update never restarts OpenAlgo or Docker), the kernel's network settings
   are tightened, and the system journal keeps at most 1 GB.
7. Starts OpenAlgo and waits until it answers.

It ends with your addresses:

```text
OpenAlgo for algo.example.com is running.
  Open:                  https://algo.example.com
  Broker redirect URL:   https://algo.example.com/<broker>/callback (for example https://algo.example.com/zerodha/callback)
  SDK and API base URL:  https://algo.example.com   feed: wss://algo.example.com/ws
  Manage it:             sudo openalgo-ctl status|logs|restart|backup|setup-link|two-factor|reset main
After every restart of the server, sign in again: until then the API, webhooks and bots wait.

Open https://algo.example.com/setup now and create your OpenAlgo account. Until you do, anyone who opens the site can create it.
```

### Create your account

**Open `https://algo.example.com/setup` as soon as the installer ends** and
fill in the setup form: user name, email and password. Then sign in. It is the same
first-run form as OpenAlgo web, with the same rule: until the account
exists, **whoever opens the site first can create it**, so do not leave a
fresh site without its account. Once the account exists the form is closed
for good. You can also create the account over SSH with
`sudo openalgo-ctl setup`.

**Want the form locked until you open it?** Install with `--setup-link` (or
answer yes to its question). The installer then makes a one-time link
before the site goes live and prints it at the end:

```text
Open this link in your browser to create your OpenAlgo account:

  https://algo.example.com/setup#Vq3...

Until the account exists, the setup page asks for this link. It works once, until the account exists, for 7 days.
```

The link works once and for 7 days at most: keep it to yourself. The
installer does not write it to its log. Lost it, or it expired? Run
`sudo openalgo-ctl setup-link` for a new one (the old one stops working).
On a server installed without `--setup-link`, the same command locks the
form at any time before the account exists and prints a link.

Each run writes a log to `/var/log/openalgo-install/`. Running the installer
again changes nothing that is already set up and says "Nothing changed: this
server was already set up this way." To move to a newer version, use
[update.sh](#updating), not the installer. certbot renews the certificate by
itself; Let's Encrypt no longer emails expiry warnings (since June 2025).

**Options**, for unattended runs and special cases (`sudo ./install.sh --help`
lists them):

| Option | What it does |
| --- | --- |
| `--domain <name>` | The domain, instead of asking |
| `--email <address>` | The Let's Encrypt address, instead of asking. Without it and without a terminal (or with `--yes`): `admin@` your registered domain |
| `--version <x.y.z>` | A release other than the latest |
| `--yes` | Answer every question with its default (switch to IST: yes; a setup link: no; fail2ban: no) |
| `--deb <file>` | Install this package file instead of downloading one. Its signature, `<file>.sigstore.json` from the same release, must be beside it |
| `--no-tls` | A self-signed certificate instead of Let's Encrypt. For tests only: browsers and your tools will not trust it |
| `--skip-verify` | Do not check the package's signature. The only way past the check: it prints a warning and the install log records it. Use it only for a package you built yourself |
| `--setup-link` | The site takes its setup form only with a one-time setup link, made before the site goes live and printed at the end |
| `--admin-user <name>` `--admin-email <address>` | Create the account during the install (two-factor sign-in off), with the password from one of the next two options, so the site never shows its setup form |
| `--admin-password-file <file>` | The account's password, from a file that belongs to root and only root can read (`chmod 600`); refused otherwise |
| `--admin-password-stdin` | The account's password, one line on standard input |

A password is never a command-line value or an environment variable, so it
cannot show up in the process list or your shell history, and it never goes
into the install log. A fully unattended install:

```bash
printf '%s' "$PW" | sudo ./install.sh --domain algo.example.com --email you@example.com \
    --admin-user trader --admin-email you@example.com --admin-password-stdin --yes
```

Run again on a server whose account exists, the installer leaves the account
as it is and says so.

### Checking a package's signature yourself

Every `openalgo-server` `.deb` is signed by OpenAlgo's GitHub release
workflow with [cosign](https://github.com/sigstore/cosign), with no key to
leak (keyless signing). Its signature is the release's
`<file>.deb.sigstore.json`. The installers and `update.sh` check it for you
and refuse a package that does not pass. To check one by hand, download the
`.deb` and its `.deb.sigstore.json` from the
[release page](https://github.com/marketcalls/openalgo-desktop/releases/latest)
into one folder, install cosign, and run in that folder (for the 1.0.15 x64
package):

```bash
cosign verify-blob --bundle openalgo-server_1.0.15_amd64.deb.sigstore.json \
  --certificate-identity-regexp '^https://github\.com/marketcalls/openalgo-desktop/\.github/workflows/release\.yml@refs/(tags/v[0-9]+\.[0-9]+\.[0-9]+(-[0-9A-Za-z.]+)?|heads/master)$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com openalgo-server_1.0.15_amd64.deb
```

It prints `Verified OK` for a good signature; anything else is an error, and
the package should not be used. For an ARM64 server, use the `_arm64` file
names. Checking the Docker image is in
[Install with Docker](install-with-docker.md#checking-the-image-yourself).

### Check that it works

| Check | What you should see |
| --- | --- |
| `sudo openalgo-ctl status` | `Service: openalgo@main active` and `answering on 127.0.0.1:5000`, with "signed in" after you sign in |
| `https://algo.example.com` in a browser | The OpenAlgo home page, with a valid certificate |
| `curl -I http://algo.example.com` | `301 Moved Permanently`, to HTTPS |
| `sudo ufw status` | Only SSH, 80 and 443 allowed, plus any rules you already had |

If something differs, `sudo openalgo-ctl logs` shows OpenAlgo's own log, and
[On your own server](troubleshooting-and-faq.md#on-your-own-server) lists the
common causes.

## First sign-in

1. In your broker's developer console, set the redirect URL to
   `https://algo.example.com/<broker>/callback` (for example
   `https://algo.example.com/zerodha/callback`). **Broker Configuration** in
   OpenAlgo shows the exact address.
2. Open `https://algo.example.com` and sign in with the account you created
   on the setup form.
3. Enter your broker keys on **Broker Configuration** and log in from
   **Select Broker**, as in [First Run and Broker Login](first-run-and-broker-login.md).

### Two-factor sign-in

Two-factor sign-in (TOTP) is off until you turn it on, as on OpenAlgo web and
the desktop app. On a server that anyone on the internet can reach it is
recommended: with it, a leaked password alone does not open your broker
account. Open **System**, **Profile**, the **TOTP** tab:

1. Enter your current password and choose **Turn on two-factor sign-in**.
2. Scan the QR code with an authenticator app (Google Authenticator,
   Microsoft Authenticator, Authy or similar), or type in the key under it.
   The key is shown this once; if you leave the page, start again for a new
   one.
3. Enter the 6-digit code the app shows and choose **Confirm and turn on**.
   Nothing changes until that code is right.

From then on every sign-in asks for the password and a fresh code, and each
code works once. To turn it off on Profile, enter your password and a current
code. Unlike the desktop app, a server never shows the key again, and shows
a new one only after your password, so someone who takes over a signed-in
browser cannot copy it.

**Lost the phone with the app?** Over SSH, run
`sudo openalgo-ctl two-factor off`. It asks for the account's password and
turns two-factor sign-in off; sign in with the password, then turn it on
again with the new phone.

**Forgot your password?** It cannot be reset in the browser on a server. Over
SSH, run `sudo openalgo-ctl reset`. Your account, settings and history stay.
After it, sign in and:

* enter your broker keys again and log in to your broker,
* copy the new API key into your tools.

Then, for each of these you used:

* **Flow webhooks:** each one is switched off and its alerts are refused until you open **Webhook** in the menu on the workflow's row, turn on **Enable Webhook**, and put the new secret into TradingView or Chartink.
* **Telegram and WhatsApp:** save your Telegram bot's token again, choose **Start Bot**, and send the bot `/link` again with the new API key. Pair WhatsApp again.
* **Slack and Discord:** save each webhook again in **Automate**, **Alerts**.
* **The Agent:** enter its keys again, or connect your ChatGPT plan again, in **System**, **Admin**, **Agent Config**. Then test the model and make it the default again.
* **Phones and TVs** signed in with a code: approve each one again.

## Your addresses

| What | Address |
| --- | --- |
| Dashboard and REST API (`/api/v1`) | `https://algo.example.com` |
| Market data WebSocket | `wss://algo.example.com/ws` |
| Broker redirect URL | `https://algo.example.com/<broker>/callback` |
| AI clients (MCP), once **Remote MCP enabled** is on in **System**, **Admin**, **Remote MCP** | `https://algo.example.com/mcp` |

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

Copy each webhook address from its page in OpenAlgo, so that it is exact; they
all start with `https://algo.example.com`, and no tunnel is needed:

| Alerts from | Where to copy the address |
| --- | --- |
| TradingView, GoCharting, Chartink | **Automate**, **Platforms**, then the platform |
| A strategy | Shown once when you create the strategy, or after **Rotate token** on its **Webhook** tab (**Automate**, **Strategies**). The old address stops working |
| A Flow workflow | **Automate**, **Flow Editor**, the menu at the end of the workflow's row, **Webhook** |

Ports 5000 and 8765 are not reachable from the internet: nginx is the only way
in.

## Sign in after every restart

Your broker keys and API key are encrypted with your password, and the server
never keeps the key that opens them on disk. So **after every restart (a
reboot, an update, a crash, or `openalgo-ctl restart`, `backup`, `setup` or
`reset`) OpenAlgo is locked until you sign in**. Until then the API answers
"Sign in to OpenAlgo to use the API", webhooks are refused (an alert refused
then is not placed later), and the bots, the market data feed, AI clients and
your broker session wait. When you sign in, your broker session from today
comes back. Strategies and OpenScript runs that were running when the server
stopped are paused: check them after a restart.

OpenAlgo cannot send you a Telegram, Slack or Discord message while it is
locked, since their keys are locked too. It writes one line to its log
instead ("OpenAlgo server started and is waiting for you to sign in ... Sign
in at https://algo.example.com."), which `sudo openalgo-ctl logs` shows. If
you rely on TradingView alerts, check after any server restart that you
are signed in. `sudo openalgo-ctl status` says whether it is locked.

## Managing it: openalgo-ctl

| Command | What it does |
| --- | --- |
| `sudo openalgo-ctl list` | Every instance, native or Docker, its domain, ports and whether it runs |
| `sudo openalgo-ctl status` | Running or not, locked or signed in |
| `sudo openalgo-ctl logs` | The last 200 lines of the log, then new lines as they come (Ctrl+C to leave) |
| `sudo openalgo-ctl restart` | Restart; sign in again afterwards |
| `sudo openalgo-ctl backup` | Stop, copy the data folder to `/var/backups/openalgo/<instance>/<date>_<time>`, start again |
| `sudo openalgo-ctl setup-link` | Lock the setup form behind a one-time link and print the link; a new one replaces the last. Only while there is no account |
| `sudo openalgo-ctl setup` | Create the OpenAlgo account here, over SSH, instead of on the site; on an account without two-factor sign-in, offers to turn it on |
| `sudo openalgo-ctl two-factor off` | Turn two-factor sign-in off after the account's password, for a lost phone (`two-factor on` turns it on with a QR code in the terminal) |
| `sudo openalgo-ctl cloudflare on` | For a domain behind Cloudflare's proxy, from 1.0.15: limits and bans count your visitors, not Cloudflare. `cloudflare off` turns it off; do that at once when the domain no longer goes through the proxy ([more](#if-your-domain-is-on-cloudflare)) |
| `sudo openalgo-ctl reset` | Start fresh after a forgotten password: account, settings and history stay; it asks whether to turn on two-factor sign-in with a new authenticator (default no), and broker keys and the API key are added again after you sign in |

Add the instance name (for example `main`) when the server has more than one.
`restart`, `backup`, `setup`, `two-factor` and `reset` stop a running
instance, so they ask first. `setup`, `two-factor` and `reset` need a real
terminal.

## Several traders on one server

```bash
wget https://raw.githubusercontent.com/marketcalls/openalgo-desktop/master/server/install/install-multi.sh
chmod +x install-multi.sh
sudo ./install-multi.sh
```

It asks how many instances, then a short name (lowercase letters, digits and
dashes, for example `trader1`) and a domain for each. Each trader then
creates their account on their own site's setup form; until they do,
whoever opens that site first can. With `--setup-link` it ends with each
new instance's setup link instead: send each trader their own. Give the
instances directly:

```bash
sudo ./install-multi.sh --site trader1=t1.example.com --site trader2=t2.example.com
```

Each instance has its own domain, certificate, login, data folder
(`/var/lib/openalgo/<name>`), service (`openalgo@<name>`), pair of ports on
`127.0.0.1` and proxy secret. Each trader opens only their own domain:
instances are never reached by port. The instances are kept apart on the
server: each sees only its own data folder and its own secret, the others'
are hidden from it, and each may use at most 3 GB of memory, enough for the
app and five OpenScript runs, so one trader's instance cannot take the
server's memory from the others.

Run it again with only the new `--site` to add a trader later; the instances
already there are left as they are. `--email`, `--version`, `--yes`, `--deb`,
`--no-tls`, `--skip-verify` and `--setup-link` work as for `install.sh`. All native instances
share the one `openalgo-server` package, so they move to a new version
together.

## Updating

OpenAlgo on a server does not update itself, and installing a new `.deb`
with `apt` does not restart running instances. Use `update.sh`, which updates
every instance on the server, native and Docker:

```bash
wget -O update.sh https://raw.githubusercontent.com/marketcalls/openalgo-desktop/master/server/install/update.sh
chmod +x update.sh
sudo ./update.sh
```

Download it again for each update, with `-O`: without it `wget` keeps your
earlier `update.sh` and saves the new one as `update.sh.1`.

* It runs only between 00:30 and 08:00 IST, because an update restarts OpenAlgo, which then waits for you to sign in: after MCX's evening session (to 23:55) and before the morning's pre-open. `--force` runs it at any time. Crypto trades around the clock, so stop crypto strategies yourself before updating.
* It only moves forward: a version older than the installed one is refused before anything stops.
* It gives every instance its proxy secret and an nginx site that sends it (one is made if it is missing).
* It stops each instance and copies its data folder to `/var/backups/openalgo/<instance>/<date>_<time>_update`.
* It installs the new package only if cosign confirms the OpenAlgo release workflow's signature, or, for Docker, pulls the new image by digest only if its signature checks out and it is the version asked for.
* It starts each instance and waits until it answers, then deletes that copy: it holds your keys as they were, so it is kept only while the update needs it.
* If an instance does not come up on the new version, it puts back the previous version and the copied data, starts it again and says so. The copy is deleted once the old version answers; only when neither version comes up is it kept, and the message names it. Native instances share the package, so they go back together; each Docker instance moves on its own.
* Once an instance runs the new version, it brings the server's own files to that version too: the settings OpenAlgo's nginx sites share and, on a Docker host, `openalgo-ctl`. They come from the release's signed package.
* On a Docker host it removes the images of earlier releases, which would otherwise fill the disk. Each instance's image and the one it ran before are kept.
* Then sign in again on each instance.

| Option | What it does |
| --- | --- |
| `--version <x.y.z>` | A given release instead of the latest; not older than the installed one |
| `--force` | Run outside the update window (00:30 to 08:00 IST) |
| `--deb <file>` | Install this package file (its signature, `<file>.sigstore.json` from the same release, beside it) |
| `--image <ref>` | Use this image, already on the server; not older than the running one. `openalgo-ctl` and the nginx files come from the release it is of, or from `--version` |
| `--skip-verify` | Do not check the signatures of the package and the image (warns, and the log records it) |

`update.sh` does not go back: an older version never opens data a newer one
has used. Because `update.sh` deletes its own copy once the update succeeds,
going back needs a backup you made yourself with `sudo openalgo-ctl backup`
before the update, plus the older package or image; everything since that
backup is lost. If you may want to go back, run `sudo openalgo-ctl backup`
before you update. The
[install guide](https://github.com/marketcalls/openalgo-desktop/blob/master/server/README.md#going-back-to-an-earlier-version)
has the steps.

## Changing the domain

Point the new domain at the server, then:

```bash
wget -O change-domain.sh https://raw.githubusercontent.com/marketcalls/openalgo-desktop/master/server/install/change-domain.sh
chmod +x change-domain.sh
sudo ./change-domain.sh main --domain new.example.com
```

It runs only between 00:30 and 08:00 IST, as `update.sh` does, because it
restarts OpenAlgo; `--force` runs it at any time. It gets the new certificate
first (nothing changes if that fails), keeps a
copy of the old nginx site, moves the site and the instance to the new domain
and restarts it. If a step fails, or you press Ctrl+C or lose the SSH session,
it puts the old domain back and says so. After a power failure in the middle,
run the same command again; that also repairs a server on which the 1.0.14
script moved nginx and then stopped.

Sign in again, then change the redirect URL at your broker,
the base URL in your scripts and tools, and your alert addresses. The old
certificate stays on the server until you remove it with
`sudo certbot delete --cert-name old.example.com`.

## Backups

`sudo openalgo-ctl backup` stops the instance, copies the whole data folder
(account, settings, strategies, history, sandbox and Historify data, and the
keys, still encrypted with your password) to
`/var/backups/openalgo/<instance>/<date>_<time>`, readable by root only, and
starts it again (sign in afterwards).

* The newest five backups of each instance are kept: each new one from `openalgo-ctl backup` removes the oldest beyond five and says so.
* `update.sh`'s own copy is not one of them: it is deleted once the update has started (or been rolled back), so no old copy of your login or keys stays behind. Run `openalgo-ctl backup` first if you want one to keep.
* `sudo openalgo-ctl reset` deletes every backup of the instance, since they hold the login and keys you are replacing.
* Backups stay on the server: copy them elsewhere from time to time.

The
[install guide](https://github.com/marketcalls/openalgo-desktop/blob/master/server/README.md#backups)
explains how to copy one off the server and how to restore one.

## What is different from the desktop app

* **No ngrok tunnel and no "Allow access from other devices" switch.** They are refused on a server while it runs: no setting turns them on and their pages answer nothing. nginx on your domain is the way in.
* **The restart notice is a log line**, not a Telegram, Slack or Discord message (see above).
* **Server Settings is read-only.** Ports come from the installer, and the domain changes with `change-domain.sh`.
* **The account is created on the site's setup form, as on OpenAlgo web**, by whoever opens it first while none exists (only with the one-time setup link on a server installed with `--setup-link`; or on the server's terminal), and a forgotten password is reset only on the terminal. Two-factor sign-in is optional, as on the desktop, but Profile shows its key only after your password, once.
* **Remote MCP is off** until you turn on **Remote MCP enabled** in **System**, **Admin**, **Remote MCP**, and create a token in **System**, **API Key**. On a server every AI client counts as remote, even one on the server itself: `openalgo-server mcp` (the MCP client over stdio) is refused unless Remote MCP is on. Orders through MCP need **Allow order placement through Remote MCP** as well.
* **No update notice in the app.** Update with `update.sh`. **Check for Updates** in the account menu (your initial, top right) shows you the commands and installs nothing.
* **OpenScript live runs** use the same engine as the chart, inside the server, with limits per run: a run that needs more than 256 MB of memory, more than 120 seconds to load its history, or more than 5 seconds for one bar is stopped with a message saying which, and the others carry on. At most five runs at once per instance: a sixth start is refused until you stop one.

## Security defaults

* OpenAlgo listens on `127.0.0.1` only; nginx is the only way in, and ports 5000 and 8765 are never open to the internet.
* nginx proves itself to OpenAlgo with a secret of each instance's own, kept in a file only root can read (`/etc/openalgo/proxy/<instance>.secret`), which OpenAlgo receives from systemd at start, never in its settings, environment or command line. OpenAlgo takes a visitor's address only from a request that carries that secret. Any other request, even from a program on the server itself, is one anonymous remote caller, never treated as you.
* The firewall lets in only SSH, HTTP and HTTPS. Rules you already had stay.
* Security updates install by themselves every day, with no automatic reboot and no restart of OpenAlgo; when an update needs a reboot, reboot outside market hours and sign in again. The kernel's network settings are tightened, and the system journal keeps at most 1 GB.
* nginx answers only your domain; a request for the server's IP address or another name gets no answer.
* HTTPS with an automatically renewed Let's Encrypt certificate, HSTS and TLS 1.2 or 1.3 only.
* Security headers on every answer, and request limits per visitor in front of OpenAlgo's own limits.
* At most 20 failed sign-ins a minute and 100 an hour at your login from the whole internet, on top of each visitor's own limit. An address or browser that signed in completely in the last 30 days is not held by that bound, only by its own limits, so guessers cannot lock you out. After a restart, until you sign in again, they can delay a sign-in from a new address by up to an hour.
* A signed-in browser gets at most five wrong passwords or codes an hour (when changing your password or two-factor settings) before it is signed out, so a stolen session cannot be used to guess them.
* A fresh server's account is created on its setup form by whoever opens the site first, as on OpenAlgo web, and then the form is closed for good (two visitors at once still make one account). Open your site as soon as the installer ends. With `--setup-link` (or `sudo openalgo-ctl setup-link` later) it can be created only with a one-time setup link (7 days, kept on the server only as a hash, never in a log), so whoever finds the site first cannot claim it.
* Two-factor sign-in is off by default and recommended. Turning it on needs your password and a code from the app; turning it off needs your password and a code; each code works once, and a stored key is never sent to a browser.
* nginx logs no query strings (where the SDK can send the API key), and webhook addresses, which carry their secret, are not logged at all.
* The package and the Docker image are signed, and the installers and `update.sh` refuse one whose signature does not check out.
* The service runs as its own user with systemd's sandboxing; each instance sees only its own data folder and secret, and may use at most 3 GB of memory.

What the installer leaves to you: sign in to SSH with a key, and turn off SSH
password logins once the key works (it offers this for root only, and only
when root already has a key).

### If you use your own reverse proxy

The installers' nginx site does all of this for you. If you put a proxy of
your own in front of OpenAlgo instead, it must send the instance's secret
in the `X-OpenAlgo-Proxy-Secret` header on every request (replacing any copy
the visitor sent), overwrite `X-Real-IP` with the address that connected to
it (never append to it), be the only way to the app, and pass `Host` and
`X-Forwarded-Proto: https`. Without the secret, OpenAlgo treats every visitor
as one anonymous caller. The details are in
[What your own reverse proxy must do](install-with-docker.md#what-your-own-reverse-proxy-must-do).

## Removing it

`sudo apt remove openalgo-server` stops and disables every instance. The data
in `/var/lib/openalgo`, `/etc/openalgo` (with the instances' proxy secrets)
and the user `openalgo` stay, even with `apt purge`; delete them yourself once
you no longer need the data. Remove each instance's nginx site with
`sudo rm /etc/nginx/sites-enabled/openalgo-<instance>` and
`sudo systemctl reload nginx`.

The full install guide, with every option, is
[server/README.md](https://github.com/marketcalls/openalgo-desktop/blob/master/server/README.md)
in the repository. Problems: [Troubleshooting and FAQ](troubleshooting-and-faq.md#on-your-own-server).
