# Mobile App

**OpenAlgo Mobile** is the OpenAlgo app for Android phones. It connects to the
OpenAlgo server you already run and signs in with **device sign-in**: a short
code that you approve on your OpenAlgo web, so the phone never holds your API
key. It is a **frontend only** application: it holds no broker credentials of
its own, stores no data centrally, and talks only to your server.

* Repository: [marketcalls/openalgo-mobile](https://github.com/marketcalls/openalgo-mobile)
* Latest release: [0.5.1](https://github.com/marketcalls/openalgo-mobile/releases/tag/v0.5.1) (8 December 2026), on [Google Play](https://play.google.com/store/apps/details?id=in.openalgo.mobile) and as an Android APK. Both are signed with the same key, so either one updates the other.
* Built with React Native and Expo for Android and iPhone. The iPhone build is not distributed yet.
* Works with OpenAlgo 2.0.3.7 or later, with device sign-in turned on. OpenAlgo Desktop is recognised but cannot sign in yet: see [OpenAlgo Desktop](#openalgo-desktop).
* Licence: AGPL-3.0

Version 0.5.1 keeps a zoom on a Tools chart while live prices redraw it,
lists NSE commodities (NCO) on the Tools pages and the Option Chain for
brokers that offer them, such as Zerodha, shows three full levels of market
depth at half height, and gives the Tools pages Indian number and date
formats. If you use 0.5.0, 0.4.0, 0.3.0 or 0.2.0, see
[Upgrading from 0.5.0](#upgrading-from-0.5.0).

Version 0.5.0 opened every chart on its latest candles at a size you can
read, showed a candle's values with a tap, added custom intervals and **Bar
replay**, let you zoom every chart on the Tools pages, and reworked screens
across the app for light and dark themes and for a phone signed in without
Trading.

Version 0.4.0 filled the candles a chart missed as soon as the live feed was
back, built its candles as OpenAlgo web's chart does, added **Account**,
**Privacy policy**, and kept the app's data out of Android backups and
phone-to-phone transfers.

Version 0.3.0 made the chart use the whole screen, gave symbol search category
tabs and a watchlist toggle on each row, and moved the chart's one-tap quantity
to **Account**.

Version 0.2.0 added a Kite-style watchlist and instrument sheet, GTT, the chart
with your OpenAlgo web chart setup, the Option Chain and 18 tools, and replaced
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
| **Symbol search** | Category tabs (**All**, **Stocks**, **Futures**, **Options**, **Indices**, **Commodities**, **Currency**) filter one search on the phone, so switching tabs asks your server nothing new. An instrument can be in two tabs: an MCX future is in Futures and Commodities. A toggle on each row adds the instrument to your current watchlist (a plus) or removes it (a tick) there and then; when the list is full, search says "This list is full". Tapping the row itself does what it did before. From the chart's symbol, a pick changes that chart in place |

### Trading

| Feature | Description |
| --- | --- |
| **Order ticket** | Opens on LIMIT at the last price. A one-time notice appears before your first LIVE order |
| **Review before every order** | The review shows whether your server is in **LIVE** or **ANALYZE** mode, and the app checks the mode again just before sending |
| **GTT** | A single trigger, or OCO (target and stop-loss), with a review that shows LIVE or ANALYZE. **Orders** has a **GTT** segment with status, modify and cancel. The app offers GTT where your server and broker support it |
| **One-tap chart trading** | Off by default (**Account**, **One-tap trading**). When it is on, BUY and SELL on the chart send a MARKET order at once, with no review, in the product you set for each segment. BUY and SELL use the quantity set in **Account**, **One-tap trading** for the segment: shares on equity, lots on a derivative exchange. With one-tap off, the order ticket opens with that quantity, to change there |
| **Live orders** | They no longer ask for a fingerprint or face check. The review, the mode check and the app lock stay |
| **LIVE/ANALYZE mode** | The switch is on OpenAlgo web. A signed-in phone shows the mode but does not change it |
| **View only** | A phone signed in without the **Trading** permission shows **View only**, and every order control (the ticket, the instrument sheet, positions, holdings, orders, GTT, the option chain, Arbitrage and Strategy Builder) is disabled with the reason. Sign in again with Trading ticked to trade |

### Chart

* The OpenAlgo chart with its standard indicators, drawings, intervals and chart types, and it **fills the screen**, from the top of the screen down to one bar at the bottom.
* **The price line** over the plot's top left: **Back**, the instrument, the last price and the day's change, green when it is up and red when it is down. Small chips follow: **LIVE** or **ANALYZE** once the app knows your server's mode, and **One-tap** (with its product, such as **One-tap · MIS**) while one-tap is on. The chips only show: one-tap is still switched in **Account**, **One-tap trading**. Only Back takes a touch; a pan, a pinch or a long press that starts on the line is the chart's.
* **The bar** at the bottom: **symbol · interval**, **Draw**, **Indicators**, **BUY**, **SELL** and **More**.
  * Tap the **symbol** to search for another one: your pick changes this chart in place.
  * Tap the **interval** for the interval sheet.
  * On a phone under 400 dp wide, or with large text, Draw, Indicators and More show as icons. BUY and SELL always keep their words, and nothing in the bar scrolls sideways.
* **The interval sheet** has date ranges `1D 5D 1M 3M 6M YTD 1Y 5Y All` across its top; **Favourites** (your OpenAlgo web chart's interval favourites when chart sync is on, otherwise 1 minute, 5 minutes, 15 minutes, 1 hour and 1 day); and every interval your server offers, grouped as Seconds, Minutes, Hours, Days, Weeks and Months. A star on any interval adds it to Favourites or takes it off. Stars are kept only while the app is open.
* **Draw** shows the drawing tools. They stay out until you press **Draw** again, so a line you just drew can still be undone.
* **Indicators** opens the chart's indicator picker.
* **More** holds the **chart type** (the current one ticked), the chart's **Settings**, **Objects** and **Go to date**, **Market depth** for anything tradeable, and the chart setup line.
* **The chart opens on its latest candles**, at 8 px a candle (about 45 on a phone), for every symbol and interval, whatever view OpenAlgo web or an earlier visit left. Your studies, settings, chart type and drawings still come from OpenAlgo web.
* **Tap a candle** to mark it and read its date and time, open, high, low, close and volume; your studies' legends show that candle too. Tap it again to hide it.
* **Back to the latest candles:** once the newest candle is off the right edge, a round button at the bottom right brings it back at the same zoom.
* **Custom intervals:** at the bottom of the interval sheet, **Add custom interval** takes a number and a unit (minutes, hours, days, weeks or months). The phone builds it from your server's own intervals in the exchange's session, as OpenAlgo web's `/trading` does: 7 minutes from 1-minute candles, 2 hours from hourly, 3 days from daily. Custom intervals saved on OpenAlgo web show too. The interval sheet ticks the chart's interval.
* **Bar replay:** **More**, **Bar replay**, then tap a candle (or start from the first candle, or jump to a date and time). The chart shows the session as it stood at that candle and plays it forward at ¼x to 30x, with step, scrub and a speed control in the bottom bar. Live prices and BUY and SELL pause during replay; Android's back button leaves it.
* **The time left in the bar** shows on the price scale, under the last price.
* **BUY and SELL** show only on a chart that is ready, for an instrument that takes orders (never an index). With one-tap off, the order ticket opens on LIMIT at the last price. With one-tap on, a MARKET order goes at once, with no review. Two taps less than 120 ms apart count as one. The quantity comes from **Account**, **One-tap trading**; the chart no longer has a lots chip.
* Your open orders and positions are drawn on the chart. Long-press a price to start an order there.
* The first load of a chart reaches back as far as OpenAlgo web's: 60 days at 15 minutes, 180 days at an hour and 3 years on daily, so long studies such as HalfTrend and EMA 200 draw across the chart.
* **Candles are built as OpenAlgo web's `/trading` chart builds them.** Each price goes on the candle of its own trade time, every price counts (so a candle keeps brief spikes), and candles follow the exchange's session from your server's market calendar: NSE hourly candles open at 09:15, 10:15 and so on, and a price in NSE's pre-open opens no candle. The forming candle's volume comes from OpenAlgo's history. Daily, weekly and monthly candles come from OpenAlgo's history and are not built on the phone.
* **Missed candles are filled at once.** When the live feed drops and comes back, or you return to the chart from another screen, the background or a phone asleep, the chart asks OpenAlgo for its last candles and fills any it missed. While it is in front it also refreshes them every 30 seconds, and checks each candle against OpenAlgo's history 2.5 seconds after it closes. With another screen over the chart, or the app in the background, the chart makes no requests.
* **Chart sync.** With the **Charts** permission, the phone reads the chart setup saved on the OpenAlgo web's `/trading` each time the app opens: the studies and their settings, the chart settings and the drawings, OpenScript studies included. It only reads: nothing on the phone is written back to the web. A study added or a line drawn on the phone lasts until the app is opened again. **More** has the chart setup line, "Chart setup comes from OpenAlgo web"; tap it to see anything the phone left out, and why. Custom JavaScript indicators stay on the web. See [Chart Sync for Phone and TV](../new-features/chart-sync.md).

### Option Chain and tools

* **Option Chain:** a native chain with live prices, a Greeks view (IV, delta, gamma, theta and vega), and BUY or SELL from any strike.
* **18 tools** in the **Tools** tab:
  * **Option chain and trading:** Option Chain, Arbitrage, Strategy Builder, Strategy Portfolio
  * **Options analytics:** OI Tracker, OI Range, Max Pain, IV Smile, GEX Dashboard, Gamma Density, Strike Profile, Vol Surface, Option Greeks, Straddle Chart
  * **Portfolio and research:** Portfolio Backtester, SIP Backtester, Portfolio Analyzer, Sector Rotation
* The tools are OpenAlgo web's own pages. The phone computes their figures itself from your server's market data, the way OpenAlgo computes them for the web; the four Portfolio and research tools run on your server.
* Baskets from Strategy Builder and Arbitrage, and any order a tool sends, go through the app's review first, one send per tap.
* **Strategy Portfolio** keeps the strategies you save from Strategy Builder on this phone.
* **Zoom on every tool chart:** pinch with two fingers, drag sideways to move along a zoomed chart, and double tap to see it whole; or use the zoom in, zoom out and reset buttons above the chart. A swipe up or down still scrolls the page. Tap a bar on OI Tracker, OI Range, Max Pain or GEX and its box names the strike.

### Backup and the app

* **Backup** holds your watchlists, chart drawings and strategies. It never contains your sign-in or server address.
* **No app data in Android backups or phone transfers.** The app's data stays out of cloud backup and out of the transfer when you move to a new phone. On a new phone, install the app and sign in to your server again; to take your watchlists, chart drawings and strategies with you, use **Account**, **Back up and restore**.
* **Privacy policy:** **Account**, **Privacy policy** opens [openalgo.in/privacy](https://openalgo.in/privacy) in your browser.
* **Update check:** once a day the APK from GitHub asks GitHub Releases whether a newer version is out. Nothing about you or your server is sent. Turn it off with **Check for app updates** on the **Account** screen. The Google Play build has no update check: Play keeps it up to date.
* A short **Before you start** screen explains what the app is before setup. It stays in Help.

### Known limits

* The app is portrait only.
* A tap shows one candle's values; there is no crosshair to drag across candles yet. Bar replay covers the candles the chart has loaded: scroll back first to replay older ones.
* While the app polls for prices (OpenAlgo's live feed unreachable, or a tunnel that carries only the web port), the forming candle moves with each polled price, every 2 to 5 seconds, on the candle of the time the phone received it. The candles before it are repaired from history as usual.
* Search shows the server's first 500 matches, and each tab lists its first 100 of them. For a short query the 500 can all be in other categories, so a tab can be empty: type more of the name. An instrument on an exchange no tab names (such as CRYPTO, NCDEX or GLOBAL_INDEX) is under **All**.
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

**From Google Play:** install [OpenAlgo](https://play.google.com/store/apps/details?id=in.openalgo.mobile) and open it. Play keeps it up to date.

**From GitHub:**

1. Download **`openalgo-mobile-0.5.1.apk`** from the [release page](https://github.com/marketcalls/openalgo-mobile/releases/tag/v0.5.1).
2. Open it on your phone and allow your browser or file manager to install apps.
3. Open **OpenAlgo**.

**Check the download.** The release page lists **`openalgo-mobile-0.5.1.apk.sha256`**. Put both files in one folder and run `shasum -a 256 -c openalgo-mobile-0.5.1.apk.sha256` (macOS) or `sha256sum -c openalgo-mobile-0.5.1.apk.sha256` (Linux). The APK's SHA-256 is:

```
f580a6fdcce83503a6284ddf4a7ae98647fe5da99ad87caf0a30ac97de7560a0
```

The APK is signed with the same key as every release since 0.1.0. Its signing certificate's
SHA-256 is
`FB:E5:0D:99:DA:AF:51:9C:A4:D6:68:60:98:A6:70:89:1D:3E:CE:51:2E:13:44:12:27:30:F3:B8:0E:10:63:55`;
`apksigner verify --print-certs openalgo-mobile-0.5.1.apk` prints it, without
the colons. Later releases are signed with the same key and install over this
one, and the Google Play build is signed with it too.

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

## Upgrading from 0.5.0

0.5.1 is signed with the same key, so it **installs over 0.5.0**. Download
**`openalgo-mobile-0.5.1.apk`** and open it, or let Google Play update the app:

* **You stay signed in.** There is no new code to approve.
* **Your watchlists, chart drawings and settings are kept**, One-tap trading's included.
* Nothing changes on your server.

From 0.4.0, 0.3.0 or 0.2.0 it installs the same way. From 0.1.0, 0.5.1 installs over it as
0.2.0 does: see [Upgrading from 0.1.0](#upgrading-from-0.1.0).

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
* [TV App](tv-app.md), your OpenAlgo charts on an Android TV
* [Chrome Extension](chrome-extension.md) for browser-based order entry
* [Mini FOSS Universe](../mini-foss-universe.md) for the rest of the ecosystem
* [Getting Started](../getting-started/README.md) to set up the server the app connects to
