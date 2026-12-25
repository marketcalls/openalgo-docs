---
description: OpenAlgo CLI - a trading terminal, a keyboard scalper and commands for scripts and AI agents, in one program for your terminal window
---

# OpenAlgo CLI

OpenAlgo CLI is one program, `openalgo`, for Windows, macOS and Linux. You use it in a terminal window, the text window of your computer. It connects to your own OpenAlgo server, and the server connects to your broker. Your broker login stays on the server.

<figure><img src="../.gitbook/assets/openalgo-cli-08-tui-market.png" alt="The trading terminal: a watchlist on the left, a candle chart with volume and a moving average on the right, and market depth below it"><figcaption></figcaption></figure>

## Choose Your Program

| You want to | Use | How an order goes out |
|---|---|---|
| Watch the market and your account, and place orders of every kind | [`openalgo tui`](terminal.md), the trading terminal | After a review, with Enter |
| Trade fast in one contract, with stops | [`openalgo scalp`](scalper.md), the keyboard scalper | At once: one key is one market order |
| Run one command, or let a script or an [AI agent](ai-agents.md) work | [Commands](command-reference.md) such as `openalgo order place` | At once, when the command runs |

New to the CLI? Begin with `openalgo tui`. You see every order in full before it is sent.

## Quick Start

You need a running OpenAlgo server that is logged in to your broker, and an API key from its **API Key** page.

1. [Install the program](installation.md#install). It is one line to copy, and the page shows how to open a terminal window.
2. Save the address of your server and the API key:

```bash
openalgo profile login
```

3. Check that everything works:

```bash
openalgo doctor
```

4. Open the trading terminal:

```bash
openalgo tui
```

5. Look at the first line. If it says `LIVE`, press `M` (Shift+M) and then Enter to switch the server to sandbox mode. Then send [your first order](terminal.md#your-first-order).

Commands work in the same window. These two only read:

```bash
openalgo account funds
openalgo data quote --symbol SBIN --exchange NSE
```

<figure><img src="../.gitbook/assets/openalgo-cli-03-funds-quote.png" alt="openalgo account funds with only the chosen fields, and openalgo data quote, first in full and then with only the chosen fields"><figcaption></figcaption></figure>

## The Same Task in the Terminal and as a Command

| Task | In `openalgo tui` | As a command |
|---|---|---|
| See a price | `1`, then `/` to find the symbol | `openalgo data quote` |
| See the option chain | `2` | `openalgo option chain` |
| Place an order | `b` to buy, `s` to sell | `openalgo order place` |
| Change or cancel an order | `4`, then `m` or `x` | `openalgo order modify`, `openalgo order cancel` |
| See positions | `3` | `openalgo position list` |
| Close one position | `3`, then `c` | `openalgo order smart` with `--quantity 0 --position-size 0` ([example](command-reference.md#positions)) |
| Close every position | One at a time | `openalgo position close-all`, at once and without a question |
| Good-till-triggered orders | `6` | `openalgo gtt place` |
| Set a price alert | `a` | Not available |
| Switch between live and sandbox | `M` | `openalgo analyzer toggle` |

## The Keyboard Scalper

`openalgo scalp` is for fast trading by hand. The arrow keys buy and sell at the market, and stops, targets and trailing stops run while the program is open. Read [Stops, Targets and Alarms](scalper-stops.md) before you use it in live mode.

<figure><img src="../.gitbook/assets/openalgo-cli-12-scalp-options.png" alt="The keyboard scalper in sandbox mode: a call and a put with bid and ask, a chart with lines for stop, entry and target, and one open position"><figcaption></figcaption></figure>

## Before You Trade

- **The mode belongs to the server.** In sandbox mode, also called analyzer mode, the server only simulates orders. In live mode they are real. See [Live and Sandbox](terminal.md#live-and-sandbox).
- **Commands ask nothing.** Add `--dry-run` to see an order without sending it.
- **In Semi-Auto mode orders wait** in the [Action Center](../new-features/action-center.md) until you approve them.
- **You are responsible for every order.** See [Responsibilities](../responsibilities.md).

## One Server, One Broker

OpenAlgo is for one user and one broker at a time, and the CLI works with one OpenAlgo server at a time. If you have more than one server, save each as a [profile](authentication.md#more-than-one-openalgo-server).

## Pages in This Section

| Page | Covers |
|---|---|
| [Installation](installation.md) | Install step by step, update, remove |
| [Authentication and Profiles](authentication.md) | API key, saved servers, environment variables |
| [Trading Terminal](terminal.md) | `openalgo tui`: workspaces, orders, alerts |
| [Keyboard Scalper](scalper.md) | `openalgo scalp`: arrow keys, lots, options and single symbols |
| [Stops, Targets and Alarms](scalper-stops.md) | What the stops of the scalper do and what they cannot do |
| [Color Themes](themes.md) | 19 themes for both programs, and your own |
| [Keyboard Shortcuts](keyboard-shortcuts.md) | Every key of both programs on one page |
| [Command Reference](command-reference.md) | Every command with an example |
| [Output, Errors and Automation](output-and-automation.md) | JSON, CSV, dry runs, exit codes, retries, scheduled jobs |
| [Streaming](streaming.md) | Live prices and order updates for scripts |
| [AI Agents](ai-agents.md) | The agent skill, safe use, and CLI or MCP |
| [Troubleshooting](troubleshooting.md) | What a message means and what to do |

The CLI is open source under the Apache-2.0 license: [github.com/marketcalls/openalgo-cli](https://github.com/marketcalls/openalgo-cli). It is a 0.x version, so commands and output can change between releases; the [changelog](https://github.com/marketcalls/openalgo-cli/blob/main/CHANGELOG.md) names each change. The blog shows [the terminal and the scalper](https://blog.openalgo.in/openalgo-cli-0-1-0-trade-and-scalp-from-your-keyboard-3e5bd85129cd) and, in an earlier tutorial, [the commands step by step](https://blog.openalgo.in/openalgo-cli-trade-stream-and-automate-your-broker-from-the-terminal-39b780228004).
