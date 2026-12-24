# Network Access and OpenAlgo Mobile

Out of the box, OpenAlgo Desktop accepts connections only from the computer it
runs on. One switch in **System**, **Server Settings** lets other devices on
your home or office network in. A phone, a tablet or another computer can then open the
same dashboard, and scripts on another computer can use the API and the
market data feed.

## What works from another device

| What | From another device on your network |
| --- | --- |
| The dashboard in a browser (phone, tablet, laptop) | Yes, at `http://<this computer's IP address>:5000`, with live prices |
| The REST API (`/api/v1`): Python SDK, Amibroker, Excel, your own code | Yes, with your API key |
| The market data WebSocket | Yes, at `ws://<this computer's IP address>:8765`, with your API key |
| AI clients through MCP (`/mcp`) | Yes, with an MCP token, and **Remote MCP enabled** turned on in **System**, **Admin**, **Remote MCP**. From 1.0.13 they can read quotes, holdings, positions and funds, but place, change or cancel orders only once you turn on **Allow order placement through Remote MCP** there (an install that had Remote MCP on with order placement allowed before 1.0.13 keeps it on). AI clients on this computer follow **Allow order placement**, as before |
| Broker login | Do it on the computer. A broker that sends you back after its login page returns you to `127.0.0.1`, and on another device that is the device itself |
| Creating the OpenAlgo account | Only on the computer where OpenAlgo Desktop is installed |
| **Start fresh**, a forgotten password, resetting the account, restarting into an update | Only in the OpenAlgo Desktop window on the computer |
| The OpenAlgo mobile and TV apps | From 1.0.11, once you turn on device sign-in. See [OpenAlgo Mobile](#openalgo-mobile) |

## 1. Turn on access from other devices

1. Open **System**, **Server Settings** in the side menu.
2. Turn on **Allow access from other devices**. **App address** and **Market data address** change from `127.0.0.1` to `0.0.0.0`, which means every network this computer is connected to.
3. Choose **Save**. The market data feed moves within a few seconds; the app address changes when OpenAlgo restarts.
4. Quit OpenAlgo Desktop and open it again.

While the switch is on, Server Settings warns "Anyone on your network can
reach the login page". Read [Keeping it safe](#keeping-it-safe) before you
leave it on.

Keep `0.0.0.0` in both address fields. If you type a single address there,
such as this computer's own IP, OpenAlgo stops listening on `127.0.0.1`. The
desktop window and your tools on this computer connect through `127.0.0.1`,
and OpenAlgo cannot start its server once the router gives the computer a
different address.

## 2. Let it through the firewall

Your computer's firewall may ask whether OpenAlgo Desktop may accept incoming
connections. Allow it on private networks only. If you missed the prompt:

* **Windows:** **Windows Security**, **Firewall & network protection**, **Allow an app through firewall**, and allow OpenAlgo Desktop on **Private**.
* **macOS:** **System Settings**, **Network**, **Firewall**, **Options**, and allow OpenAlgo Desktop.
* **Linux with `ufw`:** `sudo ufw allow from 192.168.1.0/24 to any port 5000`, and the same for port `8765`, with your own network's range.

If you changed the **App port** or the **Market data port**, allow those
instead.

## 3. Find this computer's IP address

Other devices reach the computer by its IPv4 address on your network: four
numbers such as `192.168.1.20`.

| Computer | Where to find it |
| --- | --- |
| Windows | **Settings**, **Network & internet**, **Wi-Fi** (or **Ethernet**), then your network's properties: **IPv4 address**. Or run `ipconfig` in Command Prompt and read **IPv4 Address** |
| macOS | **System Settings**, **Wi-Fi**, **Details** next to your network: **IP address**. Or run `ipconfig getifaddr en0` in Terminal |
| Linux | Run `hostname -I`. The first address is usually the one |

* **Use the IP address, not the computer's name.** A name such as `my-laptop.local` gets "Request blocked.": of the names, only `localhost` is accepted.
* **The address can change** when the router restarts. To keep it, reserve it for this computer in your router's settings, often called DHCP reservation or a static lease.

## 4. Open it on your phone or another computer

1. Connect the device to the same network as the computer. A guest Wi-Fi network usually keeps devices apart, and then nothing connects.
2. In the device's browser, open `http://192.168.1.20:5000`, with your computer's address and your **App port** if you changed it.
3. Sign in with your OpenAlgo username and password, plus the code from your authenticator app if two-factor sign-in is on.

You get the same dashboard, account and data as in the desktop window. On a
phone the pages are listed under **Menu** in the bar at the bottom, in the same
groups as the side menu, and the switch between Live and analyzer mode is the
first row there. Live prices on the pages connect to the market data feed at
the same address by themselves.

* **OpenAlgo Desktop must be running, and the computer awake.** While the computer sleeps, other devices lose the connection. When it wakes, OpenAlgo reconnects to your broker's feeds.
* **Logout on any device logs out everywhere.** **Logout** (in the account menu, your initial at the top right) on the phone ends every OpenAlgo session, the desktop window's included. It also ends your broker session and locks the API until you sign in again. Log in to your broker again on the computer afterwards.
* **A saved WebSocket URL is used by every device.** If you set **WebSocket URL** under **System**, **Profile**, **Broker** tab, **Server Configuration** (for example `ws://127.0.0.1:8765`), the phone uses that address too, and on a phone `127.0.0.1` is the phone itself. Prices then refresh every 5 seconds instead of streaming. To fix it, choose **Use automatic address** there, then **Save Ngrok Settings**.

## 5. Tools on another computer

Point the tool at this computer's address instead of `127.0.0.1`, and use the
API key from **System**, **API Key**:

| Tool | Setting (computer at 192.168.1.20, default ports) |
| --- | --- |
| Python SDK | `host="http://192.168.1.20:5000"`, `ws_url="ws://192.168.1.20:8765"` |
| Amibroker, Excel, your own code | `http://192.168.1.20:5000/api/v1/...` |
| A WebSocket client | `ws://192.168.1.20:8765`, then authenticate with the API key |

```python
from openalgo import api

client = api(
    api_key="your-api-key",
    host="http://192.168.1.20:5000",
    ws_url="ws://192.168.1.20:8765",
)
```

* **Sign in after every start.** After OpenAlgo Desktop starts, and after a logout, the API answers "Sign in to OpenAlgo to use the API" until you sign in, on the computer or in any device's browser.
* **"Invalid openalgo apikey"** means a wrong key, or no broker logged in. OpenAlgo web answers the same way in both cases.
* **Rate limits** apply per device, as on OpenAlgo web.

## OpenAlgo Mobile

The [OpenAlgo mobile app](../trading-platform/mobile-app.md) and the
[OpenAlgo TV app](../trading-platform/tv-app.md) sign in with **device
sign-in**: the app shows a short code, you approve it in OpenAlgo and tick what
the device may do. The device never learns your API key. OpenAlgo Desktop has
device sign-in **from version 1.0.11**, and it is off until you turn it on.

Device sign-in is covered by automated tests that follow the apps' documented
requests. We have not yet tried the released mobile and TV apps with OpenAlgo
Desktop by hand. If yours does not sign in, the dashboard in the device's
browser (step 4) is the full OpenAlgo interface.

### Turn it on

1. Open **System**, **Admin**, **Device sign-in**, turn on the switch **Device sign-in** and choose **Save changes**. It applies at once.
2. Check that your account has an API key (**System**, **API Key**). It was created with your account. Devices use it inside OpenAlgo and never see it.
3. Let the device reach this computer: do steps 1 to 3 above and give the app this computer's address, for example `http://192.168.1.20:5000`. Use the IP address, not the computer's name.

Through the [built-in ngrok tunnel](webhooks-and-ngrok-tunnel.md) an app can
also sign in and use the API, at your ngrok `https` address, but the live feed
does not go through the tunnel. Live prices on the device need your own
network.

### Sign a device in

1. In the app, enter the address and start the sign-in. It shows a code such as `BDKF-QRTW` and a QR code.
2. Tap **Approve in browser** on a phone, or scan the QR code of a TV with your phone. The approval page opens with the code filled in. On the computer you can also open **System**, **Connected devices** and type the code under **Approve a sign-in with a code**.
3. Sign in to OpenAlgo if the page asks, and check the app, the device's name and the permissions: **Market data**, **Account**, **Trading** and **Charts**.
4. Choose **Approve**. The device signs in within a few seconds.

* **Trading is never ticked for you.** Tick it only if this device should place orders.
* **Only approve a sign-in you started yourself, just now,** on a device in front of you. Otherwise choose **Deny**.
* Codes last 10 minutes and work once.

### Signed-in devices

**System**, **Connected devices** lists every device. **Sign out** ends one at
once, and **Sign out all devices** ends them all.

* A device not used for 30 days must be approved again. A device with **Trading** must be approved again 90 days after its approval.
* Changing or resetting your OpenAlgo password signs every device out. The daily broker logout and a new API key do not.
* **After OpenAlgo Desktop starts, and after a logout, devices wait** until you sign in to OpenAlgo again. Nobody is signed out.
* To let devices read but never trade, turn off **Allow devices to trade** in **System**, **Admin**, **Device sign-in**.

## Keeping it safe

* **The connection is not encrypted.** Pages, your password and the API key travel over your network as plain `http`. Turn this on only on a network you trust, never on public or shared Wi-Fi.
* **Never forward these ports on your router to the internet.** For TradingView, Chartink and other internet services, use a tunnel with https: see [Webhooks and the Built-in ngrok Tunnel](webhooks-and-ngrok-tunnel.md). The built-in tunnel carries the API, webhooks and AI clients only, never the dashboard.
* **Use a strong password and two-factor sign-in.** Anyone on the network can reach the sign-in page. In **System**, **Profile**, on the **TOTP** tab, turn on **Enable 2FA** and, under **Apply 2FA to**, **Dashboard sign-in**. Enter the code from your authenticator app under **Confirm with TOTP code** and choose **Save 2FA settings**. **Enable 2FA** alone does not ask for a code at sign-in.
* **Wrong passwords slow down only the device that sends them.** Five wrong attempts are free. After each further one the device waits, 30 seconds at first, doubling up to 5 minutes. This computer has its own count, so a device on the network cannot lock you out of the desktop window.
* **Turn it off when you no longer need it:** turn off **Allow access from other devices**, choose **Save**, and restart OpenAlgo.

## When it does not connect

| What you see | What to do |
| --- | --- |
| The page never loads on the other device | Check that both are on the same network (not a guest network), that the switch is on and OpenAlgo was restarted, that the firewall allows OpenAlgo Desktop, that the IP address is current, and that the computer is awake with OpenAlgo open |
| "Request blocked." | Use the computer's IP address, not its name |
| Prices refresh every few seconds instead of streaming | Clear a saved **WebSocket URL** (step 4), and check that the firewall allows the **Market data port** (8765 by default) |
| "Sign in to OpenAlgo to use the API" | Sign in to OpenAlgo. The API is off after every start and after a logout |
| "Invalid openalgo apikey" | Copy the key again from **System**, **API Key**, and log in to your broker on the computer |
| "Create your account on the computer where OpenAlgo Desktop is installed." | Create the first account on that computer. After that you can sign in from any device |
| "Sign in once in the OpenAlgo Desktop window on the computer where it is installed" | OpenAlgo is moving keys saved by an older build. Sign in once in the OpenAlgo Desktop window itself (a browser does not count, even on that computer). Other devices work after that |
| The mobile or TV app says "OpenAlgo Desktop does not offer device sign-in yet" | This OpenAlgo Desktop is older than 1.0.11. Update it, then [turn device sign-in on](#turn-it-on) |
| The app says device sign-in is turned off | Turn it on in **System**, **Admin**, **Device sign-in** and choose **Save changes** |
| The app says OpenAlgo is not ready or is locked | Sign in to OpenAlgo on the computer |
| Approve is disabled: "Create your API key on the API Key page first." | Create the key in **System**, **API Key**, then approve |
| The app signs in through ngrok but shows no live prices | The live feed works on your own network only |

More in [Ports and Server Settings](ports-and-server-settings.md) and
[Troubleshooting and FAQ](troubleshooting-and-faq.md).
