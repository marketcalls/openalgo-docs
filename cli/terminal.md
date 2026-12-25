---
description: openalgo tui - a trading terminal with watchlists, charts, option chain, orders, baskets, alerts and strategies in a terminal window
---

# Trading Terminal (openalgo tui)

`openalgo tui` puts live prices, charts, the option chain, your orders and your positions on one screen, in a terminal window. You work with the keyboard, and you see every order in full before it is sent.

For fast trading with single keys, use the [Keyboard Scalper](scalper.md). For scripts, use the [commands](command-reference.md).

<figure><img src="../.gitbook/assets/openalgo-cli-08-tui-market.png" alt="The Market workspace: a watchlist on the left, a chart with volume and a moving average on the right, and market depth below it"><figcaption></figcaption></figure>

{% hint style="info" %}
The [Chart Trading Terminal](../new-features/trading-terminal.md) is a different program: a page of OpenAlgo in your browser.
{% endhint %}

## Open It

[Install the CLI and log in](installation.md) once. Then type:

```bash
openalgo tui
```

With [more than one OpenAlgo server](authentication.md#more-than-one-openalgo-server), name the profile:

```bash
openalgo tui --profile test
```

### Window Size

| Size of the window | What you see |
|---|---|
| Smaller than 80 columns by 24 rows | Only the mode, and a request to make the window larger |
| From 80 by 24 | One pane at a time. Its top border names the others, and Tab goes to the next one |
| From 110 by 32 | Several panes at once. This is the best way to work |

A maximized window is usually large enough. On Windows, use Windows Terminal.

### What You See

The first line, from left to right:

| Part | What it tells you |
|---|---|
| `LIVE` or `SANDBOX` | Whether orders are real or simulated. When the mode is not known, no order can be sent |
| Name of your broker | The account you are connected to. `WATCHING ONLY` means that another window trades it |
| `prices live` | The price feed works. `live prices silent` or `no live prices` means that the figures on the screen can be old |
| `P&L` | The profit or loss of your positions, as your broker reports it, moved with the live prices. It can include earlier days |

The second line lists the seven workspaces. The open one is in brackets.

Below are the **panes**, such as watchlist, chart and depth. The pane with the thick border has the keyboard: your keys work there. Tab goes to the next pane, and `z` gives one pane the whole screen.

The last line shows the most important keys for the pane you are in. The line above it shows messages; Esc puts them away.

`--` means that a figure is not known. A dimmed price is no longer live.

## Your First Order

Do this once in sandbox mode, from start to end.

1. **Check the mode.** Look at the first line. If it shows `LIVE`, press `M` (Shift+M) and then Enter. This switches the whole server to sandbox mode, [also for your other programs](#live-and-sandbox). Wait until the line shows `SANDBOX`.
2. **Add a symbol.** Press `1` for the Market workspace and then `+`. Type the symbol. When several are listed, choose one with Down. Press Enter to add it to your watchlist.
3. **Show it.** Press Enter again. Chart and depth now show this symbol. In a small window, press Tab to go to the chart.
4. **Open a ticket.** Press `b` to buy. The ticket opens as a limit order at the last price. Tab goes to the next field, and Left and Right change a choice. A number that you type replaces the one that is there.
5. **Read the review.** Press Enter. The review shows `SANDBOX`, the exact order, its value, the margin, the estimated charges and any warnings.
6. **Send it.** Press Enter once more, or Esc to go back.
7. **See the order.** Press `4`. A limit order stays open until the price is reached. `x` opens the review to cancel it.
8. **See the position.** When the order is filled, press `3`. `c` opens the review to close the position.
9. **Quit.** Press `q`.

The ticket:

<figure><img src="../.gitbook/assets/openalgo-cli-20-tui-ticket.png" alt="A buy ticket for an option in sandbox mode, with fields for side, type, lots, price and product"><figcaption></figcaption></figure>

The review:

<figure><img src="../.gitbook/assets/openalgo-cli-10-tui-review.png" alt="The review of a buy order in sandbox mode with the exact order, margin and charges, and Enter to send"><figcaption></figcaption></figure>

### The Ticket

`b` opens a buy ticket and `s` a sell ticket for the selected symbol, in every workspace.

| Field | What you set |
|---|---|
| Side | `BUY` or `SELL` |
| Type | `MARKET`: at the price it gets. `LIMIT`: at your price or better. `SL`: becomes a limit order when the trigger price is reached. `SL-M`: becomes a market order when the trigger price is reached |
| Lots or Quantity | Lots for contracts with a lot size, with the units next to it. Quantity for everything else |
| Price, Trigger | Only shown when the type needs them |
| Product | What the exchange offers, such as `MIS`, `CNC` or `NRML`. When you open the ticket from a position, its product is chosen for you |
| Show only | Shows the market a part of your quantity. Leave it empty to show all |
| Send as | `one order`; `in pieces` for a quantity above the limit of the exchange; `standing order` for [good-till-triggered](#standing-orders-and-alerts); `basket leg` to put it into the [basket](#basket) |

The top of the ticket shows the prices, the lot size, your position in this contract and the most that one order takes.

You can also click a price: an ask in Depth opens a buy ticket at that price, a bid opens a sell ticket.

### The Review

No order is sent before you press Enter in the review. A click, a pasted text or a key that you hold down never sends one.

- **Warnings** are in plain words. For example: the limit is more than 5% worse than the last price, the exchange is closed, or the order sells more than you hold.
- **Some warnings need `y` first,** and then Enter. An example is when the result of an earlier order is still not known.
- **"This key may still be held down":** wait two seconds and press Enter again.
- **"n more lines":** the review is longer than the window. Go down with the Down key; only then can you send.
- **`not known`** means that the server gave no figure. You can still send the order.
- **In sandbox mode** the margin is the one your live broker would ask for.

If something else switches the server between live and sandbox while a review is open, the review says `THIS CANNOT BE SENT`. Press Esc and open a new one.

## Live and Sandbox

In **sandbox mode**, also called analyzer mode, the server only simulates orders, at live prices. In **live mode**, orders are real, with real money.

Press `M` or F8 to switch. A window shows what will change and what stays open:

- to sandbox: press Enter
- to live: press `y` and then Enter

<figure><img src="../.gitbook/assets/openalgo-cli-11-tui-switch.png" alt="The window that asks before the server is switched from live to sandbox, with what it changes and what stays open"><figcaption></figcaption></figure>

{% hint style="warning" %}
The mode belongs to the server. A switch changes it for every program that uses this server: strategies, webhooks, scripts and other windows.
{% endhint %}

Open orders and positions stay in the mode they were made in. After a switch to sandbox, your real positions are still open at your broker, but the terminal does not show them. While the server is live, open sandbox orders do not fill and sandbox positions are not squared off.

A switch can take some time. Until it is done, the first line says `SWITCHING` and no order can be sent.

## Workspaces

Press the number to go there. The terminal opens again in the workspace where you left it.

| Key | Workspace | What you do there |
|---|---|---|
| `1` | [Market](#market) | Watch your symbols, read charts and market depth |
| `2` | [Options](#options) | Read the option chain and Greeks, chart a contract |
| `3` | [Portfolio](#portfolio) | See and close positions, see holdings and funds |
| `4` | [Orders](#orders) | Change and cancel orders, see what became of them |
| `5` | [Basket](#basket) | Put several legs together and send them in one step |
| `6` | [Standing](#standing-orders-and-alerts) | Orders that wait for days, and price alerts |
| `7` | [Strategies](#strategies) | Start and stop the strategies on your server |

Up and Down choose a row in every list. In a list of symbols, positions or orders, Enter shows the symbol in chart and depth. `/` finds a symbol from anywhere: type at least two letters. All keys are on the page [Keyboard Shortcuts](keyboard-shortcuts.md).

### Market

Press `1`. The first picture of this page shows it.

**Watchlists**

1. Press `+` and type a symbol to add it. The exchange is always shown, because the same symbol can be on two exchanges.
2. Press `o` to sort by name, change or volume, or to go back to your own order. In your own order, Shift+Up and Shift+Down move a symbol.
3. Press `x` to remove a symbol.
4. Press `n` for a new list, `e` to rename it, and `[` or `]` to go from list to list. `X` removes a whole list; `y` confirms it.

You can have 20 lists with 100 symbols each. In any workspace, `w` puts the selected symbol into the open list.

**Chart**

1. Press Tab until the chart has the thick border.
2. Press `z` to give it the whole screen. `z` again puts it back.
3. Press `i` for longer candles and `I` for shorter ones.
4. Press `n` to add an indicator, choose it and press Enter. The usual numbers are filled in: press Enter to take them, or delete them with Backspace and type your own. `x` removes an indicator.
5. Press Left and Right to read the candles one by one. End goes back to the newest.

Wide candles fall and narrow ones rise, so you can read the chart without colors too.

<figure><img src="../.gitbook/assets/openalgo-cli-21-tui-chart.png" alt="A chart on the whole screen: candles with a moving average and Bollinger bands, and volume, RSI and MACD below"><figcaption></figcaption></figure>

You can use up to four at a time:

| Indicator | Its numbers | Filled in |
|---|---|---|
| SMA, simple moving average | Candles | `20` |
| EMA, exponential moving average | Candles | `9` |
| Bollinger bands | Candles, width | `20,2` |
| RSI | Candles | `14` |
| MACD | Fast, slow, signal | `12,26,9` |

All charts share the interval, the volume and the indicators, and the terminal remembers them. A small chart without room for an indicator says `+1 pane`: press `z` to see it.

**Depth** shows the best bids and asks, the spread, open, high, low, volume and open interest. An index has no order book.

### Options

Press `2`. The chain has the calls on the left, the puts on the right, and the strikes in the middle. `*` marks the strike at the money.

<figure><img src="../.gitbook/assets/openalgo-cli-09-tui-options.png" alt="The Options workspace: calls and puts around the strike at the money, with charts of the underlying and of the selected contract"><figcaption></figcaption></figure>

1. Press `u` and type the underlying, such as an index or a stock.
2. Press `e` for the next expiry and `E` for the one before.
3. Choose a contract: Up and Down for the strike, Left for the call, Right for the put. `m` goes back to the money.
4. Press Enter to see the chart of this contract.
5. Press `b` or `s` for a ticket, or `l` or `L` to add a buy or a sell leg to the [basket](#basket).

`g` changes between bid and ask, and the Greeks: delta, implied volatility, theta, gamma and vega. A wider window shows more columns; `z` helps.

<figure><img src="../.gitbook/assets/openalgo-cli-22-tui-greeks.png" alt="The option chain on the whole screen with last price, delta, implied volatility, open interest, theta, gamma and vega for the calls and puts of each strike"><figcaption></figcaption></figure>

`]` shows more strikes and `[` fewer, up to 50 on each side. Prices are live. Open interest and Greeks are read again every ten seconds or more, and the bottom line of the chain says how old they are. The first time, a chain can take more than 20 seconds to come.

### Portfolio

Press `3`. Positions with their live P&L are at the top, holdings and funds below.

<figure><img src="../.gitbook/assets/openalgo-cli-14-tui-portfolio.png" alt="The Portfolio workspace: four positions with quantity, average, last price and total P&L, with holdings and funds below"><figcaption></figcaption></figure>

**Close a position**

1. Choose the position with Up and Down.
2. Press `c`. The review says what is closed and what it is worth now.
3. Press Enter. The whole position is closed at the market. A position larger than one order can take is closed in several orders.

**Close a part of it:** choose the position and press `s` when you bought it, or `b` when you sold it. In the ticket, enter how many lots to close; it starts with one.

**Protect it with a stop order:** open the same ticket, enter all lots of the position, choose the type `SL-M` or `SL`, and enter the trigger price. This order normally ends with the trading day.

{% hint style="warning" %}
Closing a position does not cancel its open orders, such as this stop order. They can open a new position later. The terminal tells you when some are left. Cancel them under `4`, and good-till-triggered orders under `6`.
{% endhint %}

For a coin of a spot market, `c` sells the whole free balance and asks for `y` first.

### Orders

Press `4`. You see today's orders from all programs, the trades, and the pane **Sent from here**.

<figure><img src="../.gitbook/assets/openalgo-cli-15-tui-orders.png" alt="The Orders workspace: the order book with open and completed orders, the trades, and what became of the orders sent from here"><figcaption></figcaption></figure>

**Change an order**

1. Press `f` to see only the open orders.
2. Choose the order and press `m`.
3. Change the type, the price, the trigger or the quantity. Side and product stay as they are. The quantity cannot be changed once a part is filled.
4. Press Enter for the review, and Enter to send the change.

**Cancel an order:** choose it, press `x`, and press Enter in the review.

**See why an order was rejected:** choose it. The reason is in the bottom line of the pane.

**Sent from here** shows what became of everything you sent since you opened this terminal:

| It says | What it means | What you do |
|---|---|---|
| `ACCEPTED` | OpenAlgo took it. The text next to it says whether the order is open, filled or cancelled | Nothing |
| `PARTLY PLACED` | Some orders of a basket or some pieces failed | Look at each line |
| `REFUSED` | Your broker rejected the order. The text gives the reason | Correct it and try again |
| `NOT PLACED` | OpenAlgo refused it, or it waits for [your approval](#good-to-know) | Read the reason |
| `NOTHING TO CLOSE` | There was no open position in this contract | Nothing |
| `NOT FOUND` | There was an error, and the order did not appear in the order book. Most probably it was not placed | Look at the order book of your broker before you send it again |
| `UNKNOWN` | Nobody knows yet whether the order was placed, for example because the connection broke | See below |
| `WRONG MODE` | The server changed its mode at that moment, and the order was placed in the other mode | Look at the order at once |

**When it says `UNKNOWN`:** the terminal looks for the order in the order book for up to two minutes. It never sends it again, and you should not either before you have looked at the order book of your broker. The next similar order asks for `y` first. If you quit during the search, the terminal asks first, and searches again at the next start.

`d` removes a report from the list, but not while its result is still being looked for.

### Basket

Press `5`. Here you put up to 20 orders together, such as the legs of an option spread, and send them in one step.

<figure><img src="../.gitbook/assets/openalgo-cli-16-tui-basket.png" alt="The Basket workspace: the option chain on the left and a basket with four option legs on the right"><figcaption></figcaption></figure>

1. The option chain is on the left. If it is empty, press `u` and choose the underlying.
2. Go to a contract. Press `l` to add a leg that buys one lot, or `L` for one that sells one lot.
3. Do the same for the other legs. A contract can be in the basket once: when you add it again, the new leg replaces the old one.
4. Press Tab to go to the basket. `+` and `-` change the lots, `t` changes buy and sell, `n` changes the product, and `x` removes a leg.
5. Legs are market orders. For a limit price, press `e` and change it in a form.
6. Look at the lines below the legs. They say what the legs are worth now, and with buys and sells what you pay or receive in all. For some contracts the server does not give this.
7. Press Enter for the review of all legs, and Enter to send them.

For a stock or a future, open a ticket and choose `Send as` `basket leg`.

{% hint style="warning" %}
The legs are separate orders. OpenAlgo sends the buys first, up to ten at a time. One leg can fail while the others are placed, so look at every leg under **Sent from here**.
{% endhint %}

After you send it, the basket stays on the screen but cannot be sent again as it is. The next leg you add begins a new basket. If you change an old leg instead, the whole basket can be sent again. `X` and then `y` empties it. A basket is not saved when you quit.

### Standing Orders and Alerts

Press `6`. Good-till-triggered orders are at the top, price alerts below.

<figure><img src="../.gitbook/assets/openalgo-cli-17-tui-standing.png" alt="The Standing workspace: a pair and a single good-till-triggered order at the top, and a price alert that waits below"><figcaption></figcaption></figure>

**Good-till-triggered orders** wait at your broker, for days if needed. When the price reaches the trigger, your broker places the order, even when your computer is off. In sandbox mode, OpenAlgo simulates this.

1. Choose a symbol, for example with `/`, and press `b` to buy or `s` to sell.
2. In the ticket, go to `Send as` and choose `standing order` with the Right key.
3. Enter the quantity. `MIS` is not offered, because these orders can wait for days. If no product is chosen, choose one.
4. Enter one trigger, or two:
   - `Falls to`: the order is placed when the price falls to this level.
   - `Rises to`: the order is placed when the price rises to this level.
   - With both, you have a pair, such as a stop and a target for something you hold. Normally, when one is triggered, the other is cancelled.
5. Enter the limit under each trigger, or change the type to `MARKET`.
6. Press Enter for the review, and Enter to send.

Under `6`, `m` changes the selected standing order and `x` cancels it. `n` makes a new one. If the selected order and the symbol you found last differ, it asks which of the two you mean. When your broker has no such orders through OpenAlgo, the terminal says so.

In live mode a pair asks for `y` first, because brokers handle it in different ways. With some, it can open the position at the market first, or one side can stay after the other has traded. Test it with a small quantity, and look at your orders and positions afterwards.

**Price alerts** ring when a price is reached. They never send an order.

1. Choose a symbol and press `a`, in any workspace.
2. Enter a price, such as `1550`, or a change, such as `2%`.
3. `When it` is chosen for you: `rises to`, `falls to`, or `moves` (up or down) for a change. The Right key chooses another one.
4. `Ring again`: leave it empty to ring once only. With `5` or `1%`, it can ring again after the price went back by 5 points or by 1%.
5. Add a note if you like.
6. `Send it to`: tick Telegram, WhatsApp, Slack or Discord with the Space key. Telegram asks once for your OpenAlgo user name.
7. Press Enter.

<figure><img src="../.gitbook/assets/openalgo-cli-24-tui-alert.png" alt="The window that sets a price alert, with price, direction, note and the services that get a message"><figcaption></figcaption></figure>

The messages go through the services that you set up in OpenAlgo, such as [Telegram](../trading-platform/telegram.md) or [WhatsApp](../trading-platform/whatsapp.md). They have the symbol, the level, the price and your note, and nothing about your account.

You can have 100 alerts. In their list under `6`, `t` sends a test message, `e` lets an alert that rang wait again, and `x` removes one.

{% hint style="warning" %}
Alerts work only while this terminal is open and gets prices. They do not ring while the scalper is open in its place.
{% endhint %}

### Strategies

Press `7`. You see the strategies you set up in OpenAlgo with the [Strategy RMS Engine](../new-features/strategy-rms-engine.md), their runs, and the log of the newest run.

<figure><img src="../.gitbook/assets/openalgo-cli-18-tui-strategies.png" alt="The Strategies workspace: three strategies on the left, and the runs of the selected one with their P&L on the right"><figcaption></figcaption></figure>

**Start a run**

1. Choose a strategy that starts `by hand`. One that starts `on a signal` begins by itself with its first signal.
2. Press `S` (Shift+S).
3. Choose `SANDBOX` or `LIVE` with the Right key. Nothing is chosen for you. `LIVE` needs a strategy with `allowed` in the column `LIVE RUNS`; you set this in OpenAlgo.
4. Press Enter for the review, and Enter to start. A live run asks for `y` first.

**Stop a run:** press `X` (Shift+X). This stops the run and closes everything it holds at the market, after a review.

{% hint style="danger" %}
A run has its own mode. A run started as `LIVE` sends real orders at once, also while the first line says `SANDBOX`, and without waiting for your approval in Semi-Auto mode.
{% endhint %}

## Hide Your Figures

Press `h` or F2 when somebody looks at your screen. Funds, profits, quantities, average prices, order numbers and the name of your broker are hidden at once. They show as `***`. Prices and charts stay. Press the key again to show the figures.

F2 also works while you type in a ticket. The review of a new order still shows that order, so that you can check it. The figures stay hidden at the next start too.

## Find Any Command

You do not have to learn the keys. Press `:` and type a few letters of what you want, such as `basket` or `sort`. Each line shows the command, where it works, and its key.

<figure><img src="../.gitbook/assets/openalgo-cli-19-tui-commands.png" alt="The command list after typing basket, with matching commands, their workspace and their keys"><figcaption></figcaption></figure>

Choose with Up and Down, and press Enter. A command that is not possible now is dimmed and says why. No order is sent from the list: you only get to a ticket or a review.

Some things are only here:

- turn the sound of alerts off: type `sound`
- leave the mouse to your terminal, to select and copy text: type `mouse`
- choose a chart interval from a list: type `interval` in Market or Options
- choose an expiry from a list: type `expiry` in Options or Basket

## Go to the Scalper

Press `K` (Shift+K) to open the [Keyboard Scalper](scalper.md) with the selected symbol. For an option it opens the chain and expiry of that option. Scalping is off at first: [turn it on](scalper.md#your-first-trade) there.

`q` in the scalper brings you back here, with your workspace and your basket as you left them. Ctrl+C ends both programs.

`K` asks first when a price alert is on, when the result of an order is not known, or when your figures are hidden: the scalper cannot hide them.

## Themes

Press `T` (Shift+T) to choose from 19 color themes, light and dark. You can also make your own: see [Color Themes](themes.md).

## Good to Know

- **No stops run in it.** Only an order you send protects a position: `SL`, `SL-M` or good-till-triggered. [The stops of the scalper](scalper-stops.md) run only while the scalper is open. The terminal tells you at the start when there are any.
- **One window trades.** Only one terminal or scalper on a computer trades an account. A second one shows everything and sends nothing. To trade there, close the first one and start the second one again. This does not cover another computer or the web pages of OpenAlgo.
- **No key closes all positions or cancels all orders.** Two commands do it, without a question: `openalgo position close-all` and `openalgo order cancel-all`.
- **Semi-Auto mode.** New orders, closes and baskets wait for your approval in the [Action Center](../new-features/action-center.md), and the terminal reports them as `NOT PLACED`. They run in the mode the server is in when you approve them. In live mode the server refuses to change or cancel orders: do that with your broker, or set OpenAlgo back to Auto. You can switch between live and sandbox only in OpenAlgo in the browser.
- **In OpenAlgo** its orders carry the strategy name `openalgo-tui`, so you can find them.
- **Your settings** (watchlists, theme, chart and alerts) are kept on this computer, in the config folder `.config/openalgo` of your user folder.

If something does not work, see [Troubleshooting](troubleshooting.md).
