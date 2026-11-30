# Mobile App

**OpenAlgo Mobile** is the OpenAlgo app for Android phones. It connects to the
OpenAlgo server you already run and signs in with **device sign-in**: a short
code that you approve on your OpenAlgo web, so the phone never holds your API
key. It is a **frontend only** application: it holds no broker credentials of
its own, stores no data centrally, and talks only to your server.

* Repository: [marketcalls/openalgo-mobile](https://github.com/marketcalls/openalgo-mobile)
* Latest release: [0.2.0](https://github.com/marketcalls/openalgo-mobile/releases/tag/v0.2.0) (30 November 2026), an Android APK
* Built with React Native and Expo for Android and iPhone. The iPhone build is not distributed yet.
* Works with OpenAlgo 2.0.3.7 or later, with device sign-in turned on. OpenAlgo Desktop is recognised but cannot sign in yet: see [OpenAlgo Desktop](#openalgo-desktop).
* Licence: AGPL-3.0

Version 0.2.0 adds a Kite-style watchlist and instrument sheet, GTT, the chart
with your OpenAlgo web chart setup, the Option Chain and 18 tools. It replaces
API key sign-in with device sign-in. If you use 0.1.0, see
[Upgrading from 0.1.0](#upgrading-from-0.1.0).

***

## What It Does

### Market data

| Feature | Description |
| --- | --- |
| **Watchlists** | Your lists as tabs, with a **Search & add** bar that shows the list's count. Sort as added, A to Z, % change, LTP or exchange; group symbols inside a list. Each row shows the symbol and exchange, the LTP and the day's change, and a marker with the quantity when you hold the symbol or have a position in it. The lists are kept on your phone |
| **Instrument sheet** | Tap a row for a sheet you can drag up, with large **BUY** and **SELL**, **View chart**, **Option chain**, **Create GTT**, market depth and the quote details |
| **Index strip** | Stays above the lists, and can be collapsed |

### Trading

| Feature | Description |
| --- | --- |
| **Order ticket** | Opens on LIMIT at the last price. A one-time notice appears before your first LIVE order |
| **Review before every order** | The review shows whether your server is in **LIVE** or **ANALYZE** mode, and the app checks the mode again just before sending |
| **GTT** | A single trigger, or OCO (target and stop-loss), with a review that shows LIVE or ANALYZE. **Orders** has a **GTT** segment with status, modify and cancel. The app offers GTT where your server and broker support it |
| **One-tap chart trading** | Off by default (**Account**, **One-tap trading**). When it is on, BUY and SELL on the chart send a MARKET order at once, with no review, in the product and quantity you set for each segment |
| **Live orders** | They no longer ask for a fingerprint or face check. The review, the mode check and the app lock stay |
| **LIVE/ANALYZE mode** | The switch is on OpenAlgo web. A signed-in phone shows the mode but does not change it |

### Chart

* The OpenAlgo chart with its standard indicators, drawings, intervals and chart types.
* Your open orders and positions are drawn on the chart. Long-press a price to start an order there.
* **Chart sync.** With the **Charts** permission, the phone reads the chart setup saved on the OpenAlgo web's `/trading` each time the app opens: the studies and their settings, the chart settings and the drawings, OpenScript studies included. It only reads: nothing on the phone is written back to the web. A study added or a line drawn on the phone lasts until the app is opened again. A line under the chart's header says "Chart setup comes from OpenAlgo web"; tap it to see anything the phone left out, and why. Custom JavaScript indicators stay on the web. See [Chart Sync for Phone and TV](../new-features/chart-sync.md).

### Option Chain and tools

* **Option Chain:** a native chain with live prices, a Greeks view (IV, delta, gamma, theta and vega), and BUY or SELL from any strike.
* **18 tools** in the **Tools** tab:
  * **Option chain and trading:** Option Chain, Arbitrage, Strategy Builder, Strategy Portfolio
  * **Options analytics:** OI Tracker, OI Range, Max Pain, IV Smile, GEX Dashboard, Gamma Density, Strike Profile, Vol Surface, Option Greeks, Straddle Chart
  * **Portfolio and research:** Portfolio Backtester, SIP Backtester, Portfolio Analyzer, Sector Rotation
* The tools are OpenAlgo web's own pages. The phone computes their figures itself from your server's market data, the way OpenAlgo computes them for the web; the four Portfolio and research tools run on your server.
* Baskets from Strategy Builder and Arbitrage, and any order a tool sends, go through the app's review first, one send per tap.
* **Strategy Portfolio** keeps the strategies you save from Strategy Builder on this phone.

### Backup and the app

* **Backup** holds your watchlists, chart drawings and strategies. It never contains your sign-in or server address.
* **Update check:** once a day the app asks GitHub Releases whether a newer version is out. Nothing about you or your server is sent. Turn it off with **Check for app updates** on the **Account** screen.
* A short **Before you start** screen explains what the app is before setup. It stays in Help.

### Known limits

* Watchlists from OpenAlgo web are not in the app. The app's watchlists are kept on the phone (and in Backup).
* Strategies saved on OpenAlgo web do not appear in Strategy Portfolio, which holds the strategies saved on this phone.
* The Action Center is not in the app. In Semi-Auto mode the app says when an order waits for approval and opens the web Action Center in your browser.
* Vol Surface opens as a heatmap on a phone. The **Map | 3D** switch in its header shows the 3D surface where the phone's WebView supports it.
* Portfolio Backtester and SIP Backtester need OpenAlgo web. OpenAlgo Desktop does not have them.
* OI Profile and Straddle PnL are on OpenAlgo web only.
* Push notifications are not in this release, and an iPhone build is not distributed yet.

***

## Prerequisites

* **OpenAlgo 2.0.3.7 or later**, logged in to your broker. 2.0.3.8 or later is recommended: it closes a sign-in gap over HTTPS and shows device sign-in events on the web's Diagnostics. A server whose device sign-in answers is accepted whatever version it names; an older server gets "Update OpenAlgo to 2.0.3.7 or later". Install or update it from [Getting Started](../getting-started/README.md).
* **Device sign-in turned on** in OpenAlgo web under **Admin**, **Device sign-in**. It is off on every install. OpenAlgo needs no restart, and there is nothing to add to `.env`. See [Turn On Device Sign-in](../new-features/device-sign-in/turn-on-device-sign-in.md).
* **An API key on your OpenAlgo account** (the web's API Key page). Signed-in devices use it on the server and never see it.
* A phone that can reach your server (see [Connecting](#connecting)).

The app is a client; it cannot trade on its own. Try it with your server in
**analyzer mode** first.

***

## Install

1. Download **`openalgo-mobile-0.2.0.apk`** from the [release page](https://github.com/marketcalls/openalgo-mobile/releases/tag/v0.2.0).
2. Open it on your phone and allow your browser or file manager to install apps.
3. Open **OpenAlgo**.

**Check the download.** The release page lists **`openalgo-mobile-0.2.0.apk.sha256`**. Put both files in one folder and run `shasum -a 256 -c openalgo-mobile-0.2.0.apk.sha256` (macOS) or `sha256sum -c openalgo-mobile-0.2.0.apk.sha256` (Linux). The APK's SHA-256 is:

```
8a8e261f26306524efb25d8f060a75d4badd81ffa68a33d9492861b16c18f1e0
```

The APK is signed with the same key as 0.1.0. Its signing certificate's
SHA-256 is
`FB:E5:0D:99:DA:AF:51:9C:A4:D6:68:60:98:A6:70:89:1D:3E:CE:51:2E:13:44:12:27:30:F3:B8:0E:10:63:55`;
`apksigner verify --print-certs openalgo-mobile-0.2.0.apk` prints it, without
the colons. Later releases are signed with the same key and install over this
one.

***

## Connecting

1. Open **OpenAlgo**, read **Before you start**, and enter the address you open OpenAlgo with in a browser.
2. Tap **Sign in with this device**. The app shows a short code (such as `BCDF-GHJK`), a QR code and **Open approval page**.
3. On your OpenAlgo web, open `/device` (or tap **Open approval page**, or scan the QR code), check that the code matches, and tick the permissions:
   * **Market data** and **Account**: the app needs both.
   * **Trading**, to place orders from this phone. Without it the phone is view only.
   * **Charts**, for chart sync.
4. Approve. The app tests the live feed and opens your watchlist.

There is no API key to paste. The phone keeps only its own sign-in, in its
secure storage, renews it by itself, and never puts it in a backup or a log.

If the app says **Device sign-in is turned off on this server**, turn it on
under **Admin**, **Device sign-in** (**Open Device sign-in admin** opens that
page), then tap **Check again**. For the approval steps, see
[Device Sign-in (Mobile and TV Apps)](../new-features/device-sign-in/README.md).

**Address rules:**

* **A domain (https)** for any server on the internet. http is allowed only for home-network addresses, with a "Not encrypted" warning.
* **A local network address (http)**, such as `http://192.168.1.20:5000`, for a server at home. On the server, set `FLASK_HOST_IP='0.0.0.0'` and `WEBSOCKET_HOST='0.0.0.0'` in `.env` and restart OpenAlgo.
* **Behind nginx, Cloudflare or another proxy**, let `/.well-known/openalgo-device` and `/oauth/device/` through to OpenAlgo.

### Where your server runs

| Server | What to do |
| --- | --- |
| **A VPS from the OpenAlgo installers** (native or Docker, with nginx and TLS) | Works as is: `https://<your domain>`, live feed `wss://<your domain>/ws` |
| **Docker on a computer at home** (docker-compose or `docker-build.sh`) | Works as is: `http://<the computer's IP address>:5000`, live feed `ws://<address>:8765`, with a "Not encrypted" badge |
| **Docker started with `install/docker-run.sh`** | The app works; for the live feed set `WEBSOCKET_HOST='0.0.0.0'` in `.env` and restart the container |
| **OpenAlgo web installed natively on a computer at home** | It listens only on `127.0.0.1` with the default `.env`. Set `FLASK_HOST_IP='0.0.0.0'` and `WEBSOCKET_HOST='0.0.0.0'`, restart OpenAlgo, and use `http://<the computer's IP address>:5000` in the app |
| **Through the built-in ngrok, a cloudflared quick tunnel or Dev Tunnels** | Works, but prices refresh every few seconds instead of streaming. A named cloudflared tunnel that routes `/ws` to port 8765 streams live: the app's **Setup help** shows the rule |
| **OpenAlgo Desktop** | Recognised, but it cannot sign in yet: see [OpenAlgo Desktop](#openalgo-desktop) |

{% hint style="warning" %}
Over plain http, anyone on the same Wi-Fi can see the traffic between the app
and your server. Use a home-network address only on a network you trust.
Anything you expose to the internet needs https.
{% endhint %}

***

## OpenAlgo Desktop

The app recognises **OpenAlgo Desktop** (the Rust/Tauri engine, versions
1.0.x), from the `product` field of the server's device sign-in discovery or
from a three-part 1.x version. OpenAlgo Desktop has no device sign-in yet, so
the app cannot sign in to it. After you enter its address the app shows its own
**OpenAlgo Desktop** screen:

* "OpenAlgo Desktop does not offer device sign-in yet"
* "This server runs OpenAlgo Desktop 1.0.11. OpenAlgo Mobile signs in only with device sign-in, which is coming in an OpenAlgo Desktop update." (the version shown is the one your server reports)
* "Until then, open `<the address you typed>` in this phone's browser for the full OpenAlgo screens."

Its buttons are **Open in browser**, which opens that address in the phone's
browser, **Check again**, **Change address** and **Setup help**. Signing in
comes with an OpenAlgo Desktop update. To use OpenAlgo Desktop from a phone
meanwhile, see
[Network Access and OpenAlgo Mobile](../openalgo-desktop/network-access-and-openalgo-mobile.md).

***

## Upgrading from 0.1.0

0.2.0 is signed with the same key, so it **installs over 0.1.0**. It keeps your
server address and your app settings (theme and app lock), but not 0.1.0's
sign-in or data:

* **You sign in again, with device sign-in.** 0.1.0 signed in with your API key, which 0.2.0 does not use. The first time you open 0.2.0 it shows **Before you start**, then the server step with your 0.1.0 address filled in. Continue, and sign in with a code as in [Connecting](#connecting).
* **Your 0.1.0 watchlists are not kept.** 0.2.0 starts with its default list (RELIANCE, TCS, INFY, HDFCBANK, ICICIBANK, SBIN and NIFTY).
* **A backup file from 0.1.0 cannot be restored.** 0.2.0 says "This isn't an OpenAlgo Mobile backup file."
* **The API key 0.1.0 saved stays in the phone's secure storage.** 0.2.0 never reads or sends it, and does not delete it. To remove it, uninstall 0.1.0 before you install 0.2.0; you then enter your server address and set the app again.

***

## Security Model

The app follows the same principle as the rest of OpenAlgo: **your broker
credentials never leave your server.**

* The phone holds **no API key and no broker credentials**. It holds its own sign-in, for only the permissions you ticked when you approved it.
* The server uses your API key on the phone's behalf.
* The phone shows on OpenAlgo web's **Connected devices** page. Signing it out there stops it at once, live feed included. On the phone, **Account**, **Sign out of this device** does the same.
* No trading data passes through any third party.

**If you lose your phone**, open **Connected devices** on the OpenAlgo web and
sign the phone out. Your API key and your other apps are not affected. If you
have no web access to hand, changing your OpenAlgo password also signs out
every device. See [Connected Devices](../new-features/device-sign-in/connected-devices.md).

A sign-in ends when it goes unused for 30 days, and its Trading approval lasts
90 days. The app then says the device was signed out and offers **Sign in
again**.

***

## Related

* [Device Sign-in (Mobile and TV Apps)](../new-features/device-sign-in/README.md) for the code sign-in the app uses
* [Chart Sync for Phone and TV](../new-features/chart-sync.md) for the chart setup the app reads from `/trading`
* [Network Access and OpenAlgo Mobile](../openalgo-desktop/network-access-and-openalgo-mobile.md) to use OpenAlgo Desktop from a phone
* [Chrome Extension](chrome-extension.md) for browser-based order entry
* [Mini FOSS Universe](../mini-foss-universe.md) for the rest of the ecosystem
* [Getting Started](../getting-started/README.md) to set up the server the app connects to
