# OpenAlgo Desktop

OpenAlgo Desktop is OpenAlgo as an app on your own computer. You download one
installer, open it, create your account, connect your broker and trade. There
is no server to rent, no Python to install, no `git clone` and no `.env` file:
every setting and every credential is entered inside the app.

It is free and open source (AGPL-3.0), like OpenAlgo web, and it is built for
one trader on one computer.

* Download: [GitHub Releases](https://github.com/marketcalls/openalgo-desktop/releases/latest) or the [OpenAlgo download page](https://www.openalgo.in/download)
* Source code: [github.com/marketcalls/openalgo-desktop](https://github.com/marketcalls/openalgo-desktop)
* Runs on Windows 10 and 11 (x64, and Windows 11 on ARM from 1.0.12), macOS 13.3 or later (Apple Silicon and Intel) and Linux (x64 and ARM64)
* Current version: 1.0.15. **On a Mac it needs macOS 13.3 or later. Do not install it on an older one**: see [Before you install or update](install-on-macos.md#before-you-install-or-update-your-macos-version)
* From 1.0.14, also on your own Linux server (Ubuntu or Debian, x64 or ARM64, natively or in Docker), opened in a browser on your own domain: see [Install on Your Own Server](install-on-your-own-server.md)

{% embed url="https://www.youtube.com/watch?v=omI1fUCH2Ng" %}

## What you get

OpenAlgo Desktop has the same screens, the same API and the same market data
feed as OpenAlgo web, and connects to the same 40 broker plugins, with Delta Exchange
and CoinDCX (from 1.0.14) for crypto. From 1.0.15 it also has OpenAlgo web's new
design, with the side menu; the steps on these pages name the places as that
menu does, for example **System**, **Server Settings**.

* The dashboard, order book, trade book, positions, holdings and the PnL Tracker
* The `/trading` charting terminal with OpenScript and custom indicators
* The scalping terminal, with stop-loss, target and trailing protection
* The strategy module and its risk management (RMS) engine
* Flow workflows, including schedules, price alerts, order updates and webhooks (from 1.0.5)
* The Agent and the Assistant panel beside the chart, with approval before order tools run
* The options tools: option chain, Greeks, OI tracker, max pain, straddle and IV charts, GEX, strategy builder and more
* Sandbox mode (analyzer mode), with 1 crore of simulated capital and real market prices
* TradingView, GoCharting, Amibroker and Chartink alerts, and Action Center for semi-automatic orders
* Historify, the Playground, API key management, logs, latency and traffic monitoring
* Telegram and WhatsApp alerts and bots, and Slack and Discord alerts (from 1.0.8)
* Sign-in for the OpenAlgo mobile and TV apps, off until you turn it on (from 1.0.11)
* An MCP server for AI clients such as Claude Desktop
* A built-in ngrok tunnel for alerts from the internet (from version 1.0.3)

## Works with everything that works with OpenAlgo web

OpenAlgo Desktop listens on the same addresses as OpenAlgo web:

| What | Address |
| --- | --- |
| Dashboard and REST API (`/api/v1`) | `http://127.0.0.1:5000` |
| Market data WebSocket | `ws://127.0.0.1:8765` |
| Broker redirect URL | `http://127.0.0.1:5000/<broker>/callback` |

The REST API accepts the same requests and sends the same responses as the
web, and the WebSocket speaks the same protocol. The OpenAlgo Python SDK,
TradingView, Amibroker, Chartink, GoCharting, Excel and MCP clients work
unchanged: point them at the desktop and use the API key from the desktop's
**System**, **API Key** page.

```python
from openalgo import api

client = api(
    api_key="your-desktop-api-key",
    host="http://127.0.0.1:5000",
    ws_url="ws://127.0.0.1:8765",
)
print(client.funds())
```

## On your own server

From 1.0.14 the same app also runs on a Linux server, without a window and
under your own domain with HTTPS. It keeps trading with your computer off, and
alerts reach it without a tunnel. On the server:

```bash
wget https://raw.githubusercontent.com/marketcalls/openalgo-desktop/master/server/install/install.sh
chmod +x install.sh
sudo ./install.sh
```

Follow the [quick start](install-on-your-own-server.md#quick-start), or use the
[Docker image](install-with-docker.md).

## OpenAlgo Desktop or OpenAlgo web?

| | OpenAlgo Desktop | OpenAlgo web |
| --- | --- | --- |
| Install | One installer, nothing else | Python, `uv`, a `.env` file, optionally a server and a domain |
| Where it runs | Your Windows, Mac or Linux computer, with its window open; or, from 1.0.14, your own Ubuntu or Debian server or Docker | Your computer, a VPS or a Raspberry Pi, as a server |
| Settings and credentials | Entered in the app, stored encrypted | Broker keys can be saved in the app; `.env` holds installation settings and optional legacy broker keys |
| Users | One trader per installation | One trader per installation |
| Brokers | Many saved, one logged in at a time | Many saved, one logged in at a time |
| Runs when the computer sleeps or the app is closed | No; yes with the server build on a server that stays on (from 1.0.14) | Yes, on a server that stays on |
| Flow and Agent | Included; Flow from 1.0.5 | Included |
| Python Strategy Hosting and pandas backtesters | Not included | Included |
| Headless Linux servers and Docker | The server build, from 1.0.14 (Ubuntu 22.04 or newer, Debian 12 or newer, x64 and ARM64) | Supported |
| Raspberry Pi | Not supported | Supported |

Choose OpenAlgo Desktop if you trade from your own computer during market
hours and want the simplest setup. For automation that runs all day with your
computer off, install its server build on your own Linux server (from 1.0.14).
Choose OpenAlgo web if you need the Python Strategy Host, the portfolio/SIP
backtesters or a Raspberry Pi.

## What is not included

* Python Strategy Hosting (`/python`). Your Python strategies still work: run them yourself with the OpenAlgo Python SDK against the desktop's API.
* The pandas-based Portfolio Backtester, SIP Backtester and Portfolio Analyzer

The app has no pages or menu entries for them.

See [Flow and the Agent](flow-and-agent.md) for how both work in the desktop app
and how to bring workflows over from OpenAlgo web. The pages in this section
describe [version 1.0.15](https://github.com/marketcalls/openalgo-desktop/releases/tag/v1.0.15);
a feature that came with a later version than the first says so, for example
"from 1.0.14".

## Things to know before you start

These are about the app on your computer. For a server, see
[Sign in after every restart](install-on-your-own-server.md#sign-in-after-every-restart).

* **It trades only while it is open.** Closing the window stops the API, the market data feed, strategies, OpenScript runs and stop and target tracking. Orders already placed stay with your broker.
* **Sleep pauses it too.** Keep the computer awake for as long as automation should run, and check your positions after a long sleep.
* **Sign in after every start.** Until you sign in to OpenAlgo, the API, the market data feed, webhooks and MCP stay off, and programs are told "Sign in to OpenAlgo to use the API".
* **One copy at a time.** Two copies would need the same ports.

## In this section

* [Download and System Requirements](download-and-system-requirements.md)
* [Install on Windows](install-on-windows.md)
* [Install on macOS](install-on-macos.md), including the "damaged" message on Apple Silicon Macs
* [Install on Linux](install-on-linux.md)
* [Install on Your Own Server](install-on-your-own-server.md), the `.deb` on Ubuntu or Debian with the installers (from 1.0.14)
* [Install with Docker](install-with-docker.md), the signed server image (from 1.0.14)
* [First Run and Broker Login](first-run-and-broker-login.md)
* [Ports and Server Settings](ports-and-server-settings.md)
* [Network Access and OpenAlgo Mobile](network-access-and-openalgo-mobile.md), to use it from a phone, a tablet or another computer
* [Webhooks and the Built-in ngrok Tunnel](webhooks-and-ngrok-tunnel.md)
* [Data, Security and Backups](data-security-and-backups.md)
* [Updating and Uninstalling](updating-and-uninstalling.md)
* [Flow and the Agent](flow-and-agent.md)
* [Technology Stack](technology-stack.md)
* [Troubleshooting and FAQ](troubleshooting-and-faq.md)
