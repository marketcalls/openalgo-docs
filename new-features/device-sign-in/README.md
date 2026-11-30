# Device Sign-in (Mobile and TV Apps)

Device sign-in lets the OpenAlgo mobile app and the OpenAlgo TV app sign in to
your own OpenAlgo server with a short code, instead of you copying your API key
into the app. The app shows a code; you approve it on the OpenAlgo web while
signed in, and tick what that device may do. The device never learns your API
key, every device is listed on **Connected devices**, and you can sign any of
them out at once.

It arrived in OpenAlgo 2.0.3.7, together with
[Chart Sync for Phone and TV](../chart-sync.md).

{% hint style="info" %}
**Your API key keeps working exactly as before.** TradingView, Amibroker,
ChartInk, Excel, Python, Flow and every other tool still use the API key.
Device sign-in is an extra way in for the apps, not a replacement.
{% endhint %}

***

## How it works, in one minute

1. In the app you type your OpenAlgo address and start the sign-in. The app shows a code such as `BDKF-QRTW` and a QR code.
2. You open the approval page, `/device`, on the phone itself or by scanning the QR code with your phone. The code is filled in for you.
3. You sign in to OpenAlgo if the page asks, check which app asked and from where, tick what the device may do, and press **Approve**.
4. Within a few seconds the app is signed in. It now reads quotes, your account and (if you allowed it) places orders through your OpenAlgo, exactly as an API-key client would, without ever holding the key.

| What the device may do | Ticked for you? |
| --- | --- |
| **Market data**: quotes, depth, history, option chains and Greeks, symbol search, the live feed | Yes |
| **Account**: orders, trades, positions, holdings, funds, margin, strategy runs, live order updates | Yes |
| **Trading**: place, modify and cancel orders, close positions, GTT orders, start and stop strategies | **Never**. Tick it yourself, only for a device that should trade |
| **Charts**: read the chart setup you save on `/trading` and, from OpenAlgo 2.0.3.9, your web watchlists (read only; OpenAlgo TV shows them) | Yes |

Orders from a device follow your server's settings like any other order: analyzer
mode, semi-auto mode with the Action Center, and the order logs all apply.

***

## What you need

1. **OpenAlgo 2.0.3.7 or later**, with **device sign-in turned on** in **Admin**, **Device sign-in**. It is off on a new install and after an upgrade. Turning it on takes effect at once, with no restart and nothing to add to `.env`. See [Turn On Device Sign-in](turn-on-device-sign-in.md).
2. **An API key on your account.** Create it on the **API Key** page. Devices use it on the server and never see it; without one, the approval page keeps **Approve** disabled.
3. **An address the phone or TV can reach.** On your home network that is your computer's network address; on a server, your https domain. See [Local Network and Domain Addresses](addresses-lan-and-domain.md).

If OpenAlgo runs in Docker, or behind a tunnel such as ngrok or cloudflared,
also read [Docker, Reverse Proxies and Tunnels](proxies-docker-and-tunnels.md).
Without the right setting there, every approval is treated as coming from a
different network and asks you to type the code.

***

## Why this is safer than pasting the API key

* **The device never holds your API key.** It holds a sign-in that lasts 15 minutes at a time and renews itself. On every request your OpenAlgo checks it, then uses your API key on the server.
* **Each device gets only what you ticked.** A TV that only shows charts and prices cannot place an order.
* **You see every device and can end any of them** on **Connected devices**, without changing your API key and without touching your other tools.
* **A sign-in someone sends you is a dead end.** When the request comes from a different network than the browser you approve from, you must type the code shown on the device itself.
* **Approving needs your password within the last 10 minutes**, so a copied browser cookie cannot quietly add a device.

***

## Guides

* [Turn On Device Sign-in](turn-on-device-sign-in.md): the switches on **Admin**, **Device sign-in**
* [Approve a Device and Its Permissions](approve-a-device.md): the approval page, the password check and typing the code
* [Connected Devices](connected-devices.md): see, sign out, and how long a device stays signed in
* [Local Network and Domain Addresses](addresses-lan-and-domain.md): reaching OpenAlgo from a phone at home or over the internet
* [Docker, Reverse Proxies and Tunnels](proxies-docker-and-tunnels.md): trusted proxies and the client IP header
* [Troubleshooting](troubleshooting.md)
* [Chart Sync for Phone and TV](../chart-sync.md): the chart setup from `/trading` on the app

For developers: [Device Sign-in API](../../api-documentation/v1/device-sign-in-api/README.md)
and [56 - Device Sign-in and Chart Sync](../../developers/design-documentation/56-device-sign-in-and-chart-sync.md).

The current OpenAlgo Mobile release, 0.1.0, still connects with an API key.
Device sign-in is what the coming app release uses; see
[Mobile App](../../trading-platform/mobile-app.md).
