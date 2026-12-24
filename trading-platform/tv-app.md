# TV App

**OpenAlgo TV** puts your OpenAlgo charts on the big screen. It is an app for
Android TV and Google TV, driven by the TV remote, that connects to the OpenAlgo
server you already run. It signs in with **device sign-in**: a short code that
you approve on your OpenAlgo web, so no API key is typed or stored on the TV. It
is **charting only**: it cannot place, modify or cancel an order.

* Repository: [marketcalls/openalgo-tv](https://github.com/marketcalls/openalgo-tv)
* Latest release: [0.1.2](https://github.com/marketcalls/openalgo-tv/releases/tag/v0.1.2) (8 December 2026), an Android TV APK. Google is reviewing the app for Google Play; until the Play Store on your TV finds **OpenAlgo TV**, install the APK.
* Works with OpenAlgo 2.0.3.7 or later, with device sign-in turned on. Your web watchlists on the TV need 2.0.3.9 or later.
* Licence: AGPL-3.0

<figure><img src="../.gitbook/assets/openalgo-ui-tv-chart.png" alt="OpenAlgo TV showing four live charts in a two by two grid, INFY daily and HDFCBANK, TCS and RELIANCE at 15 minutes, with the top bar for symbol, interval, chart type, indicators, layout and settings, and the bottom row for watchlist, option chain, zoom, reset view and grid lines"><figcaption><p>Your OpenAlgo web layout on the TV, up to four charts</p></figcaption></figure>

Version 0.1.2 is 0.1.1's app, built for Google Play as well as GitHub. Nothing
changes on the TV or the server.

Version 0.1.1 builds and repairs candles as OpenAlgo web's `/trading` chart
does, so a dropped feed or a TV that went to sleep leaves no gap. It also fixed
new charts ignoring **Grid lines: Off**, and **Down** from the top bar not
returning to the chart you were on.

Version 0.1.0 was the first release: sign-in with a code, your web chart layout,
your web watchlists with market depth, and the option chain.

***

## What It Does

### Your chart, from OpenAlgo web

* **Your `/trading` layout**, up to four charts in their grid, each with its symbol, interval, chart type, indicators, OpenScript studies, chart settings and drawings, with live prices. A web layout of six or eight charts shows its first four, and says so.
* **One way, from the web.** The TV reads your web setup each time the app opens and writes nothing back. What you change on the TV (a symbol, an interval, a chart type, an indicator, the layout) stays on the TV until you choose **Sync now**, which puts the web's setup back.
* **Indicators:** all 113 built-in indicators of openalgo-charts and your OpenScript studies, added, removed and set from the remote. 17 chart types.
* **Layouts:** **Web layout**, **1 x 1**, **2 side by side**, **2 stacked**, **1 + 2** and **2 x 2**.
* **Symbol search:** type a symbol with the TV keyboard and open it in any chart.
* **Live prices** over OpenAlgo's WebSocket, and from polling when the WebSocket cannot be reached. Candles are built as the web's chart builds them, and missed candles are filled in from OpenAlgo's history.
* **The screen stays awake** while a chart, the watchlist or the option chain shows.

### The remote

* The arrows move between charts, and **OK** enters one: **Left** and **Right** scroll in time, **Up** and **Down** zoom, and **Back** leaves it.
* Inside a chart, **OK** (or **Menu**) opens its menu: Symbol, Interval, Chart type, Indicators, Full screen, Reset view and Sync now.
* **Up** from the top charts reaches the top bar: symbol, interval, chart type, **Indicators**, **Layout** and **Settings**.
* **Down** from the bottom charts reaches the bottom row: **Watchlist**, **Option chain**, **Zoom in**, **Zoom out**, **Reset view** and **Grid lines**.
* **Play/Pause**, where the remote has it, makes the focused chart full screen and back.
* A line at the bottom of every screen says what the keys do there.

### Watchlist

<figure><img src="../.gitbook/assets/openalgo-ui-tv-watchlist.png" alt="OpenAlgo TV watchlist from OpenAlgo web: six live tiles for RELIANCE, HDFCBANK, INFY, TCS, ICICIBANK and SBIN, and a market depth panel for RELIANCE with five bid and ask levels, buy and sell totals, open, high, low, previous close, volume and average price"><figcaption><p>Your web watchlist as live tiles, with market depth for the tile you are on</p></figcaption></figure>

* **Your OpenAlgo web watchlists**, in their order, as live tiles: price, the day's change and the day's low-to-high bar. On OpenAlgo 2.0.3.8 and older the TV shows a default list and says to update.
* **A market depth panel** follows the tile you are on: 5 bid and 5 ask levels, buy and sell totals, open, high, low, previous close, volume, average price, and circuit limits when your broker sends them.
* **OK** on a tile opens that symbol in the chart you were last on.

### Option chain

<figure><img src="../.gitbook/assets/openalgo-ui-tv-option-chain.png" alt="OpenAlgo TV option chain for INFY with expiries 29 Dec, 25 Jan and 23 Feb, calls and puts showing OI, IV, change and LTP around the spot, in-the-money halves shaded and the ATM strike marked"><figcaption><p>The option chain, with prices or Greeks</p></figcaption></figure>

* **For the chart's underlying** (or NIFTY): the expiries, nearest first, and 21 strikes around the ATM with the spot.
* **View: Prices** shows LTP, change, IV and OI; **View: Greeks** shows Delta, Gamma, Theta and Vega. In-the-money halves are shaded and the ATM strike is marked.
* **Underlying** offers the index underlyings, your watchlist's underlyings and a search. **OK** on a leg opens that contract in a chart.

### Settings

Your server and its OpenAlgo version, the app's version, the theme (dark or
light), when your chart setup last synced, with **Sync now**, and **Sign out**,
which signs the TV out on your server too.

### Known limits

* **Up to four charts.** A web layout with more shows its first four.
* **Drawings are shown, not made.** They come from OpenAlgo web.
* **Custom JavaScript indicators** stay on OpenAlgo web: no device gets them.
* **Nothing goes back to OpenAlgo web.** Chart changes stay on the TV, and the watchlists are read-only.
* **No timed sync.** Web changes reach the TV when the app opens, or when you choose **Sync now**.
* **The option chain's IV and Greeks are your server's**, from its latest read.
* **Search is typed.** The app holds no microphone permission.
* **The APK has no update check.** New releases appear on the [Releases page](https://github.com/marketcalls/openalgo-tv/releases); the Google Play install is kept up to date by Play.
* **Made for TVs.** It is not for phones or tablets; use [OpenAlgo Mobile](mobile-app.md) there. x86 TVs and Apple TV are not supported, and Fire TV is untested.

***

## Prerequisites

* **OpenAlgo 2.0.3.7 or later**, logged in to your broker. **2.0.3.9 or later** shows your web watchlists on the TV. Install or update it from [Getting Started](../getting-started/README.md).
* **Device sign-in turned on** in OpenAlgo web under **Admin**, **Device sign-in**. It is off on every install. OpenAlgo needs no restart, and there is nothing to add to `.env`. See [Turn On Device Sign-in](../new-features/device-sign-in/turn-on-device-sign-in.md).
* **An API key on your OpenAlgo account** (the web's API Key page). Signed-in devices use it on the server and never see it.
* **An Android TV or Google TV** on Android TV 10 or later, with an ARM processor (32-bit or 64-bit) and **Android System WebView 120 or later**. The app does not check the WebView's version: on the TV, **Settings**, **Apps**, **Android System WebView** shows it (on some TVs under **See all apps**, then **Show system apps**), and the Play Store updates it.
* A TV that can reach your server (see [Connecting](#connecting)).

***

## Install

**From Google Play:** once Google Play lists it, open the Play Store on the TV
(on Google TV, search from the **Apps** tab), find **OpenAlgo TV** and install
it. No computer is needed, and Play keeps it up to date. Google Play offers it
to Android TV and Google TV devices only.

**From GitHub,** with a computer on the same network as the TV and `adb`:

1. **Get adb** on the computer: download [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools), unzip it, and put its `platform-tools` folder on your PATH. Download **`openalgo-tv-0.1.2.apk`** from the [release page](https://github.com/marketcalls/openalgo-tv/releases/tag/v0.1.2) too.
2. **Find the TV's IP address:** on the TV, **Settings**, **Network & Internet** (**Network** on older TVs), then the network the TV is on, such as `192.168.1.20`.
3. **Turn on USB debugging** on the TV, once:
   * **Settings has Device Preferences:** **Settings**, **Device Preferences**, **About**: press **Build** seven times. Then **Settings**, **Device Preferences**, **Developer options**: turn on **USB debugging**.
   * **Settings has System:** **Settings**, **System**, **About**: press **Android TV OS build** seven times. Then **Settings**, **System**, **Developer options**: turn on **USB debugging**.

   Some TVs also need **Network debugging** turned on in Developer options.
4. On the computer, run `adb connect <tv-ip>:5555` and accept **Allow debugging?** on the TV. If the first connect prints `failed to authenticate`, accept on the TV and run it again.
5. In the folder that holds the APK, run `adb -s <tv-ip>:5555 install openalgo-tv-0.1.2.apk`. It ends with `Success`.
6. Open **OpenAlgo TV** from the TV's home screen.

**Check the download.** The release page lists **`openalgo-tv-0.1.2.apk.sha256`**. Put both files in one folder and run `shasum -a 256 -c openalgo-tv-0.1.2.apk.sha256` (macOS) or `sha256sum -c openalgo-tv-0.1.2.apk.sha256` (Linux). The APK's SHA-256 is:

```
1e3300767db577cc9ba19f0ecce7e190d344265092b5cc19a3477e22bddbccdc
```

The APK is signed with the OpenAlgo release key, the same key as
[OpenAlgo Mobile](mobile-app.md). Its signing certificate's SHA-256 is
`FB:E5:0D:99:DA:AF:51:9C:A4:D6:68:60:98:A6:70:89:1D:3E:CE:51:2E:13:44:12:27:30:F3:B8:0E:10:63:55`;
`apksigner verify --print-certs openalgo-tv-0.1.2.apk` prints it, without the
colons. The Google Play install is signed with the same key, so the APK and
the Play install update each other.

If the install fails with `INSTALL_FAILED_UPDATE_INCOMPATIBLE`, the TV has a
test build signed with another key: follow "Coming from a CI build" in
[the 0.1.0 notes](https://github.com/marketcalls/openalgo-tv/blob/v0.1.0/docs/releases/v0.1.0.md#coming-from-a-ci-build).

***

## Connecting

1. Open **OpenAlgo TV** and enter your server's address with the TV keyboard. The field starts with `http://192.168.`: finish it with your PC's address, such as `http://192.168.1.10:5000`, or clear it for an https domain. Never `127.0.0.1` or `localhost`: on the TV, that is the TV itself.
2. The TV shows a short code and a QR code.
3. On your OpenAlgo web, open `/device` (or scan the QR code with your phone), check that the code matches, tick **Market data** and **Charts**, and approve. The TV never asks for Account or Trading.
4. The TV loads your chart setup and watchlists and opens your chart. From then on it opens straight to the chart.

If the TV says **Device sign-in is turned off on this server**, turn it on
under **Admin**, **Device sign-in**, then select **Check again**. For the
approval steps, see
[Device Sign-in (Mobile and TV Apps)](../new-features/device-sign-in/README.md).

**Address rules:**

* **A domain (https)** for any server on the internet. Plain http is for home-network addresses only.
* **A local network address (http)**, such as `http://192.168.1.20:5000`, for a server at home. On the server, set `FLASK_HOST_IP='0.0.0.0'` and `WEBSOCKET_HOST='0.0.0.0'` in `.env` and restart OpenAlgo. Reserve that address for the PC in your router (a DHCP reservation): the TV keeps the address it signed in with.
* **Behind nginx, Cloudflare or another proxy**, let `/.well-known/openalgo-device` and `/oauth/device/` through to OpenAlgo.

**OpenAlgo Desktop** has device sign-in from version 1.0.11, off until you turn
it on: see
[Network Access and OpenAlgo Mobile](../openalgo-desktop/network-access-and-openalgo-mobile.md).
We have not yet tried the released TV app with it.

***

## Upgrading

0.1.2 is signed with the same key as 0.1.1 and 0.1.0 and installs over either:

* **From GitHub:** run `adb connect <tv-ip>:5555`, then `adb -s <tv-ip>:5555 install -r openalgo-tv-0.1.2.apk`.
* **From Google Play:** once Play lists the app, it offers the next release as an update over the APK.

Either way the TV **stays signed in** with no new code, and keeps its chart
changes, its theme and its **Grid lines** choice. Nothing changes on your server.

***

## Security Model

* **No API key on the TV.** Its sign-in lives only in the Android Keystore, and never reaches the chart page, a log or a backup.
* **Charting only.** The TV asks for Market data and Charts, never Account or Trading, and shows no control that could place an order.
* The TV shows on OpenAlgo web's **Connected devices** page as OpenAlgo TV and the TV's model. Signing it out there stops it at once. **Sign out** in the TV's Settings does the same, and deletes the TV's copy of your chart setup and watchlists.
* **Lost, sold or given away a TV?** Sign it out on **Connected devices**. Changing your OpenAlgo password also signs out every device. See [Connected Devices](../new-features/device-sign-in/connected-devices.md).
* A sign-in ends when it goes unused for 30 days; you then sign in again with a code.

***

## Related

* [Mobile App](mobile-app.md), the OpenAlgo app for Android phones
* [Device Sign-in (Mobile and TV Apps)](../new-features/device-sign-in/README.md) for the code sign-in the TV uses
* [Chart Sync for Phone and TV](../new-features/chart-sync.md) for the chart setup and watchlists the TV reads
* [Mini FOSS Universe](../mini-foss-universe.md) for the rest of the ecosystem
* [Getting Started](../getting-started/README.md) to set up the server the TV connects to
