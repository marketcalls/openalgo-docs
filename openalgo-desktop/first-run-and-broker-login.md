# First Run and Broker Login

## 1. Create your account

1. The app opens on the OpenAlgo home page. Choose **Login**. Until an account exists, this opens the **Initial Setup** page.
2. Enter a **Username**, your **Email** and a **Password**, and the password again under **Confirm Password**. The password needs at least 8 characters, with an uppercase letter, a lowercase letter, a number and a special character from `!@#$%^&*`.
3. Choose **Create Account**. The sign-in page opens.

This account exists only on your computer; nothing is sent anywhere. Your API
key is created at the same time: find it later in **System**, **API Key**.

**Choose a password you will remember.** It also locks the encryption key that
protects your broker credentials and API key. It cannot be recovered; a
forgotten password can be replaced, but your broker keys must then be entered
again (see [Data, Security and Backups](data-security-and-backups.md)).

## 2. Sign in

Enter your **Username** and **Password** and choose **Sign in**. If you turned on
two-factor sign-in, enter the **Authentication code** from your authenticator
app and choose **Verify code**. If OpenAlgo can resume your broker session from
the same trading day, you go straight to the dashboard; otherwise you go to
**Select Broker**.

Sign in after every start of the app. Until you do, the API, the market data
feed, TradingView and Chartink webhooks, MCP clients and your broker
connection stay off, and programs are told "Sign in to OpenAlgo to use the
API".

### Finding your way around

After your first broker login every page has a side menu. These pages name a
place by its group and its entry, for example **System**, **Server Settings**.

| Where | On a computer | On a phone |
| --- | --- | --- |
| The pages | The side menu: **Home**, **Books**, **Terminals**, **Tools**, **Automate**, **Data** and **System** | **Menu** in the bar at the bottom, the same groups |
| Live or analyzer mode | The badge at the top right, and the switch beside it | The first row of **Menu** |
| **Check for Updates** and **Logout** | The account menu: your initial, at the top right | The same |

If you prefer the menu along the top, open **System**, **Profile**, the
**Theme** tab, and under **Navigation** choose **Top bar**.

## 3. Save your broker's keys

There is no `.env` file. Broker keys are saved in the app, **one set per
broker, for as many brokers as you like**, and **one broker is logged in at a
time**.

1. On **Select Broker** choose **Broker Configuration**, or **Configure** on your broker's card (**Edit keys** once keys are saved), and choose your broker. Later you also find it in **System**, **Profile**, on the **Broker** tab.
2. The page asks only for the keys that broker needs, labelled the way the broker names them, with a hint for each and a note on how its login works.
3. Enter the keys from your broker's developer portal and choose **Save**. Saved keys are shown masked (for example `Saved: abc***xyz`) and never in full; leave a field blank to keep the saved value.

Some brokers also need the client ID of your account, so that nobody can slip
their own session into your app:

| Broker | The field on Broker Configuration |
| --- | --- |
| Dhan, Flattrade, Arrow, HDFC Sky, HDFC Securities, Rupeezy | **Client ID** |
| Shoonya, Zebu, TradeSmart, Alice Blue | **User ID** |
| Nuvama | **Account ID** |

If you log in there with a different account, OpenAlgo refuses the sign-in and
changes nothing.

How to create the app and get the keys at each broker is described in
[Connect Brokers](../connect-brokers/brokers/README.md). The broker side is the
same for OpenAlgo Desktop and OpenAlgo web; only the redirect URL below
matters.

## 4. The redirect URL

For brokers that sign you in on their own website (Zerodha, Fyers, Upstox,
Dhan and the other OAuth brokers), set the redirect URL of your broker app to:

```
http://127.0.0.1:5000/<broker>/callback
```

for example `http://127.0.0.1:5000/zerodha/callback` or
`http://127.0.0.1:5000/fyers/callback`. This is the same address OpenAlgo web
uses on your computer, so a broker app you already set up for OpenAlgo web on
this computer works as it is.

* If you changed the **App port** (for example to 5001), use that port: `http://127.0.0.1:5001/<broker>/callback`.
* **Broker Configuration** shows the exact address OpenAlgo uses for each broker, and lets you set a different one per broker. **Use automatic** goes back to the automatic one.
* With the built-in ngrok tunnel switched on (version 1.0.3 and later), the automatic address becomes `https://<your ngrok domain>/<broker>/callback`, as on OpenAlgo web. Register that one with your broker, or keep a fixed local address on Broker Configuration. See [Webhooks and the Built-in ngrok Tunnel](webhooks-and-ngrok-tunnel.md).

## 5. Log in to your broker

On **Select Broker**, choose **Login with** on your broker's card. Depending on
the broker this:

* **takes you to the broker's login page and back**: Zerodha, Fyers, Upstox, Dhan, Arrow, Paytm Money, Pocketful, HDFC Sky, HDFC Securities, IIFL Capital, Alice Blue, CompositEdge, Flattrade, Shoonya, Zebu, TradeSmart, Rupeezy and Nuvama. The redirect URL in your broker app must match the one on Broker Configuration exactly; Upstox refuses even `localhost` in place of `127.0.0.1`. Always start from **Login with** in OpenAlgo, and finish the broker's login within a few minutes;
* **opens a small login card in the app** for the codes your broker asks each time (they are not saved): Angel One (client ID, PIN, TOTP), Kotak Securities (mobile number, TOTP, MPIN), 5 Paisa, Firstock, Motilal Oswal, mStock, Tradejini, Nubra (texted OTP), IndMoney (MPIN, TOTP), Definedge (OTP), Sahi (a TOTP, only if your Sahi API key uses one) and Groww (a TOTP or an access token, or neither if you sign in with the saved key and secret). **Samco** opens its own **Connect** page, which also checks that your internet address is the static IP registered with Samco; or
* **signs you in with one click from the saved keys**: the Symphony XTS brokers (5 Paisa (XTS), JainamXts, Ibulls, IIFL, Wisdom Capital, and from 1.0.14 RMoney, with its Interactive keys), Delta Exchange, CoinDCX (from 1.0.14) and Dhan (Sandbox).

If a login fails, the reason shows on that broker's card.

After the login, the **master contract** (the list of symbols) downloads; the
Master Contract indicator on the dashboard shows its progress. Wait for it
before placing orders.

Your broker session is resumed when you sign in again on the same trading day,
until the broker's daily cut-off (around 03:00 IST). After that, log in to the
broker again, as on OpenAlgo web. Delta Exchange and CoinDCX trade around the
clock and stay connected across 03:00 IST; you still sign in to OpenAlgo itself
again after it.

### More than 5 levels of market depth

Every broker that streams depth sends 5 levels. These send more, on NSE and NFO
only, to programs that ask for it:

| Levels | Broker and plan | Symbols at once |
| --- | --- | --- |
| 20 | Dhan, Data APIs plan | 50 |
| 30 (from 1.0.15) | Upstox, Upstox Plus account | 50 |
| 50 | Fyers | 1 on the Standard plan, 5 on Prime |
| 200 (from 1.0.15) | Dhan, Data APIs Pro plan | 3 |

Without the plan, or past the number of symbols, you get fewer levels, usually
without an error, so count the levels you receive. What Upstox does on an
account without Plus has not been checked on such an account. With the Python
SDK, put the level in the symbol: `TCS:20` or `TCS:200` for Dhan, `TCS:50` for
Fyers. Upstox's 30 levels need a WebSocket client that sends `"depth": 30`. The
full rules are in the desktop's
[Depth reference](https://github.com/marketcalls/openalgo-desktop/blob/master/docs/api/websocket-streaming/depth.md).

## Switching brokers

Choose **Login with** on another configured broker. While a broker is logged
in, OpenAlgo asks first: "Signing in to Y ends your X session. Open positions
and orders stay with X." X's session ends only when the sign-in to Y
completes; if it fails, X stays connected.

After the switch OpenAlgo no longer places stop-loss and target exits for X,
and your trading platforms and API clients can no longer trade through it.
Close or protect open positions at X first if you need to.

A switch is refused while Live strategies, OpenScript runs or scalping
protection still run on X, or while orders there are not yet settled. The
keys of the broker you leave stay saved, so switching back needs only a
login. No restart is needed.

**Forget this broker** on Broker Configuration removes that broker's keys from
this computer after you confirm.

## 6. Try sandbox mode first

Sandbox mode (analyzer mode) lets you test strategies, webhooks and API
clients with simulated money and real market prices. Turn it on with the mode
switch, the button beside the badge at the top right. (On a phone: **Menu**,
**Switch to Analyze mode**.)

| Badge | Where your orders go | How the window looks |
| --- | --- | --- |
| **Live** (**Live Mode** in a wide window) | To your broker. They are real | Light or dark, as you chose |
| **Analyze** (**Analyze Mode** in a wide window) | To the sandbox | Dark petrol blue, dashed lines, and a striped tape along the top edge |

**No striped tape means your orders are real.** Look at the badge before you
place an order.

While analyzer mode is on, every order from the app, the API, webhooks and MCP
clients goes to the sandbox instead of your broker. Positions already at your
broker stay there: a Live strategy run, OpenScript run or scalping stop that
holds one keeps managing it at your broker after you switch. The sandbox:

* starts with 1 crore of simulated capital and blocks margin like a broker,
* fills market orders at the live price, and limit and stop orders from live ticks,
* settles CNC positions to holdings the next day and squares off MIS positions at the exchange cut-off times,
* keeps its data in a separate database, apart from live trading.

Market data still comes from your connected broker, so log in to a broker
before using sandbox mode. **System**, **Sandbox** has the capital, leverage and
square-off settings, and **System**, **Logs**, **Sandbox Logs** lists every
request made while analyzer mode was on.

## 7. Connect your tools

Copy the API key from **System**, **API Key** and use the desktop's addresses:

| Tool | Setting |
| --- | --- |
| Python SDK | `host="http://127.0.0.1:5000"`, `ws_url="ws://127.0.0.1:8765"` |
| Amibroker, Excel, your own code on this computer | `http://127.0.0.1:5000/api/v1/...` |
| A phone, a tablet or another computer on your network | This computer's IP address instead of `127.0.0.1`: see [Network Access and OpenAlgo Mobile](network-access-and-openalgo-mobile.md) |
| TradingView, GoCharting, Chartink (they call from the internet) | A tunnel: see [Webhooks and the Built-in ngrok Tunnel](webhooks-and-ngrok-tunnel.md) |
| Claude Desktop and other AI clients (MCP) | Create an MCP token in **System**, **API Key**, under **AI clients (MCP)**; the card shows a ready-made configuration to copy. The token is shown only once |

Next: [Ports and Server Settings](ports-and-server-settings.md).
