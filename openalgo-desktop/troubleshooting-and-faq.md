# Troubleshooting and FAQ

## Installing and opening

| What you see | What to do |
| --- | --- |
| Windows: "Windows protected your PC" | **More info**, then **Run anyway**. The installer is not yet code-signed. See [Install on Windows](install-on-windows.md) |
| Windows: the setup cannot download WebView2 (no internet) | Install Microsoft's WebView2 "Evergreen Standalone Installer" first, then run the setup |
| Windows: "MSVCP140.dll was not found" | Only version 1.0.0 needs it. Install the latest version over it; your data is kept |
| Windows: "This app can't run on your PC" | This is the ARM64 app on an x64 PC. Install the `_x64-setup.exe`; your data stays |
| Mac: the window stays blank, or macOS does not open the app at all | The app needs macOS 13.3 or later from version 1.0.15. See [Before you install or update](install-on-macos.md#before-you-install-or-update-your-macos-version) for what an older Mac can do |
| Apple Silicon Mac: "OpenAlgo Desktop is damaged and can't be opened" | Not damaged. In Terminal run `xattr -dr com.apple.quarantine "/Applications/OpenAlgo Desktop.app"`, then open the app again. See [Install on macOS](install-on-macos.md#apple-silicon-mac-openalgo-desktop-is-damaged-and-cant-be-opened) |
| Mac: "cannot be opened because Apple cannot check it", "unidentified developer" or "Apple could not verify" | **System Settings**, **Privacy & Security**, **Open Anyway**; on macOS 13 and 14 also right-click the app, **Open** |
| Linux AppImage: FUSE or `libfuse.so.2` missing | `sudo apt install libfuse2` (Ubuntu 24.04 and later: `libfuse2t64`), or use the `.deb` |
| "OpenAlgo could not start because port 5000 is already used by another program" | On a Mac, turn off **AirPlay Receiver** (**System Settings**, **General**, **AirDrop & Handoff**). Otherwise close OpenAlgo web or the other copy, or type another port and choose **Try again**. See [Ports and Server Settings](ports-and-server-settings.md) |
| "OpenAlgo could not start because Windows has reserved port 5000" | Hyper-V, WSL or Docker reserve ranges of ports. Type another port and choose **Try again**, then update your broker's redirect URL. See [Ports and Server Settings](ports-and-server-settings.md#windows-has-reserved-the-port) |
| **System**, **Server Settings**: "Live market data is not running" | Port 8765 is taken. Close the other program, or choose another **Market data port** and **Save** |
| "OpenAlgo could not open your data" after installing an older version | A newer version has used the data folder. Install the newer version again |
| "OpenAlgo could not open your data" at another time | The window names the file and what to check. OpenAlgo changed and deleted nothing. A full disk, a read-only data folder and another program that has the file open are the usual causes. If it says that `openalgo.db` is damaged, put back that file from your own copy of the [data folder](data-security-and-backups.md#where-your-data-lives). Without a copy, ask for help before you change anything: that file holds your account and settings |
| "OpenAlgo Desktop is already running and has your data open" | Another OpenAlgo window has the data open. Close it, then start OpenAlgo again |

## Signing in and the API

| What you see | Why, and what to do |
| --- | --- |
| Your scripts get "Sign in to OpenAlgo to use the API" | OpenAlgo was restarted or you logged out; the keys that check API keys are locked until you sign in. Sign in to OpenAlgo |
| "Invalid openalgo apikey" in the morning | No broker is logged in yet; without a broker session the API answers that way, as on the web. Log in to your broker from **Select Broker** |
| Broker login fails with a redirect error | The redirect URL in your broker app must match the one on **Broker Configuration** exactly (Upstox refuses even `localhost` in place of `127.0.0.1`). If you changed the App port, update it at the broker |
| "This broker sign-in was not started from OpenAlgo or has expired" | Start again from **Login with** on **Select Broker**, and finish the broker's login within a few minutes |
| A 429 "too many requests" answer | A rate limit (below) or your broker's own limit; wait a moment and try again |
| TradingView alerts do not arrive | The app must be open, signed in, with a broker logged in, and reachable through a tunnel. See [Webhooks and the Built-in ngrok Tunnel](webhooks-and-ngrok-tunnel.md) |
| **Security Logs** says "... are not known: OpenAlgo could not read them." (from 1.0.15) | It does not mean that nobody tried anything. Choose **Try again**. While the thresholds could not be read, **Save Settings** stays off, so that you cannot save other thresholds over your own |
| The mobile or TV app cannot sign in | Device sign-in is off until you turn it on, and OpenAlgo must be signed in. See [OpenAlgo Mobile](network-access-and-openalgo-mobile.md#openalgo-mobile) |
| The ngrok tunnel shows **Error** | The message says why: the authtoken, a domain not on your ngrok account, another ngrok agent already using your domain, or no internet |

## Trading

| What you see | Why, and what to do |
| --- | --- |
| Scalping: an order went out while you were choosing a strike with the arrow keys | In version 1.0.14 and earlier, with **One-Click** on, an arrow key also places an order while a Strike, Product or Segment list is open, on a tab, or in the stop dialog. Turn **One-Click** off before you change any of these with the keyboard, or use the mouse. Fixed in 1.0.15 |
| The chart still shows a sandbox position after you switch to Live | In version 1.0.14 and earlier the other mode's position can stay on the chart for a few seconds, and closing it there sends a real order. Wait about 10 seconds after a switch before you close a position from the chart. Fixed in 1.0.15 |
| Which keys send an order on the scalping page | From 1.0.15 an arrow key is an order only with **One-Click** on, pressed alone, and with nothing open that uses it: not in a list, a dialog, a tab or a field you type in. **F6** closes the positions in the scalping list, and **F7** cancels **every** open order in the account, not only the scalping ones. Both work even while you type and with One-Click off. On a Mac, hold Fn for them, or use the buttons |
| After a close, a message says "A stop order is still open on ..." (from 1.0.15) | Closing a position does not cancel the SL and SL-M orders you placed on that symbol. If one triggers while you hold nothing, it opens a new position the other way. **Nothing is cancelled for you**: cancel it in **Books**, **Orderbook** if you do not want it. "Open stop orders could not be checked" means OpenAlgo could not read your orders, so look at the order book yourself |
| No such message, but a stop order is still there | The message comes only after a close you make on the Positions page, the chart, the terminal's dock or the scalping page. A close by a strategy, a workflow, the Agent, a bot or an API client shows nothing, and GTT triggers are never named. Look at the order book and its **GTT** tab |
| A price or a figure reads `--` | OpenAlgo does not have that figure. It is not zero. Wait or choose **Refresh** before you act on it |
| The rows of a book stay, with a note such as "As read at 10:15:02; the refresh at 10:16:40 failed" (from 1.0.15) | OpenAlgo could not read your broker and shows what it read last. Choose **Refresh** before you act on those rows |

## Historify

| What you see | Why, and what to do |
| --- | --- |
| A download is marked completed, but days are missing | Open **Data**, **Historify**, then the **Download Jobs** tab. From 1.0.15 the job's row says what it could not download. Read it before you backtest on that data |
| "Your Fyers plan does not seem to go back that far" | Fyers' Standard plan holds 5 years of daily candles and 1 year of intraday ones. Trying again gives the same answer. With **Incremental Download** on, the new days are downloaded (before 1.0.15 they were not: download that symbol once more) |
| A job failed or completed with errors | Read its reason, then choose **Retry**. It downloads the failed symbols again. For a scheduled download, open the **Scheduler** tab and choose **View history** |
| The **Health Monitor** page says Historify's database was damaged and Historify is empty (from 1.0.15) | A disk fault or another program damaged the file. Your account, brokers, strategies and orders are in other files. The damaged file is kept in the data folder as `historify.duckdb.damaged-<date and time>`. If you have your own copy of `historify.duckdb`, quit OpenAlgo and put it in place of the new file. Otherwise add your symbols and schedules again and download the data |
| The **Health Monitor** page says some Historify changes could not be recovered | OpenAlgo was closed suddenly while it saved. The data from before that session is intact. Check your Historify watchlist, download the most recent data again, then choose **Resolve** on the alert |

## On your own server

For the server build (from 1.0.14), installed with
[Install on Your Own Server](install-on-your-own-server.md) or
[Install with Docker](install-with-docker.md). Run the commands over SSH;
`sudo openalgo-ctl list` names your instances.

| What you see | Why, and what to do |
| --- | --- |
| After a reboot or an update, scripts get "Sign in to OpenAlgo to use the API" and alerts are refused | By design: after every start the keys stay locked until you sign in. Open `https://<your domain>` and sign in (with your two-factor code, if you turned it on). `sudo openalgo-ctl status` shows "locked until you sign in" while it waits |
| The installer stops: "Port 80 (or 443) is already in use by ..." | Another web server or a hosting panel holds the port nginx needs. Stop and disable it (for Apache: `sudo systemctl disable --now apache2`) and run the installer again. Nothing was changed |
| No Telegram, Slack or Discord message came after the server restarted | None is sent: those keys stay locked until you sign in. OpenAlgo writes "... waiting for you to sign in ... Sign in at https://<your domain>." to its log instead (`sudo openalgo-ctl logs`) |
| An instance does not start, and `sudo openalgo-ctl logs` says "did not start: ... Choose another port ... or stop the program that uses it" | A program started since the install took the instance's port. Find it with `sudo ss -ltnp 'sport = :5000'` (the port the log names), stop it, then `sudo openalgo-ctl restart` |
| An OpenScript strategy "was stopped because it needed more memory than one strategy may use on this server" | Each live run may use up to 256 MB. Shorten its history or simplify the script, then start it again. Other runs carry on |
| An OpenScript strategy "was stopped because one bar took longer than 5 seconds to run", or because loading it and replaying its history took longer than 120 seconds | Scripts run more slowly on the server than on the chart. Simplify the script or shorten its history, and try new scripts in sandbox mode first |
| An OpenScript strategy "could not be started because 5 strategies are already running on this server" | Each instance runs at most five OpenScript strategies at once. Stop one of them, then start this one |
| The browser says the certificate has expired | certbot renews it by itself, and Let's Encrypt no longer emails expiry warnings, so check `systemctl list-timers certbot.timer`. `sudo certbot renew --dry-run` names the cause: usually the domain no longer points at the server, port 80 is closed at your cloud provider, or Cloudflare's **Always Use HTTPS** is on |
| Cloudflare shows error 521 | Cloudflare reached the server and nothing answered on HTTPS. Check nginx (`sudo systemctl status nginx`), that ports 80 and 443 are open at your cloud provider, and that the DNS record has the server's current address |
| Error 502 | nginx answers but OpenAlgo does not: `sudo openalgo-ctl status` and `sudo openalgo-ctl logs` say why |
| "Too many redirects" behind Cloudflare | Set Cloudflare's **SSL/TLS** mode to **Full (strict)**, not **Flexible** |
| `update.sh` or `change-domain.sh` refuses: "It is 10:15 IST ... runs only between 00:30 and 08:00 IST" | Both restart OpenAlgo, which then waits for you to sign in. Run it between 00:30 and 08:00 IST (after MCX closes, before the market opens), or add `--force` |
| `update.sh` refuses: "... is older, so nothing was changed" | `update.sh` only moves forward. To go back, follow "Going back to an earlier version" in the [install guide](https://github.com/marketcalls/openalgo-desktop/blob/master/server/README.md#going-back-to-an-earlier-version) |
| An installer or `update.sh` refuses the package or the image ("is not signed by the OpenAlgo release workflow, or its signature could not be checked", "Could not download cosign", "cosign is missing or changed") | The signature could not be checked, so nothing was changed. The install log the message names has cosign's own reason. Check the server can reach github.com and Sigstore (`rekor.sigstore.dev`, `tuf-repo-cdn.sigstore.dev`) and run the installer again, which also puts cosign back. Never use a package or image that is really unsigned; `--skip-verify` is only for one you built yourself |
| "... has no signature beside it (... .sigstore.json, from the same release), so it was not installed" | `--deb` was given a package without its signature. Download the `.deb.sigstore.json` of the same release into the same folder and run it again |
| "... is version 1.0.x, not 1.0.y, so it was not installed", or an image "was published as version ... but is version ..." | The package or image is not the version its file name or tag says, so nothing was changed. Download it again from the release; do not use one that still does not match |
| The Docker installer stops: "Docker's signing key has fingerprint ..., not ..., so Docker was not installed" | The key downloaded from Docker's repository is not Docker's published one. Nothing was installed. Try again later; if it keeps happening, install Docker yourself from [Docker's instructions](https://docs.docker.com/engine/install/) and run the installer again |
| `openalgo-ctl setup` or `reset` says it "asks for the password on the terminal ... so run it in one, with its input and output on the terminal" | They can show an authenticator's key, so they run only on a terminal. Run them directly in an SSH session, without a pipe or a redirected output. Nothing was changed |
| The sign-in page appears on a new server instead of the setup form, and you did not create the account | Someone else opened the site first and created it (the default setup form is open to the first visitor, as on OpenAlgo web). Over SSH, run `sudo openalgo-ctl reset`: it shows the account's user name, sets a new password and signs every browser out, removing the broker keys, the API key and other saved secrets. Reset keeps settings and history, so delete any Flow workflow, strategy, OpenScript deployment or alert you did not create before you log in to your broker. To lock the form on your next server, install with `--setup-link` |
| The setup page says to open the setup link, or that the link expired | The page needs the whole one-time link (`https://<your domain>/setup#...`, including everything after `#`; some chat and mail apps cut a link there). For a new one, run `sudo openalgo-ctl setup-link` over SSH; the old one stops working. Or create the account with `sudo openalgo-ctl setup`. Once the account exists there is no link: sign in |
| The installer told you to open your domain and create the account, and the home page appears, not a form | The 1.0.14 installer names the home page. The setup form is at `https://<your domain>/setup`, the address the installer names from 1.0.15 |
| The installer says "Another file in /etc/apt/apt.conf.d turns automatic updates off" | In 1.0.14 this message could appear by mistake, which is fixed in 1.0.15. Check with `apt-config dump \| grep Unattended-Upgrade`: `APT::Periodic::Unattended-Upgrade "1";` means security updates are on. If it shows `"0"`, another file does turn them off, and the installer left it alone |
| Lost the phone with your authenticator app | Over SSH, run `sudo openalgo-ctl two-factor off`. It asks for the account's password and turns two-factor sign-in off. Sign in with the password, then turn it on again in **System**, **Profile**, **TOTP** tab, with the new phone |
| Behind Cloudflare's proxy, sign-in attempts or limits run out for no reason | nginx is counting Cloudflare's addresses, not your visitors'. While the record is **Proxied**, run `sudo openalgo-ctl cloudflare on` (from 1.0.15), or set the record to **DNS only**. See [If your domain is on Cloudflare](install-on-your-own-server.md#if-your-domain-is-on-cloudflare) |
| Opening the server's IP address shows nothing | By design: nginx answers only your domain |
| Forgot your OpenAlgo password | On a server a forgotten password is not replaced in the browser. Run `sudo openalgo-ctl reset` over SSH: it sets a new password and asks whether to turn on two-factor sign-in with a new authenticator (remove the old OpenAlgo entry from your authenticator app). Then sign in, enter your broker keys again and copy the new API key into your tools. Flow webhooks are switched off and their alerts refused until you give each one a new secret; the other steps are in [Install on Your Own Server](install-on-your-own-server.md#two-factor-sign-in) |

## Frequently asked questions

### Is OpenAlgo Desktop free?

Yes. It is open source under the AGPL-3.0 licence, like OpenAlgo web.

### Which brokers are supported?

All 40 broker plugins of OpenAlgo web, with Delta Exchange and CoinDCX (from
1.0.14) for crypto. Keys for many brokers can be saved; one is logged in at a
time.

### Do I need Python, a `.env` file or a server?

No. The installer is everything. Python is only needed if you write your own
scripts with the OpenAlgo Python SDK. A server is optional: from 1.0.14 the
same app can also run on your own Linux server, so that it trades with your
computer off ([Install on Your Own Server](install-on-your-own-server.md)).

### Can I run OpenAlgo Desktop on a VPS, in Docker or as a service?

From 1.0.14, yes, with its server build: a `.deb` for Ubuntu 22.04 or newer
and Debian 12 or newer (x64 and ARM64) with an installer that sets up nginx,
HTTPS and the firewall, or a Docker image; both are signed, and the installers
refuse one whose signature does not check out. You open it in a browser on
your own domain. It stays locked after every restart until you sign in.
Two-factor sign-in is optional, as on the desktop, and recommended there. See
[Install on Your Own Server](install-on-your-own-server.md) and
[Install with Docker](install-with-docker.md).

### Can I run my Python strategies?

Yes, as ordinary scripts that you start yourself, with the OpenAlgo Python SDK
pointed at `http://127.0.0.1:5000` and the desktop's API key. The Python
Strategy Host of OpenAlgo web (upload, schedule and run scripts inside
OpenAlgo) is not in the desktop.

### Does it keep trading when I close it, or when the computer sleeps?

No. OpenAlgo trades only while it is open, signed in and the computer is
awake. Closing it stops the API, the feed, strategies, OpenScript runs and
stop and target tracking. Positions and orders already placed stay at your
broker; use your broker's app to watch them while OpenAlgo is closed. To
trade all day with your computer off, run the server build on your own server
(from 1.0.14).

### Why do I have to log in to my broker every day?

Indian brokers end API sessions every night. OpenAlgo ends the broker session
at about 03:00 IST, and you log in again from **Select Broker**. Your session
from the same trading day resumes when you sign in to OpenAlgo again. Delta
Exchange and CoinDCX trade around the clock and stay connected across 03:00 IST.

### Can OpenAlgo web and OpenAlgo Desktop run on the same computer?

Yes, on different ports. Both use 5000 and 8765 by default; change the
desktop's **App port** and **Market data port** in **System**, **Server
Settings**, or run one at a time. See [Ports and Server Settings](ports-and-server-settings.md).

### Can several people use one installation?

No. One trader per installation, with one OpenAlgo account.

### Can I use it from my phone or another computer?

Yes, on the same home or office network. Turn on **Allow access from other
devices** in **System**, **Server Settings**, restart OpenAlgo Desktop, and open
`http://<this computer's IP address>:5000` in the other device's browser.
Scripts on another computer use the same address for the API. The OpenAlgo
mobile and TV apps can sign in from version 1.0.11, once you turn on device
sign-in. See
[Network Access and OpenAlgo Mobile](network-access-and-openalgo-mobile.md).

### Where did the menu at the top go?

From 1.0.15 OpenAlgo Desktop has OpenAlgo web's new design, with the pages in a
**side menu**. Your settings and data are as before. For the menu along the top,
open **System**, **Profile**, the **Theme** tab, and under **Navigation** choose
**Top bar**. **Check for Updates** and **Logout** are in the account menu: your
initial, at the top right.

### How do I know whether my orders are real?

Look at the badge at the top right. **Live** means your orders go to your
broker. **Analyze** means they go to the sandbox, and the window is then dark
petrol blue with a striped tape along the top edge. See
[First Run and Broker Login](first-run-and-broker-login.md).

### Can OpenAlgo send me alerts?

Yes, to Telegram, WhatsApp, Slack and Discord (Slack and Discord from 1.0.8).
Set them up in **Automate**, **Alerts**.

### Is the API the same as OpenAlgo web's?

Yes, field for field: the same endpoints under `/api/v1`, the same requests,
responses and error messages. The API key goes in the JSON body. Everything in
the [API Documentation](../api-documentation/v1/README.md) applies.

### What are the rate limits?

Fixed in the app, the same as OpenAlgo web's defaults, and from version 1.0.3
each endpoint is counted on its own:

| Limit | Endpoints |
| --- | --- |
| 10 per second | Order placing, modifying and cancelling endpoints (`/placeorder`, `/placesmartorder`, `/modifyorder`, `/cancelorder`, `/optionsorder`, `/optionsmultiorder` and the GTT endpoints) |
| 30 per minute | `/optiongreeks`, `/sectorrotation`, `/whatsapp/notify`, `/slack/notify`, `/discord/notify` and most `/telegram/*` endpoints |
| 5 per minute | `/telegram/broadcast` |
| 100 per second | Every other `/api/v1` endpoint |

Each strategy or Flow webhook caller can send 100 alerts a minute.

OpenAlgo also paces orders to your broker at the broker's own limit. A request
whose turn would be more than 10 seconds away is answered at once with 429 and
is not sent.

### Does the desktop support IP allowlisting?

A strategy webhook can carry an IP allowlist, which matches devices on your
network. The Security dashboard (**System**, **Logs**, **Security Logs**) bans
single addresses, and can ban
automatically after too many invalid keys. Callers through a tunnel share one
identity, so protect webhooks with their secret address.

### Can I backtest?

OpenScript strategies backtest in the charting terminal (**Terminals**,
**Trading**), over
history from your broker. The pandas backtesters of OpenAlgo web (Portfolio
Backtester, SIP Backtester, Portfolio Analyzer) are not in the desktop.

### Can I connect Claude or another AI assistant?

Yes, through the MCP server. Create a token in **System**, **API Key**, under
**AI clients (MCP)**, with **Read only** or **Read and place orders** access; the card shows a ready-made
configuration for Claude Desktop. The token is shown only once.

### Does it use my computer's keychain?

No. Your keys are locked with your OpenAlgo password inside the data folder.
See [Data, Security and Backups](data-security-and-backups.md).

### I forgot my password. Can it be recovered?

No. **Forgot password?** on the sign-in page, in the OpenAlgo Desktop window,
sets a new one. You then enter your broker keys again and copy the new API key
into your tools. If you used the built-in ngrok tunnel or Flow webhooks, their
alerts stop until you paste the ngrok authtoken again and give each Flow webhook
a new secret. Two-factor sign-in, Telegram, WhatsApp, Slack, Discord, the
Agent's model keys and your phones and TVs are set up again too. See
[If you forget your password](data-security-and-backups.md#if-you-forget-your-password).

### I am moving from OpenAlgo web. What carries over?

Your broker apps (same redirect URL `http://127.0.0.1:5000/<broker>/callback`),
your scripts and tool settings (same addresses), and your TradingView alert
messages. You create a new account in the desktop, enter your broker keys in
**Broker Configuration**, and copy the desktop's new API key into your tools.

Nothing is imported from an OpenAlgo web database. Set these up again in the
desktop:

* Strategies (each gets a new webhook URL; update your TradingView alerts)
* Chartink strategies and their webhook URLs
* Flow workflows: export each from the web and import it here ([how](flow-and-agent.md#move-a-workflow-from-openalgo-web)); each gets a new webhook URL and secret
* Telegram bot token, WhatsApp pairing, Slack and Discord webhooks
* Sandbox capital and settings (the sandbox starts fresh at 1 crore)
* Historify data (download it again from the Historify page)

## Getting help

* [GitHub Issues](https://github.com/marketcalls/openalgo-desktop/issues) for bugs, with your system, the OpenAlgo Desktop version and what you saw
* [Community Support](../community-support.md) for questions

## Are Flow and the Agent available?

Yes. Flow is included from Desktop 1.0.5, and the desktop includes the Agent
and chart Assistant. Update an older installation before looking for Flow.
[Flow and the Agent](flow-and-agent.md) explains the workflows and boundaries.
The Python Strategy Host and pandas portfolio/SIP backtesters remain web features.
