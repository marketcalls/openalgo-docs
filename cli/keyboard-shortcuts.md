---
description: Every key of the trading terminal and the keyboard scalper on one page, to print and keep next to your screen
---

# Keyboard Shortcuts

All keys of `openalgo tui` and `openalgo scalp`, to print or to keep open. Both programs also show their keys when you press `?`.

**How to read it:** small and capital letters are different keys. `M` means Shift+M. Keep Caps Lock off. **SENDS** marks a key that sends something to your broker, or to the sandbox when the server is in sandbox mode.

## Keys That Send

| Program | Key | What it sends | Does it ask first? |
|---|---|---|---|
| Trading terminal | Enter in a review | Exactly what the review shows | The review is the question |
| Scalper | Up, Down, Left, Right, while scalping is on | A market order | No |
| Scalper | `r`, while scalping is on | Closes the position and opens the opposite one. Not for a position opened elsewhere | No |
| Scalper | `x` | Closes the selected position | Only for a position opened elsewhere |
| Scalper | `h` | Closes half of the selected position. Not for a position opened elsewhere | No |
| Scalper | F6 | Closes every position opened in the scalper | No |
| Scalper | F7 | Cancels every order placed in the scalper | Only for a stop order at the broker |
| Scalper | Enter in a question | What you chose, such as closing a position | It is the question |

{% hint style="danger" %}
In the scalper, `x`, `h`, F6 and F7 work also while scalping is off.
{% endhint %}

### Same Key, Different Meaning

Be careful when you change from one program to the other:

| Key | Trading terminal | Scalper |
|---|---|---|
| Arrow keys | Move in a list or a chart | Buy and sell while scalping is on |
| `h` | Hides your figures | **SENDS:** closes half of the position |
| `x` | Removes a row, or opens the review to cancel an order | **SENDS:** closes the position |
| `r` | Reads everything again | **SENDS** while scalping is on: reverses the position |
| `c` | Opens the review to close a position | Shows or hides the chart |
| `s` | Opens a sell ticket | Opens the window for stop and target |
| `a` | Sets a price alert | Opens the window that turns scalping on |

## Trading Terminal

Start it with `openalgo tui`. More about it: [Trading Terminal](terminal.md).

<figure><img src="../.gitbook/assets/openalgo-cli-23-tui-keys.png" alt="The window with the keys of the trading terminal, here those of the chart and the watchlist"><figcaption></figcaption></figure>

### Everywhere

| Key | What it does |
|---|---|
| `1` to `7` | Go to a workspace: Market, Options, Portfolio, Orders, Basket, Standing, Strategies |
| Tab | Go to the next pane |
| Shift+Tab | Go to the pane before |
| `z` | Give this pane the whole screen, or put it back |
| `:` or Ctrl+P | Search every command |
| `?` | Show all keys |
| `/` | Find a symbol |
| `b` | Open a buy ticket for the selected symbol |
| `s` | Open a sell ticket for the selected symbol |
| `a` | Set a price alert for the selected symbol |
| `w` | Put the selected symbol in the watchlist |
| `h` or F2 | Hide or show private figures. F2 also works while you type |
| `r` | Read everything again |
| `T` | Choose a [color theme](themes.md) |
| `M` or F8 | Switch the server between live and sandbox. A window asks first. F8 also works while you type |
| `K` | Open the keyboard scalper with the selected symbol |
| Esc | Close what is open, or put a message away |
| `q` | Quit |
| Ctrl+C | Quit, from anywhere |

### In Every List

| Key | What it does |
|---|---|
| Up, Down | Go up or down one row |
| Page Up, Page Down | Go up or down one page |
| Home, End | Go to the first or the last row |
| Enter | Show this symbol in chart and depth. In the basket, Enter opens the review. In Strategies, Runs and "Sent from here" it does nothing |

### Watchlist

Workspace `1`.

| Key | What it does |
|---|---|
| `+` or `=` | Add a symbol to the list |
| `x` | Remove the symbol from the list |
| `o` | Sort by name, change or volume, or as you put them |
| Shift+Up, Shift+Down | Move the symbol up or down, in your own order |
| `[` `]` | Go to the list before, or to the next one |
| `n` | Make a new list |
| `e` | Rename the list |
| `X` | Remove the whole list. Asks for `y` |

### Charts

Workspaces `1` and `2`.

| Key | What it does |
|---|---|
| `i` | Go to the next longer interval |
| `I` | Go to the next shorter interval |
| `n` | Add an indicator |
| `x` | Remove an indicator |
| `v` | Show or hide the volume |
| Left, Right | Step one candle back or forward |
| Page Up, Page Down | Step twenty candles back or forward |
| Home | Go to the oldest candle |
| End | Follow the newest candle |
| `+` or `=` | Draw the candles further apart |
| `-` | Draw the candles closer together |

### Option Chain

Workspaces `2` and `5`.

| Key | What it does |
|---|---|
| `u` | Choose the underlying |
| `e` | Go to the next expiry |
| `E` | Go to the expiry before |
| Left | Go to the call of this strike |
| Right | Go to the put of this strike |
| `m` | Go back to the money |
| `[` `]` | Show fewer or more strikes |
| `g` | Show Greeks, or bid and ask |
| `l` | Add a leg to the basket that buys one lot |
| `L` | Add a leg to the basket that sells one lot |

### Positions

Workspace `3`.

| Key | What it does |
|---|---|
| `c` | Close the whole position, or sell all of a coin. Opens a review |

### Orders

Workspace `4`.

| Key | What it does |
|---|---|
| `m` | Change the order |
| `x` | Cancel the order. Opens a review |
| `f` | Show open orders only, or all of them |
| `d` | In "Sent from here": dismiss the report |

### Basket

Workspace `5`, in the pane at the right.

| Key | What it does |
|---|---|
| Enter | Review all legs, to send them together |
| `+` or `=` | Add a lot to the leg |
| `-` | Take a lot off the leg |
| `t` | Buy instead of sell, or the other way round |
| `n` | Go to the next product |
| `e` | Change the leg in a form, for example its price |
| `x` | Remove the leg |
| `X` | Remove all legs. Asks for `y` |

### Standing Orders and Alerts

Workspace `6`.

| Pane | Key | What it does |
|---|---|---|
| Standing orders | `n` | Make a new standing order, for the selected contract or the symbol you found last. It asks when they differ |
| Standing orders | `m` | Change the standing order |
| Standing orders | `x` | Cancel the standing order. Opens a review |
| Alerts | `e` | Let an alert that rang wait again |
| Alerts | `x` | Remove the alert |
| Alerts | `t` | Send a test message |

### Strategies

Workspace `7`.

| Key | What it does |
|---|---|
| `S` | Start a run of the strategy. Opens a review |
| `X` | Stop the run and close what it holds. Opens a review |

### Ticket and Other Forms

| Key | What it does |
|---|---|
| Tab or Down | Go to the next field |
| Shift+Tab or Up | Go to the field before |
| Right or Space | Next choice |
| Left | Choice before |
| Enter | Go on to the review. For an alert: set it |
| Esc | Close |

While you type a text or a number, Left, Right, Home, End, Backspace and Delete work as usual. Ctrl+A goes to the start, Ctrl+E to the end, Ctrl+U deletes what is before the cursor, and Ctrl+W the word before it.

### Review

| Key | What it does |
|---|---|
| Enter | **SENDS** what the review shows: an order, a change, a cancel, a basket, or the start or stop of a run |
| `y` | Accept a warning that needs it. Then press Enter |
| Up, Down, Page Up, Page Down | Read the rest of a long review |
| Esc | Go back. Nothing is sent |

### Other Windows

| Window | Keys |
|---|---|
| Switch between live and sandbox | Enter switches to sandbox. `y` and then Enter switches to live. Esc changes nothing |
| Find a symbol, commands, color themes | Type to search, choose with Up and Down, and press Enter. Esc closes |
| A question, such as "Sure?" or "Quit?" | `y` means yes. Esc means no |
| The question before the scalper opens (`K`) | Enter opens the scalper. Esc stays here |
| All keys (`?`) | Up, Down, Page Up and Page Down scroll. Esc closes |

## Keyboard Scalper

Start it with `openalgo scalp`, or with `K` in the trading terminal. More about it: [Keyboard Scalper](scalper.md).

<figure><img src="../.gitbook/assets/openalgo-cli-34-scalp-keys.png" alt="The help window of the keyboard scalper with its keys and notes about stops and orders"><figcaption></figcaption></figure>

### Turn Scalping On and Off

| Key | What it does |
|---|---|
| `a`, then Enter | Turn scalping on. The window shows mode, symbol, product, quantity and stops first. Some terminals first ask you to hold the Up key for two seconds: no order is sent |
| Esc | Turn scalping off. This always comes first, before Esc closes a window |

### Arrow Keys

| Key | Scalping on, options | Scalping on, one symbol | Scalping off, options |
|---|---|---|---|
| Up | **SENDS:** buy the call | **SENDS:** buy | Move the strike |
| Down | **SENDS:** sell the call | **SENDS:** sell | Move the strike |
| Right | **SENDS:** buy the put | **SENDS:** buy | Choose the put |
| Left | **SENDS:** sell the put | **SENDS:** sell | Choose the call |

### Positions and Orders

| Key | What it does | Works while scalping is off |
|---|---|---|
| `x` | **SENDS:** close the selected position | Yes |
| `h` | **SENDS:** close half of the selected position, if it was opened here | Yes |
| `r` | **SENDS:** reverse the selected position, if it was opened here | No |
| F6 | **SENDS:** close every position opened here | Yes |
| F7 | **SENDS:** cancel every order placed here | Yes |
| Tab | Select the next position | Yes |
| `s` | Set stop, target and trailing stop | Yes |

### Symbol, Lots and Chart

| Key | What it does |
|---|---|
| `/` | Find a symbol |
| `1` to `9` | Open a recent symbol |
| `[` `]` | Move the strike |
| `+` or `=`, `-` | More or fewer lots for each key press |
| `e` | Next expiry |
| `p` | Next product |
| `t` | Next chart interval |
| `c` | Show or hide the chart |
| `o` | Open the chart in the browser |

### Program

| Key | What it does |
|---|---|
| `M` or F8 | Switch the server between live and sandbox. Only while scalping is off |
| `T` | Choose a [color theme](themes.md). Only while scalping is off |
| `?` | Show the keys |
| `q` | Quit, or go back to the trading terminal when you came from there |
| Ctrl+C | Quit both programs |

### Windows of the Scalper

| Window | Keys |
|---|---|
| Stop, target and trail (`s`) | Up and Down go through the fields. Type `10` for points or `5%` for percent. Tab goes to the next position and to "new entries". Enter saves. Esc cancels, but while scalping is on, the first Esc turns scalping off |
| Find a symbol (`/`) | Type, choose with Down, open with Enter |
| Switch between live and sandbox (`M`) | Enter switches to sandbox. `y` and then Enter switches to live. Esc changes nothing |
| A question | Arrow keys or Tab choose the answer. Enter gives it, and **SENDS** when the answer says so |
| [An alarm](scalper-stops.md#alarms) | Enter puts it away. Tab selects a position, and `x` still **SENDS** the close |
| Color themes (`T`) | Up and Down show a theme, Enter keeps it, Esc goes back. `x`, `h`, F6 and F7 do nothing here |
