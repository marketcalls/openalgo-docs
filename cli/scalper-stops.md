---
description: Stops, targets and trailing stops of openalgo scalp - how to set them, what ends them, and what each alarm means
---

# Stops, Targets and Alarms

The [Keyboard Scalper](scalper.md) can close a position for you: at a **stop** when the price goes against you, at a **target** when it goes your way, or at a **trailing stop** that follows the price. Read this page before you use it with real money.

{% hint style="danger" %}
The stops are not orders at your broker. They run only while this window is open, the computer is awake, and OpenAlgo and its prices are connected. If one of these is missing, nothing limits your loss.
{% endhint %}

## Set a Stop

**A new position has no stop unless you set one.** There are two ways.

**1. When you start,** for all new positions:

```bash
openalgo scalp --symbol NIFTY --exchange NFO --sl 10 --target 20 --trail 5
```

These values count until you quit. If you give only one or two of the three, the others are off.

**2. While you trade,** with the `s` key:

<figure><img src="../.gitbook/assets/openalgo-cli-30-scalp-stops.png" alt="The window that s opens for a call bought at 287: fields for stop, target and trail in points, and the prices 284 and 293 that they give now"><figcaption></figcaption></figure>

1. Press `s`. The window opens for the selected position, or for new entries when no position is open.
2. Look at the line **For**. Tab goes to the next position and to `new entries`.
3. Up and Down choose the field. Type the distance: `10` is points, `5%` is percent. What you type takes the place of the old value. Backspace deletes, and an empty field means off.
4. Press Enter to save. Then check the new price in the column STOP. The line **Now** in the window shows only the old one.

Esc closes the window without a change. If scalping is on, the first Esc only turns scalping off.

| For | What Enter changes |
|---|---|
| A position | Only this position, at once |
| `new entries` | The positions you open from now on. Open ones keep their stop. The values are also used at the next start |

The arrow keys do not trade while this window is open.

### Points and Percent

The distance is measured from your entry price. Example: you buy at 200.

| You type | Stop | Target |
|---|---|---|
| `10` | 190 | 210 |
| `5%` | 190 | 210 |
| `0.5%` | 199 | 201 |

For a short position it is the other way round: the stop is above the entry, the target below.

{% hint style="danger" %}
**A stop distance larger than the price is no stop.** Example: you buy an option at 8 with a stop of 10 points. The price can never fall that far. The column STOP shows `none`, the end of the row says `NO STOP`, and no alarm comes. For cheap options use percent, such as `30%`.
{% endhint %}

- **A price that is already passed is refused.** The message says so, and the old values stay.
- **When you add to a position,** the target follows the new average price. The stop moves only if that brings it closer to the price.
- **A position opened elsewhere** has no stop here until you set one with `s`.

### Trailing Stop

A trailing stop follows the price in your favor and never goes back. It begins when the price is 1 point better than your entry, or by the trail distance if that is smaller.

Example: you buy at 100, with a stop of 10 points and a trail of 5 points.

| Price | Stop | What happens |
|---|---|---|
| 100 | 90 | The normal stop, 10 points below the entry |
| 100.50 | 90 | The trail has not begun |
| 101 | 96 | The trail begins: 5 points below the best price |
| 110 | 105 | The stop follows |
| 107 | 105 | The price falls, the stop stays |
| 105 | | The position is closed |

**Always set a stop too.** A target alone never limits your loss, and a trail alone does nothing until it has begun.

**After each entry, look at the column STOP.** `none` means that nothing closes the position at a loss. The row then says `NO STOP`, also when a target is set or a trailing stop has not begun yet.

## How Stops Run

The scalper checks each new price. When the stop or the target is reached, it closes the whole position with a market order.

- **The price you get can be worse than your stop,** most of all when the price jumps.
- **The last traded price decides.** For crypto it is the best bid for a long position and the best ask for a short one.
- **Stops go on when scalping is off.** Esc turns off only the arrow keys.

| What happens | What it means for you |
|---|---|
| The window is closed, or the computer crashes | The position stays open without a stop. The stop is saved. It runs again when you start `openalgo scalp` with the same server address, API key and config folder |
| The computer sleeps | No stop runs. When it wakes up, the scalper checks the price and asks if a stop was passed |
| Only the live price feed is lost | Scalping turns off. Prices are read about once a second, so a stop can act late |
| No price comes for 10 seconds, or the server does not answer | No stop can work until that is over. The alarm [STOPS ARE NOT WORKING](#alarms) covers the screen |
| The price jumps by more than half in one step | The scalper waits up to one second for a second price, in case the first one was wrong |
| The server changes between live and sandbox | The stops of the mode you left wait until the server is back in it |
| OpenAlgo is in Semi-Auto mode | The order that closes the position waits for your approval. Do not use the scalper in this mode |
| You also set a stop in the [Scalping Terminal](../new-features/fast-scalper.md) in the browser | Both run. Use only one of them for a contract |

## When You Quit

`q` asks for each position that has a stop:

<figure><img src="../.gitbook/assets/openalgo-cli-31-scalp-quit.png" alt="The question after q with a stop running: close it, leave a stop order at the broker, leave it without a stop, or do not quit"><figcaption></figcaption></figure>

| Answer | What happens |
|---|---|
| `close it` | The position is closed at the market, then the program ends |
| `leave a stop order at the broker` | Your broker gets a stop order at your stop price. It works without this program, and normally ends with the trading day. Target and trail do not go with it |
| `leave it without a stop` | The position stays open and nothing watches it. The stop is saved for the next start |
| `do not quit` | Everything goes on. Esc does the same |

Choose with the arrow keys and press Enter. After the end, your terminal window names what is still open.

- **A position without a stop** is not asked about. It stays open.
- **The broker's stop order** is not offered for coins of a spot market, or while the position has no stop price.
- **If your broker refuses it,** the scalper tries a stop-limit order. Its limit is at least 5% beyond your stop, but it may still not fill when the price jumps. If that is refused too, the program does not end and asks again.
- **If you close the position elsewhere** while the scalper is closed, cancel the stop order at your broker too. It could open a new position.
- **At the next start** such a position shows `at broker`, and the arrow keys do not trade this contract. Press `s` to set a stop here again: the scalper first cancels the order at the broker. `x` also cancels it, and then closes the position.

## Questions It Asks

The scalper asks when it cannot know the right answer. Choose with the arrow keys and press Enter. While a question is open, the arrow keys do not trade, but `x`, `h`, F6 and F7 work.

**The price went past your stop while the program was closed or the computer slept.** Until you answer, this stop does nothing.

| Answer | What it does |
|---|---|
| `close it now` | Closes the position at the market |
| `keep it, the stop works from now on` | Sets the stop again at its distance from the **current** price. Example: you bought at 112 with a stop of 10, and the price is now 95. The new stop is 85, so you can lose more than you planned |

The same question comes when a target was passed. `keep it` then moves the target further, to its distance from the current price.

**Is it still the same position?** The average price changed while the program was not watching.

<figure><img src="../.gitbook/assets/openalgo-cli-33-scalp-same.png" alt="The question whether a position is still the same: its average price was 287 and is now 290.7, with the answers the same and a new one"><figcaption></figcaption></figure>

| Answer | When to choose it |
|---|---|
| `the same: keep stop and target as they are` | You did not trade this contract in the meantime. Some brokers work out the average price anew each day |
| `a new one: set stop and target again` | You closed it and opened it again elsewhere. Stop and target are then measured from the new price |

Until you answer, the old stop stays. After `a new one` the position counts as opened elsewhere, so `h`, `r` and F6 leave it alone. If you open a position again at the same average price, the scalper cannot notice it.

**An order has an unknown outcome.** The server gave no clear answer, and the scalper cannot find the order. **Look at the order book of your broker before you press Enter:** for an entry, `allow orders again` is already selected.

| What you see at your broker | Answer |
|---|---|
| The order is not there | For an entry: `allow orders again`. For a close: `it was never placed, go on` |
| The order is there, or you are not sure | `keep looking` |

The scalper never repeats an entry, the close of a part, or a sale of spot coins by itself. **It does repeat the close of a whole position,** up to three times, when it finds no such order for about 5 seconds and the server still shows the old size.

**More questions:**

| Question | What to do |
|---|---|
| An order waits for approval | Approve or reject it in the [Action Center](../new-features/action-center.md). If you rejected it, answer `it was refused, forget it`. If not, `keep waiting` |
| A position is not reported any more | Look at your broker. If it is closed there, answer `the position is closed, drop the stop`. If not, `keep the stop and keep looking` |
| Close a position that was opened elsewhere? | You pressed `x` on it. Enter closes all of it, Esc leaves it open |
| Cancel the stop at the broker? | You pressed F7. If you cancel it, the stop of this window takes over |

## Alarms

An alarm covers the screen, because a position may be without protection.

<figure><img src="../.gitbook/assets/openalgo-cli-32-scalp-alarm.png" alt="The alarm STOPS ARE NOT WORKING on the whole screen: no price arrives for the contract, with the open position and the keys x, F6 and Enter"><figcaption></figcaption></figure>

1. Read what it says and look at the position below it.
2. To get out, press `x` for the selected position or F6 for all that were opened here. If that does not work, close at your broker.
3. Press Enter when you have read it. A line stays in the messages until the cause is gone.

**Stops do not run:**

| Alarm | What it means | What to do |
|---|---|---|
| `STOPS ARE NOT WORKING` | There is no price, the server does not answer, or it refuses your key | Watch the price at your broker and close there if you must. Then check the connection, OpenAlgo and its broker login |
| `THE OTHER TERMINAL HAS ENDED` | This window only watched. The one that traded has ended, so no stop runs anywhere | Press `q` and start `openalgo scalp` again. It takes over positions and stops |
| `STOPS ARE FROZEN` | Someone changed the mode outside this window. The stop belongs to the mode before | Switch the server back to that mode. You can also close a live position at your broker |
| `A STOP WAS PASSED` | The price went past a stop or a target while nothing was watching | Press Enter and answer the [question](#questions-it-asks) |
| `A POSITION HAS NO STOP` | One of your last orders here may have opened a position without protection | Select it with Tab. Then set a stop with `s` or close it with `x` |
| `A POSITION IS MISSING` | The server does not report a position that has a stop | Look at your broker, then answer the question |
| `PART OF THIS PROGRAM FAILED` | An error in the program | Check your positions at your broker and start the program again |

**A position is not closed:**

| Alarm | What it means | What to do |
|---|---|---|
| `THE POSITION IS NOT CLOSED` | Closing failed three times or takes longer than 6 seconds. The alarm gives the reason. In most cases the scalper goes on trying | Close it at your broker if you must be out now |
| `NO ANSWER TO YOUR EXIT` | Nobody knows if the order to close was placed. The scalper looks for it and may [close again by itself](#questions-it-asks) | Look at your broker **before** you press `x` again or close there. A second close can open a new position |
| `YOUR EXIT IS WAITING FOR APPROVAL` | OpenAlgo is in Semi-Auto mode | Approve it in the [Action Center](../new-features/action-center.md). To close at your broker instead, reject it there first. Then change to Auto mode |

**An order is where it should not be:**

| Alarm | What it means | What to do |
|---|---|---|
| `AN ORDER COULD NOT BE CANCELLED` | It may still fill. Nothing more is sent for this contract | Cancel it at your broker |
| `THE BROKER'S STOP COULD NOT BE CANCELLED` | The stop order at the broker may still act | Cancel it at your broker |
| `A STOP ORDER MAY BE AT YOUR BROKER` | It is not known if your broker took the stop order | Look for it at your broker and cancel it. It could open a new position |
| `THE BROKER'S STOP IS MISSING` | The server does not list the stop order any more | Check at your broker, or set a new stop with Tab and `s` |
| `ORDER PLACED IN THE OTHER MODE` | The mode changed while the order was on its way. In live mode it is a real order | Check it there. Its stop works only while the server is in that mode |
| `STOP ORDER PLACED IN THE OTHER MODE` | The same, for a stop order. It could open a position there | It is cancelled when the server is back in that mode. If that does not happen, cancel it at your broker |

Two warnings appear only as a line in the messages:

| Warning | What it means | What to do |
|---|---|---|
| `THE POSITION IS NOT UP TO DATE` | The server does not show your last order yet | Check at your broker. Tab and `x` close what the server shows |
| `STOPS ARE NOT SAVED` | The disk refuses, or the saved file is damaged. Stops work now, but do not come back after a restart | Do not close the window while a position is open. Check if the disk is full |

If the second line shows `NOT WORKING` with the time since the last answer, the program itself hangs. Check your positions at your broker.

## Before Your First Live Trade

1. **Practice in sandbox mode** until you know `x`, F6 and Esc without looking.
2. **Let a stop act once** in sandbox mode, and quit once with a position open.
3. **Check that OpenAlgo is in Auto mode,** not Semi-Auto.
4. **Set stops in one place only:** here, or in the browser.
5. **Keep the computer awake.** Turn off its sleep mode and connect the power.
6. **Keep the page or app of your broker open.** Most alarms ask you to look there.
7. **Start with one lot and a stop.** After the first trade, compare position and price with what your broker shows.
