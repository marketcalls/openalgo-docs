---
description: openalgo scalp - buy and sell at the market with the arrow keys, with live prices, a chart and stops on one screen
---

# Keyboard Scalper (openalgo scalp)

`openalgo scalp` is for fast trading by hand. You buy and sell with the arrow keys, close with one key, and see price, position and last orders on one screen. It shows a call and a put side by side, or one future, stock or coin with its order book.

It can also close a position for you at a stop, a target or a trailing stop. That has its own page: [Stops, Targets and Alarms](scalper-stops.md).

{% hint style="warning" %}
Once scalping is on, one arrow key sends a market order at once, without a question. Learn the keys in [sandbox mode](terminal.md#live-and-sandbox), where orders are only simulated.
{% endhint %}

<figure><img src="../.gitbook/assets/openalgo-cli-12-scalp-options.png" alt="The scalper with a call and a put and their arrow keys at the top, a chart with lines for entry, stop and target, and the open position below"><figcaption></figcaption></figure>

## Start

[Install the CLI and log in](installation.md) once. Then name what you want to trade.

**Index options.** Name the underlying and the exchange of its options. You get the nearest expiry and the strike at the money:

```bash
openalgo scalp --symbol NIFTY --exchange NFO --lots 1 --sl 10 --target 20
```

**A stock.** One lot is one share, so set the number of shares as lots. The position limit is 20 lots unless you raise it:

```bash
openalgo scalp --symbol RELIANCE --exchange NSE --lots 50 --max-lots 200 --sl 0.5%
```

**A commodity future.** Give the exact symbol. With only the name, `CRUDEOIL`, you get its options:

```bash
openalgo scalp --symbol CRUDEOIL19JAN27FUT --exchange MCX --sl 10 --target 20
```

**Crypto:**

```bash
openalgo scalp --symbol BTCUSDFUT --exchange CRYPTO --sl 0.5% --trail 0.5%
```

**The last symbol again:**

```bash
openalgo scalp
```

Symbols are written as everywhere in OpenAlgo: see [Symbol Format](../symbol-format.md). You can also start without a symbol and find it with `/`. An index itself, such as `NIFTY` on `NSE_INDEX`, cannot be traded.

### Flags

| Flag | What it sets | Without it |
|---|---|---|
| `--symbol`, `--exchange` | What you trade. Use both together | The last symbol |
| `--expiry` | Option expiry, such as `29DEC26`. Use it with `--symbol` | The nearest |
| `--lots` | Lots for each key press | What you last set with `+` and `-`, or 1 |
| `--max-lots` | The largest position in one contract, in lots | 20 |
| `--product` | `MIS`, `NRML` or `CNC` | `MIS` for stocks, `NRML` for derivatives and crypto |
| `--sl` | Stop for new positions: `10` is points, `5%` is percent | See below |
| `--target` | Target for new positions | See below |
| `--trail` | Trailing stop for new positions | See below |
| `--no-chart` | Starts without the chart. `c` shows it | The chart, if the window has room for it |

Without `--sl`, `--target` and `--trail`, the values you saved with the `s` key count. If you saved none, new positions have no stop. If you give only one of the three flags, the other two are off. See [Set a Stop](scalper-stops.md#set-a-stop).

The window needs at least 80 columns by 24 rows. A larger one has room for the chart and the other parts at the same time.

## What You See

This is a small window with one symbol. It shows the chart. Press `c` for the full panels, with more columns and lines:

<figure><img src="../.gitbook/assets/openalgo-cli-13-scalp-single.png" alt="The scalper with one future: last price, bid and ask at the top, a chart with lines for entry, stop and target, and the open position with its last order below"><figcaption></figcaption></figure>

**First line,** from left to right:

| Part | What it tells you |
|---|---|
| Broker | The account you are connected to |
| `LIVE` or `SANDBOX` | Whether orders are real or simulated |
| Symbol, expiry, product | What the keys trade. For options you also see the price of the underlying |
| `feed ok` | Live prices arrive. `feed slow`: prices are read about once a second. `feed down` or `feed refused`: there is no live connection |
| `day` | Profit or loss of the day as your broker reports it. `--` means not reported |

**Second line:** `KEYBOARD SCALPING OFF` or `KEYBOARD SCALPING ON`, and the lots with the quantity in brackets. While it is on, the frames are thick, because the arrow keys are now orders. If it cannot be turned on, the line says why after `Not now:`.

**Prices.** For options you see the call, the put and, in a large window, a list of strikes. The chosen strike is between `>` and `<`, and `*` marks the strike at the money. For one symbol you see the order book. A price marked `slow` or `old` is not live.

**Chart.** It has a line for the entry (`ENT`), the stop (`SL`), the target (`TGT`) and the last price (`LTP`). `t` changes the interval, and `c` shows or hides the chart.

**Position.** Each open position has a row. The selected one is marked with `>`: `x`, `h`, `r` and `s` work on it.

| Column | Meaning |
|---|---|
| QTY | Plus is bought (long), minus is sold (short) |
| ENTRY | Your average price. `~` means that it is not exact yet |
| P&L | In money. `pts` means points, where the scalper does not know what a point is worth |
| STOP, TARGET | The prices at which it closes the position. `none` means no stop, `--` no target |
| Last column | What needs your attention, such as `NO STOP`, or `elsewhere` for a position that was not opened here |

**Last orders.** Each order shows its state and three more figures:

- **AVERAGE**: the price you got.
- **SLIP**: the difference to the price on the screen when you pressed. Plus means worse for you.
- **TOOK**: the time from the key press until the server accepted the order.

| State | Meaning |
|---|---|
| `waiting`, `sending`, `working` | It is on its way or not filled yet |
| `FILLED`, `PARTLY FILLED` | You got all, or a part, of the quantity |
| `REJECTED`, `CANCELLED` | The order has ended. The reason is next to it |
| `NOT SENT` | The scalper or the server refused it. There is no order |
| `NOT APPROVED` | It waits for your approval in the [Action Center](../new-features/action-center.md) |
| `UNKNOWN` | There was no clear answer, so the order may exist. The scalper looks for it. See [Questions It Asks](scalper-stops.md#questions-it-asks) |
| `NOT PLACED` | It was unknown before. No such order was found |
| `NO POSITION` | There was nothing to close |
| `IN LIVE`, `IN SANDBOX` | The order is in that mode, and the server is now in the other one |

**Messages.** Alarms come first, then the newest messages. If a key did nothing, the reason is here.

## Your First Trade

1. **Check the mode.** Look at the first line. If it shows `LIVE`, press `M` (Shift+M) and then Enter to switch the server to sandbox mode.
2. **Press `a`.** The first time, a window may ask you to hold the Up key for two seconds. This sends no order. The scalper learns how your keyboard repeats a held key.
3. **Read the next window** (see the picture). It shows the mode, the contracts, the product, the quantity of one key press and the stops. If all is right, press Enter. Esc cancels.
4. **Press Up to buy.** The position appears with its entry price. If you set a stop, it is in the column STOP.
5. **Press `x` to close the position.**
6. **Press Esc** to turn scalping off.
7. **Press `q`** to quit.

<figure><img src="../.gitbook/assets/openalgo-cli-29-scalp-turn-on.png" alt="The window that opens after a: mode sandbox, the call and the put, product, one lot, stop and target, with Enter to turn scalping on and Esc to cancel"><figcaption></figcaption></figure>

Before you do the same in live mode, go through the [checklist](scalper-stops.md#before-your-first-live-trade).

## Arrow Keys

While scalping is **on**:

| Key | Options | One symbol |
|---|---|---|
| Up | Buy the call | Buy |
| Down | Sell the call | Sell |
| Right | Buy the put | Buy |
| Left | Sell the put | Sell |

- **Without a position,** a sell key opens a short position. With options you then write the option, and the loss can be much larger than the premium.
- **Against a position,** an arrow makes it smaller or closes it. It never turns it around. Example: you hold 3 lots of the call. With lots set to 1, Down sells 1 lot. With lots set to 5, Down sells the 3 lots and no more.
- **In the same direction,** an arrow adds to the position, up to `--max-lots`. It also never holds more than the exchange takes in one order, if that limit is known.

While scalping is **off**, the arrows send no order. With options, Up and Down move the strike, and Left and Right choose the call or the put for the chart.

### Held Keys and Fast Taps

A held key sends one order, not many. What quick taps do depends on your terminal program. The line `Held keys` in the window after `a` tells you which case you have:

| `Held keys` | Quick taps |
|---|---|
| `one order each, reported by the terminal` | **Every tap is an order,** however fast. Three taps are three orders |
| `one order each, m measures again` | Two taps are two orders. Of three or more very quick taps only the first is sent |
| `1 order in 2 seconds, m measures the key` | You skipped the measurement. A second tap within two seconds is ignored. Press `m` to measure |

When taps are dropped, a message says `too fast or held`. Wait a second, then press again. For a larger order set more lots.

{% hint style="warning" %}
If your terminal needs the measurement, repeat it with `m` when you change the keyboard or its repeat speed. Otherwise a held key can send up to four orders, a few more on a busy computer, before scalping turns itself off. Long, very even tapping can do the same.
{% endhint %}

`x` and F6 act on the first press. The mouse wheel and pasted text never trade.

## Close, Halve, Reverse

| Key | What it does | While scalping is off |
|---|---|---|
| `x` | Closes the selected position | Works |
| `h` | Closes half of its lots, rounded down. One lot cannot be halved | Works |
| `r` | Reverses it: closes it, then opens the same size the other way. These are two orders | Does nothing |
| F6 | Closes every position opened here, with one order for each | Works |
| F7 | Cancels every open order placed here | Works |
| Tab | Selects the next position | Works |

These keys act at once, without a question. There are a few exceptions:

- **A position opened elsewhere,** such as in the browser: `x` asks first. `h` and `r` are refused, and F6 leaves it alone.
- **A contract that you hold from here and from elsewhere** is one position at your broker. `x`, F6 and the stop close all of it.
- **The position ends by itself,** for example at its stop: for one second `x`, `h` and `r` do nothing. They would hit the next position in the list.
- **`r`, and the close takes more than 3 seconds or fails:** the message says `will be closed but not reversed`. The scalper goes on trying to close and does not open the other side. Check that the position is gone.
- **F7 and a stop order at the broker:** it asks before it cancels that one.

{% hint style="info" %}
In the [Trading Terminal](terminal.md) `h` only hides your figures. Here it sends an order.
{% endhint %}

## Symbol, Strike and Lots

| Key | What it changes | Does scalping stay on? |
|---|---|---|
| `[` `]` | Strike down, up | Yes |
| `e` | Next expiry | Yes |
| `+` `-` | Lots for the next press. They are remembered | Yes |
| `p` | Next product, such as `MIS` and `CNC` | Yes |
| `/` | Find another symbol: type, select with Down, open with Enter | No |
| `1` to `9` | Open a recent symbol | No |
| `t`, `c` | Chart interval, chart on or off | Yes |
| `o` | Open the chart in the browser | Not if the browser comes to the front |

- **The strike does not run away.** While scalping is on, it moves only when you move it. While it is off, it follows the money until you choose a strike.
- **Look at the product** after you change the symbol. The new symbol keeps the product if its exchange has it, so options can open in `MIS` after a stock.

## When Scalping Turns Itself Off

Then the arrow keys send no more orders. The second line gives the reason. Stops go on, and `x`, `h`, F6 and F7 still work. It happens when:

- you open another symbol
- you go to another window, if your terminal program reports that
- the live price feed is lost, or the server does not answer
- the server changes between live and sandbox
- an order waits for approval, because OpenAlgo is in Semi-Auto mode
- a key repeats as if it were held
- the window becomes too small, or the computer was asleep

Press `a` and Enter to turn it on again.

## Switch Between Live and Sandbox

Turn scalping off with Esc and press `M` or F8. A window shows the mode now and after, and what stays open.

- **To sandbox:** press Enter.
- **To live:** press `y`, then Enter. From then on orders are real.

The switch is for the whole server and every program that uses it. [Live and Sandbox](terminal.md#live-and-sandbox) explains what that means.

The window refuses the switch while an order from here is on its way, waits for approval or has an unknown outcome. You also cannot leave live mode while an order, a position with a stop, or a stop order at your broker from here is open. Close or cancel them first. In Semi-Auto mode, change the mode in OpenAlgo in your browser.

**Until the server has confirmed the new mode, nothing is sent:** no order, no close, no cancel and no stop. This can take a minute. Scalping is off after it.

## From the Trading Terminal and Back

In [`openalgo tui`](terminal.md), press `K` (Shift+K). The scalper opens with the symbol you had selected. For an option it opens that chain and expiry, and for an index the last symbol of the scalper. Scalping is off, and lots, product and stops are those you last set in the scalper.

`q` brings you back to the terminal, with your workspace and basket as they were. Ctrl+C ends both programs. The price alerts of the terminal do not ring while the scalper is open.

## All Keys

Press `?` to see the keys while you trade. [Keyboard Shortcuts](keyboard-shortcuts.md#keyboard-scalper) has them on a page to print.

<figure><img src="../.gitbook/assets/openalgo-cli-34-scalp-keys.png" alt="The help window of the scalper with every key and what it does, and a note on how stops work"><figcaption></figcaption></figure>

## Good to Know

- **Orders are market orders.** The price can differ from the one on the screen, most of all in contracts with few buyers and sellers.
- **Letters are lower case.** If a key does nothing, check Caps Lock. Only `M` and `T` need Shift.
- **Windows can take your keys.** `T` opens the [color themes](themes.md) while scalping is off. There `x`, `h`, F6 and F7 do nothing until you press Esc. While you type in the search window, `x` and `h` are letters, but F6 and F7 work.
- **One window trades.** On one computer only one window trades an account, the scalper or the trading terminal. A second one says `WATCHING ONLY`. This does not cover another computer or the web pages of OpenAlgo.
- **Not the page in the browser.** The [Scalping Terminal](../new-features/fast-scalper.md) in OpenAlgo is a different program with its own stops.
- **Find its orders.** They carry the strategy name `openalgo-scalp` in OpenAlgo.
- **Coins of a spot market** cannot be sold short or reversed. `x`, `h` and F6 sell at most what you bought here.
- **Sandbox takes whole quantities only.** A coin that trades in fractions cannot be tried there.
- **Not for scripts.** It needs a person at a terminal window. For scripts, use the [commands](command-reference.md).
