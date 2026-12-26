---
description: A quant for your AI app that interviews you, builds with you and explains in simple words
---

# OpenAlgo Assist

OpenAlgo Assist is a free helper that you add to an AI app you already use, such as ChatGPT, Claude, Cursor or Codex. Tell it a trading idea in your own words. It asks a few short questions, sums up the plan, builds the strategy test, indicator, scanner or alert with OpenAlgo, and explains it in simple words. It knows Indian markets and crypto.

It also answers questions about OpenAlgo itself: installation, brokers, symbols, order types, the [REST and WebSocket API](api-documentation/v1/README.md), the SDKs, Flow, OpenScript, the Agent and the command line.

<figure><img src=".gitbook/assets/openalgo-assist.png" alt="OpenAlgo Assist: tell it your idea, build and test it. No login, never trades, India and crypto."><figcaption></figcaption></figure>

## OpenAlgo Assist or the MCP Server of Your OpenAlgo

Both connect to an AI app through the Model Context Protocol, and they do different jobs. You can use both together.

| | OpenAlgo Assist | [MCP server of your OpenAlgo](mcp/README.md) |
| --- | --- | --- |
| What it is for | Learning, planning, building and testing ideas | Asking about your account and trading by chat |
| Where it runs | On our server, the same for everyone | In your own OpenAlgo |
| Can place orders | No | Yes, if you allow it |
| Sees your account | No | Yes |
| Needs a login or an API key | No | Yes |
| Needs OpenAlgo to be running | No, only when you run what you built | Yes |

## Add It to Your AI App

The address is the same everywhere:

```text
https://mcp.openalgo.in/mcp
```

Use the name `openalgo-assist`. Many people have the MCP server of their own OpenAlgo saved as `openalgo`, and the same name would replace it.

| App | How to add it |
| --- | --- |
| **Claude Code** | `claude mcp add --transport http openalgo-assist https://mcp.openalgo.in/mcp` |
| **Codex** | `codex mcp add openalgo-assist --url https://mcp.openalgo.in/mcp` |
| **Antigravity CLI** | `agy mcp add --type http openalgo-assist https://mcp.openalgo.in/mcp` |
| **ChatGPT, Claude on the web and desktop, Perplexity** | Add a custom connector in the settings, paste the address, and choose no login |
| **Cursor, VS Code, Windsurf, Zed** | One button, or a few lines in the settings file |
| **OpenAlgo's own [Agent](new-features/agent/connectors.md)** | **Agent settings**, **Connectors**, **Add connector**, paste the address, choose **No sign-in** |

The steps for each app, with buttons and text to copy, are on [openalgo.in/assist](https://openalgo.in/assist). Some apps allow connectors of your own only in certain plans.

For Codex there is also a plugin. It adds the address by itself and brings skills with it, which are instructions that help Codex with each topic:

```bash
codex plugin marketplace add marketcalls/openalgo-assist
codex plugin add openalgo-assist@openalgo
```

The plugin is not in the public directory of ChatGPT yet. In ChatGPT, add the address as described above.

OpenAlgo Assist is open source: [github.com/marketcalls/openalgo-assist](https://github.com/marketcalls/openalgo-assist).

## Your First Question

Start with this one:

> Use OpenAlgo Assist. Be my quant: interview me about my trading idea, then build it and explain it in simple words.

It asks one question at a time. When you do not know an answer, say "you choose". In Claude Code you can also type `/mcp__openalgo-assist__quant`.

More things to ask:

* I am new to OpenAlgo. How do I install it, and what can I build first?
* Build a NIFTY options strategy: when Supertrend and VWAP on the 5 minute future start to agree, buy the at-the-money call or put. Size it by risk and count all costs.
* Now optimize it, walk it forward and run a Monte Carlo test.
* Write a Donchian breakout backtest for Bitcoin with fees, and test it on data it has not seen.
* Build a Flow that sends me a Telegram message when the NIFTY at-the-money straddle falls below 1 percent of NIFTY. No orders.
* Write an OpenScript indicator with Supertrend and VWAP bands, and check that it compiles.
* Convert this Pine Script indicator to OpenScript and check that it compiles.
* Explain the difference between MIS, CNC and NRML with an example.
* Show me the API request for the NIFTY option chain and what comes back. I use Postman, no SDK.
* Which fields does the place order API take, and which ones are required?
* My API request returns "Invalid openalgo apikey", but the key is right. Why?
* Here is my backtest result. Explain it. Can I trust it?

## What It Does Not Do

* **It never trades.** It has no tool that sends an order, and it does not write programs that place orders. It explains how orders work in OpenAlgo; the step to real orders is yours. Try everything in sandbox mode first.
* **It gives no advice** on what to buy or sell. A backtest shows the past, not the future.
* **It does not see your account**, your broker, live prices or your files. The code it writes gets its data from your own OpenAlgo when you run it.
* **It never needs a key or a password.** Do not paste an API key, a password or a one-time code into a chat. If it happened, create a new key and delete the old one.

An AI can make mistakes. Read what it built, and check important details in these docs. Every answer from the documentation comes with a link to its page.

## Privacy

Our server receives the question that your AI app sends to it, answers it and does not record it. It notes only which tool was used, when, how long it took and whether it worked. The AI app itself has its own privacy rules.

## If Something Does Not Work

| What you see | What to do |
| --- | --- |
| The app cannot connect | Open [mcp.openalgo.in/health](https://mcp.openalgo.in/health) in a browser. It should answer `ok`. Then check the address: it ends with `/mcp` |
| The app asks for a login or a key | Choose no login (also called "No authentication") |
| The app asks for a type | Choose HTTP, also called Streamable HTTP |
| The AI answers without using it | Begin your question with "Use OpenAlgo Assist" |
| "Too many requests" | Wait a minute and ask again |

For help from other traders, see [Community Support](community-support.md).
