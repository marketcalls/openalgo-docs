---
description: Messages of the OpenAlgo CLI, what they mean and what to do, from the installation to an order without an answer
---

# Troubleshooting

## Start Here

```bash
openalgo doctor
```

`doctor` checks the settings, the server, the API key, the broker login and the mode. Look for lines that begin with `[FAIL]`: the line itself, or the one below it, says what to do. `doctor` sends no order.

| What you see | Go to |
|---|---|
| The terminal does not know `openalgo` | [The Command Is Not Found](#the-command-is-not-found) |
| macOS or Windows does not want to open the program | [macOS Refuses to Open the Program](#macos-refuses-to-open-the-program) |
| `authentication required`, `Invalid openalgo apikey` | [Exit Code 2](#exit-code-2) |
| `could not reach`, `connection refused`, `OpenAlgo does not answer` | [The Server Is Not Reachable](#the-server-is-not-reachable) |
| `no live prices`, `feed down` | [Live Prices Are Missing](#live-prices-are-missing) |
| `This window is too small.`, wrong lines or colors | [The Window Looks Wrong](#the-window-looks-wrong) |
| `too fast or held`, `this key may still be held down` | [A Key Is Ignored](#a-key-is-ignored) |
| `WATCHING ONLY` | [Another Window Trades This Account](#another-window-trades-this-account) |
| `Order queued, not placed` | [Semi-Auto Mode](#semi-auto-mode) |
| `M` or F8 does not switch the mode | [The Mode Is Not Switched](#the-mode-is-not-switched) |
| `not found for exchange`, `Nothing found.` | [The Symbol Is Not Found](#the-symbol-is-not-found) |
| An order is refused | [An Order Is Refused](#an-order-is-refused) |
| `UNKNOWN`, `outcome unknown` | [An Order Is UNKNOWN](#an-order-is-unknown) |

## Installation

### The Command Is Not Found

**What you see:** the terminal says that it does not know `openalgo`, for example `command not found` on macOS and Linux, or `The term 'openalgo' is not recognized` in PowerShell.

**Reason:** the window was open before the installation, or your system does not look in the folder of the program.

**What to do:**

1. Close all terminal windows and open a new one.
2. If that does not help on **macOS or Linux**, tell your system where the program is. The installer printed the folder and the line to use. For the folder `~/.local/bin` it is this line. Run it once, then open a new window:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc    # macOS
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc   # most Linux systems
```

3. If it does not help on **Windows**, run the [install line](installation.md#windows) again. It adds the folder to your `Path` when it is missing.
4. After `go install`, the folder is usually `~/go/bin`. It must be on your `PATH`.

If `openalgo version` still shows an old number after an update, another copy is found first. `command -v openalgo` (macOS, Linux) or `Get-Command openalgo` (PowerShell) shows which one runs. Delete the old copy.

### macOS Refuses to Open the Program

**What you see:** macOS says that it cannot check the program or its developer. Windows can show a similar window.

**Reason:** you downloaded the file with a browser, and the programs [are not signed](installation.md#the-programs-are-not-signed).

**What to do:** delete the file and use the [install line](installation.md#install) for your system. It checks the download, and your system then does not stop the program.

If you want to keep the file that you downloaded on macOS, first compare it with `checksums.txt` of the same release:

```bash
shasum -a 256 openalgo-cli_0.1.0_darwin_arm64.tar.gz
```

If both numbers are the same, allow the unpacked program:

```bash
xattr -d com.apple.quarantine ./openalgo
```

If they differ, delete the file.

### The Installer Stops

| Message | What to do |
|---|---|
| `needs macOS 12 or newer` | Update macOS, or install [v0.0.3](installation.md#macos-11), the last version for macOS 11 |
| `cannot write to` and a folder | Set `OPENALGO_INSTALL_DIR` to a folder of yours. See [Installer Settings](installation.md#installer-settings) |

## Connection

### Exit Code 2

The server refused the request, or no API key is saved.

| Message | Reason | What to do |
|---|---|---|
| `authentication required` | No API key is saved | Run `openalgo profile login` |
| `Invalid openalgo apikey` | The broker login has ended, or the key is wrong. OpenAlgo gives the same answer for both | Run `openalgo doctor`. In most cases it says which of the two it is |
| `invalid API key or no active broker session` | The same, while you log in with `profile login` | Log in to your broker in OpenAlgo, then try again |
| `is not allowed in Semi-Auto mode` | The key is fine, but OpenAlgo does not allow this action | See [Semi-Auto Mode](#semi-auto-mode) |

`doctor` then says one of these:

- `API key is valid, broker is not logged in.` Broker logins usually end every day. Open OpenAlgo in the browser and log in to your broker.
- `API key is wrong.` Copy the key from the **API Key** page of OpenAlgo and run `openalgo profile login` again.
- `Unknown cause`. `doctor` could not find out which it is. Check the broker login first, then the key.

The full-screen programs say it like this: `refused: OpenAlgo does not accept the API key, or the broker is not logged in there` in the terminal, and `Not now: broker logged out, or a wrong key` in the scalper.

If the key is right and the broker is logged in, an old variable may be in the way. `openalgo profile list` then prints `Warning: OPENALGO_API_KEY is set in your environment`. Remove the variable, or close the window and open a new one.

### The Server Is Not Reachable

**What you see:** `could not reach http://127.0.0.1:5000` and often `connection refused`. In the trading terminal the first line says `OpenAlgo does not answer`, in the scalper `Not now: the server does not answer`.

**Reason:** OpenAlgo is not running, the address is wrong, or something between you and the server blocks it.

**What to do:**

1. Open the address of your server in the browser. If the page does not open, start OpenAlgo.
2. Check the address that the CLI uses: `openalgo profile list`.
3. If it is wrong, run `openalgo profile login` with the right one. A server on another computer needs its own address, not `127.0.0.1`.

| Other message | What it means |
|---|---|
| `did not answer like an OpenAlgo server` | Something else runs at this address. Check address and port |
| `no complete reply from` ... `within 30 seconds` | The server is busy. Try again, or wait longer with `--timeout 120` |
| `Rate limited, retrying in` | Too many requests in a short time. The CLI waits and tries again by itself |

{% hint style="warning" %}
While the server does not answer, the stops of the scalper cannot close a position. Use the app or the website of your broker if you must act.
{% endhint %}

### Live Prices Are Missing

**What you see:**

| Program | It says |
|---|---|
| `openalgo tui` | `no live prices`, `live prices silent` or `live prices refused` in the first line |
| `openalgo scalp` | `feed down`, `feed slow` or `feed refused` in the first line, and `Not now: there is no live price feed` |
| `openalgo stream` | `connection refused (is the OpenAlgo WebSocket server running?` |

**Reason:** live prices come over a second connection, the WebSocket. The other commands work without it. `silent` and `slow` mean that the connection is there, but no fresh prices come.

**What to do:**

1. Is the market open? Without trades there are few new prices.
2. Check that your broker is logged in: `openalgo doctor`.
3. Look at the WebSocket address that `doctor` prints. On your own computer it is usually `ws://127.0.0.1:8765`. If your server uses another one, save it: `openalgo profile login --ws-url` with the address. See [WebSocket URL](streaming.md#websocket-url).
4. A server behind `https` must pass on the path `/ws`. Ask the person who set up the server.
5. Restart OpenAlgo, and log in to your broker again.

`subscription failed` with the text `Symbol not found` means that only this [symbol is wrong](#the-symbol-is-not-found).

## The Window Looks Wrong

### The Window Is Too Small

**What you see:** `This window is too small.` with the size it has and the size it needs.

**What to do:** make the window larger or the text smaller, to at least 80 columns by 24 rows. Ctrl and `-` makes the text smaller in many terminal programs, Cmd and `-` on macOS. In the scalper, scalping is then off; press `a` to turn it on again.

### Broken Frames on Windows

**What you see:** question marks, boxes or shifted lines instead of frames and candles.

**Reason:** the old console window of Windows does not show all signs.

**What to do:** use **Windows Terminal**. It is part of Windows 11, and free in the Microsoft Store for Windows 10. If single signs are still missing, choose the font Cascadia Mono in its settings.

On Linux and macOS, frames made of `+`, `-` and `|` mean that your terminal does not say that it can show UTF-8. Type `echo $LANG`. It should end with `UTF-8`, for example `en_US.UTF-8`. Everything works without it, but it looks plainer.

### Wrong Colors

| What you see | Reason | What to do |
|---|---|---|
| No colors. The window of the themes says `Colors are off, so every theme looks the same.` | `NO_COLOR` or `OPENALGO_QUIET` is set, or you started with `--quiet` | Remove the variable, or open a new window |
| `With 16 colors, most themes look the same.` | Your terminal program shows only 16 colors | Use a newer terminal program |
| `This terminal keeps its own background.` | The terminal program does not let a program change its background | Choose a theme that uses [the background of your terminal](themes.md) |
| Text is hard to read | The theme does not suit your background | Press `T` and choose another. `paper`, `porcelain` and `mist` are light |

See also [When Colors Are Missing](themes.md#when-colors-are-missing).

## A Key Is Ignored

The programs ignore a key when they cannot be sure that you meant it, so that a held key or a pasted text does not send orders.

| Message | Where | What to do |
|---|---|---|
| `this key may still be held down, leave it alone for two seconds and press it again` | Terminal, in a review | Wait two seconds, then press Enter once |
| `the key is held or was pressed too fast, let go and press again` | Terminal | Press the key again, more slowly |
| `text was pasted, which presses no keys here` | Terminal | Type the keys yourself |
| `too fast or held: 2 presses ignored` | Scalper | Wait a second. For a larger order set more lots with `+` instead of tapping faster |
| `keys are lower-case, is Caps Lock on?` | Scalper | Turn Caps Lock off |
| `scalping is off, a turns it on` | Scalper | Press `a`, read the window, press Enter |
| `Not now:` and a reason | Scalper | Scalping cannot be turned on until the reason is gone |

**Taps are dropped too often in the scalper.** In many terminal programs, three or more very quick taps look like a held key, and only the first one is sent. If you skipped the measurement, only one order in two seconds goes out for each key. To measure your keyboard, press `a` and then `m`, and hold the Up key for two seconds. That sends no order.

**You changed the keyboard or its settings.** The scalper then says `A key repeats evenly, like one that is held, but not as it was measured here. Press a to measure it again.` Do that.

See [Held Keys and Fast Taps](scalper.md#held-keys-and-fast-taps).

## Another Window Trades This Account

**What you see:** `WATCHING ONLY` in the first line. The terminal says `Another window on this computer (process 61153, since 06:31) trades this account. This one only watches: close the other and start again to trade here.` The scalper says `another terminal trades this account (process 61153), this one only watches`. Your numbers differ.

**Reason:** only one window on a computer can trade an account. `openalgo tui` and `openalgo scalp` both count.

**What to do:**

1. Go to the other window and quit it with `q`. If a position has a stop in the scalper, read [When You Quit](scalper-stops.md#when-you-quit) first.
2. Quit this window too, and start it again.

To scalp from the trading terminal, do not open a second window. Press `K` in the terminal.

If you cannot find the other window, the process number in the message helps. You see it in Task Manager on Windows and in Activity Monitor on macOS.

{% hint style="info" %}
This works on one computer only. If you trade the same account from two computers, neither knows about the other.
{% endhint %}

## Semi-Auto Mode

**What you see:** a command says `Order queued, not placed: approve it in the OpenAlgo Action Center (pending order 1).` The trading terminal says `NOT PLACED` and `It waits for approval in OpenAlgo`. The scalper says `OpenAlgo holds orders for approval, so keyboard scalping cannot work`.

**Reason:** the order mode on the **API Key** page of OpenAlgo is Semi-Auto. Orders then wait for you.

**What to do:**

- Approve or reject the order in the [Action Center](../new-features/action-center.md). Do not send it again: that queues a second one.
- To send orders at once, set the order mode to **Auto** on the API Key page.
- For `openalgo scalp` you need Auto. In Semi-Auto its exits wait for approval too.

In Semi-Auto mode the server also refuses to cancel or change orders and to close positions while it is live:

`Cancel order operation is not allowed in Semi-Auto mode. Please switch to Auto mode to cancel orders.`

Do this in OpenAlgo in the browser, or switch to Auto.

## The Mode Is Not Switched

You press `M` or F8, or run `openalgo analyzer toggle`, and the server stays in its mode.

| Message | What to do |
|---|---|
| `Analyzer mode cannot be switched through the API while Semi-Auto mode is on. Switch it yourself from the top bar in OpenAlgo.` | Do what it says, in the browser |
| `scalping is on, press Esc first to switch the mode` | Press Esc, then `M` |
| `its stop runs only here. In sandbox mode it would have none.` | Close the position first, with `x` or F6 |
| `is still open. F7 cancels it, F6 cancels it and closes what it bought or sold` | Cancel the open order first, with F7 |
| `waits for approval in OpenAlgo, and would be placed in the other mode after the switch` | Approve or reject the order in the Action Center first |
| `is on its way, wait for the answer` | Wait a moment and try again |
| `The mode cannot be switched now.` with `Another window on this computer trades this account.` | Switch in the other window |
| Nothing happens | `M` is a capital letter: press Shift+M, or F8. A small `m` does something else |

After any switch, read the first line. It shows the mode that the server confirmed.

## The Symbol Is Not Found

**What you see:**

- A command: `Symbol 'NOTASYMBOL' not found for exchange 'NSE'. Please verify the symbol name and ensure master contracts are downloaded.`
- The search of the terminal: `Nothing found.`
- The scalper: `NSE has no symbol ZZZZ, and no options on it. Press / to open another symbol.`

**What to do:**

1. Search for it, in the program with `/` or with a command:

```bash
openalgo symbol search --query "NIFTY 26000 CE" --exchange NFO
```

2. Check the exchange. Shares are on `NSE` or `BSE`, their futures and options on `NFO` or `BFO`, and an index such as `NIFTY` is on `NSE_INDEX`.
3. Check the expiry. Contracts that have expired are gone. `openalgo symbol expiry` lists the ones that trade now. In the scalper, `there is no expiry 01JAN30 for NIFTY on NFO, using 27DEC26` means that it took the next one.
4. Write it as OpenAlgo does, not as your broker does. See [Symbol Format](../symbol-format.md).
5. If nothing at all is found, the server does not have the list of symbols yet. It loads the list after the broker login. Log in to your broker again in OpenAlgo and wait a few minutes.

## An Order Is Refused

The reason is in the message. Nothing was placed.

| Message or case | What to do |
|---|---|
| `--price above 0 is required when --pricetype is LIMIT` | Give a price |
| `--trigger-price is required when --pricetype is SL` | Give the trigger price too |
| `is not one of: MIS, CNC, NRML` | Use one of the values it lists |
| `required (see 'openalgo order place --help' for examples)` | Give the flags it names |
| The quantity is no multiple of the lot size | `openalgo symbol get` shows the lot size |
| `MIS` in sandbox mode after the square-off time | Use `CNC` for equity, `NRML` for futures and options |
| `the position would be too large: 201, and the limit is 20` in the scalper | Close a part, or start the scalper with a larger `--max-lots` |
| The broker rejected it: too little margin, market closed, price outside the limits | See the reason in the order book: `4` in the terminal, or `openalgo order list` |

## An Order Is UNKNOWN

**What you see:** the terminal or the scalper marks an order `UNKNOWN`. A command says `outcome unknown`.

**Reason:** the order was sent, but the answer of the server was lost, for example because the connection broke. The order may have been placed, or not.

**What to do:**

1. **Do not send it again yet.** That can double the order.
2. Look at the order book and the trade book of your broker, or use:

```bash
openalgo order list
openalgo order trades
```

3. If the order is there, it was placed. Cancel it, or close the position, if you do not want it.
4. Only if it is not there, send it again.

Commands and the trading terminal do not send it a second time by themselves. The terminal searches the order book and changes the state when it knows more. If you send a similar order meanwhile, the review says `Sending again can double it.` and asks for `y`.

**The scalper is different when it closes a whole position.** If it finds no such order and the position is still there, it sends the close again, up to three times. It never repeats an entry by itself. It can ask you what to do: see [Questions It Asks](scalper-stops.md#questions-it-asks).

## An Alarm in the Scalper

Windows such as `STOPS ARE NOT WORKING` or `A POSITION HAS NO STOP` need you at once. [Alarms](scalper-stops.md#alarms) explains each one.

## Full-Screen Programs in a Script

`openalgo tui is a full-screen program for a person at a terminal` means that you started it in a script, or sent its output into a file. Use the [commands](command-reference.md) there.

## Still Not Solved

- `openalgo update` installs the newest version. The [changelog](https://github.com/marketcalls/openalgo-cli/blob/main/CHANGELOG.md) says what was corrected.
- Add `--debug` to a command to see the request and the answer. The API key is hidden.
- The full-screen programs write a log: `terminal/tui.log` and `scalp/scalp.log` in the [folder with the settings](authentication.md#configuration-files). The API key is not in it.
- Report a fault of the CLI at [GitHub Issues](https://github.com/marketcalls/openalgo-cli/issues). Say your system, the version and the exact message. Remove account numbers and amounts first, and never post the API key.
