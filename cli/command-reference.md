---
description: Every command of the OpenAlgo CLI with one line on what it does, an example, and the API endpoint it calls
---

# Command Reference

A command does one thing and ends. Type `openalgo`, then the group, then the command, then the values:

```bash
openalgo order list
openalgo data quote --symbol SBIN --exchange NSE
```

{% hint style="warning" %}
Commands ask nothing before they act. An order goes out when you press Enter, and it is real when the server is in live mode. Add `--dry-run` to see an order without sending it.
{% endhint %}

## All Commands

| Group | Commands | What it is for |
|---|---|---|
| `tui` | | [Trading terminal](terminal.md) on a full screen |
| `scalp` | | [Keyboard scalper](scalper.md) on a full screen |
| [`order`](#orders) | `place` `smart` `basket` `split` `modify` `cancel` `cancel-all` `status` `list` `trades` | Orders and trades |
| [`gtt`](#gtt-orders) | `place` `modify` `cancel` `list` | Good-till-triggered orders |
| [`position`](#positions) | `list` `get` `close-all` | Open positions |
| [`option`](#options) | `order` `multi-order` `symbol` `chain` `greeks` `multi-greeks` `synthetic-future` | Option orders, chain and Greeks |
| [`strategy`](#strategies) | `list` `status` `start` `stop` `close-all` `close-leg` `runs` `orders` `events` | Strategies on your server |
| [`account`](#account) | `funds` `holdings` `margin` `charges` | Money, holdings and costs |
| [`data`](#market-data) | `quote` `quotes` `depth` `history` `intervals` `ticker` | Prices and candles |
| [`symbol`](#symbols) | `get` `search` `expiry` `instruments` | Find symbols, lot sizes and expiries |
| [`market`](#market-calendar) | `holidays` `timings` | Trading days and hours |
| [`stream`](#live-streams) | `ltp` `quote` `depth` `orders` | Live prices and order updates |
| [`portfolio`](#backtests-and-analysis) | `backtest` `tearsheet` `holdings` `benchmarks` | Test a portfolio on past prices |
| [`sip`](#backtests-and-analysis) | `backtest` `frequencies` | Test a regular investment on past prices |
| [`sector`](#backtests-and-analysis) | `rotation` `options` | Strength of sectors against an index |
| [`analyzer`](#analyzer-sandbox-mode) | `status` `toggle` `pnl` | Live or sandbox mode |
| [`telegram`](#notifications) | `notify` `broadcast` `start` `stop` `users` `stats` `config get` `config set` `preferences get` `preferences set` | Telegram messages and bot |
| [`whatsapp`, `slack`, `discord`](#notifications) | `notify` | Messages to other services |
| [`chart`](#utilities) | `open` `get` `set` | Open a chart in the browser, chart settings |
| [`profile`](#profiles-and-skill) | `login` `list` `switch` `logout` | Saved servers and API keys |
| [`skill`](#profiles-and-skill) | `install` `status` `uninstall` `show` | Teach coding agents to use the CLI |
| [Single commands](#utilities) | `ping` `doctor` `update` `version` `completion` `api` `help` | Check, update and special cases |

The installed program knows its commands best:

```bash
openalgo --help-all              # every command
openalgo order --help            # one group
openalgo order place --help      # one command, with its flags and allowed values
openalgo order place --schema    # fields of the answer, without calling the server
```

<figure><img src="../.gitbook/assets/openalgo-cli-01-help.png" alt="The help of openalgo with its groups of commands"><figcaption></figcaption></figure>

## Conventions

- Every value has a `--flag`, named like the API field: `trigger_price` is `--trigger-price`.
- The symbols, dates and order numbers below are examples. Use an expiry that still trades: `openalgo symbol expiry` lists them.
- Symbols use the OpenAlgo format: equity `SBIN`, future `NIFTY27OCT26FUT`, option `NIFTY27OCT2626000CE`. See [Order Constants](../api-documentation/v1/order-constants.md).
- `--expiry-date` accepts `27OCT26` or `27-OCT-26`.
- A value that a flag does not allow is refused before anything is sent. An exchange that the CLI does not know is sent, and the server decides.
- `LIMIT` and `SL` orders need a `--price` above 0. `SL` and `SL-M` orders need a `--trigger-price` above 0.
- Orders carry the tag `openalgo-cli` in the order book, or your own with `--strategy`. It is a tag, not a filter.
- Every command that changes something accepts `--dry-run`. See [Output, Errors and Automation](output-and-automation.md#dry-run).
- Flags that take a list read it from a file too: `--orders @basket.json`. In PowerShell put quotes around it: `--orders "@basket.json"`. See [JSON-Valued Flags](output-and-automation.md#json-valued-flags).
- Endpoints below are relative to `/api/v1`. The CLI adds the API key.

## Global Flags

You can add these to a command. The last two work only directly after `openalgo`:

| Flag | Purpose |
|---|---|
| `--csv` | Output as CSV, for a spreadsheet |
| `--jq <expr>` | Show only a part of the answer (no external `jq` needed) |
| `-p`, `--profile <name>` | Use another [saved server](authentication.md#more-than-one-openalgo-server) |
| `-q`, `--quiet` | Leave out warnings, hints and color |
| `--schema` | Show the fields of the answer and exit |
| `--timeout <seconds>` | How long to wait for an answer. Default `30`, or `180` for backtests, `portfolio holdings` and `sector rotation` |
| `-v`, `--verbose` | Show HTTP request details on stderr |
| `--debug` | Show HTTP request and response headers and bodies on stderr, API key hidden |
| `--trace` | Show the HTTP timing on stderr (DNS, TLS, first byte) |
| `--help-all` | Print the full reference for every command: `openalgo --help-all` |
| `--version` | Print the CLI version: `openalgo --version` |

## Orders

| Command | What it does | Endpoint |
|---|---|---|
| `order place` | Place one order | `/placeorder` |
| `order smart` | Bring a position to the size in `--position-size`. The server works out side and quantity | `/placesmartorder` |
| `order basket` | Place several orders at once. Buys go before sells | `/basketorder` |
| `order split` | Send a large order in parts of `--splitsize`, at most 100 | `/splitorder` |
| `order modify` | Change an open order. Give all values, also the ones that stay | `/modifyorder` |
| `order cancel` | Cancel one order | `/cancelorder` |
| `order cancel-all` | Cancel every open order in the account | `/cancelallorder` |
| `order status` | Show the status of one order | `/orderstatus` |
| `order list` | Show the order book | `/orderbook` |
| `order trades` | Show the trade book | `/tradebook` |

```bash
openalgo order place --symbol SBIN --exchange NSE --action BUY --quantity 1 --product CNC --pricetype MARKET
openalgo order smart --symbol SBIN --exchange NSE --action BUY --quantity 1 --position-size 5 --product CNC
openalgo order basket --orders @basket.json
openalgo order split --symbol YESBANK --exchange NSE --action BUY --quantity 105 --splitsize 20 --product CNC
openalgo order modify --orderid 250408000989443 --symbol SBIN --exchange NSE --action BUY --product CNC --pricetype LIMIT --price 780 --quantity 1
openalgo order cancel --orderid 250408000989443
openalgo order cancel-all --dry-run
openalgo order status --orderid 250408000989443 --jq '.data.order_status'
openalgo order list --jq '.data.orders[] | select(.order_status == "open")'
openalgo order trades --csv
```

When `--product` or `--pricetype` is omitted the server uses `MIS` and `MARKET`. A stop order also needs a trigger price. This one sells when the price falls to 25000, at 24990 or better:

```bash
openalgo order place --symbol NIFTY27OCT26FUT --exchange NFO --action SELL --quantity 65 --product NRML --pricetype SL --price 24990 --trigger-price 25000
```

`basket.json` is a text file with a list of orders:

```json
[
  {"symbol": "SBIN", "exchange": "NSE", "action": "BUY", "quantity": 1, "pricetype": "MARKET", "product": "CNC"},
  {"symbol": "INFY", "exchange": "NSE", "action": "BUY", "quantity": 1, "pricetype": "MARKET", "product": "CNC"}
]
```

One order of a basket can fail while the others are placed. The answer shows the result of each. In the files for `--orders` and `--legs` the CLI checks the price but not the trigger price, so look at `trigger_price` yourself.

### From Preview to Status

First see the order with `--dry-run`, then send the same line without it, then ask for its status with the order number from the answer:

<figure><img src="../.gitbook/assets/openalgo-cli-04-order-lifecycle.png" alt="An order shown with --dry-run, then placed in sandbox mode, then checked with order status, and at the end cancelled"><figcaption></figcaption></figure>

`account charges` estimates the costs of the same order before you send it:

<figure><img src="../.gitbook/assets/openalgo-cli-36-dry-run.png" alt="A limit order shown with --dry-run, and the estimated charges for it from account charges"><figcaption></figcaption></figure>

## GTT Orders

A good-till-triggered order waits until the price reaches your trigger, and then an order is sent. `SINGLE` has one trigger. `OCO` has two, a stop and a target.

| Command | What it does | Endpoint |
|---|---|---|
| `gtt place` | Place a GTT order, for `CNC` or `NRML` only | `/placegttorder` |
| `gtt modify` | Change an active GTT order | `/modifygttorder` |
| `gtt cancel` | Cancel an active GTT order | `/cancelgttorder` |
| `gtt list` | List active GTT orders, or all with `--status all` | `/gttorderbook` |

```bash
openalgo gtt place --trigger-type SINGLE --symbol SBIN --exchange NSE --action BUY --product CNC --quantity 1 --pricetype LIMIT --price 756 --triggerprice-sl 755
openalgo gtt modify --trigger-id 123456789 --trigger-type SINGLE --symbol SBIN --exchange NSE --action BUY --product CNC --quantity 2 --price 751 --triggerprice-sl 750
openalgo gtt cancel --trigger-id 123456789
openalgo gtt list --status all --csv
```

A trigger below the last price goes into `--triggerprice-sl`, a trigger above it into `--triggerprice-tg`. An `OCO` needs both, each with its limit price:

```bash
openalgo gtt place --trigger-type OCO --symbol SBIN --exchange NSE --action SELL --product CNC --quantity 1 --price 0 --triggerprice-sl 740 --stoploss 739 --triggerprice-tg 860 --target 861
```

{% hint style="warning" %}
With some brokers, an `OCO` first opens a position at the market. Try it with a small quantity before you rely on it.
{% endhint %}

## Positions

| Command | What it does | Endpoint |
|---|---|---|
| `position list` | List the positions of today with their P&L | `/positionbook` |
| `position get` | Show the open quantity of one symbol, `0` when there is none | `/openposition` |
| `position close-all` | Close every open position in the account at once | `/closeposition` |

```bash
openalgo position list --jq '.data[] | select((.quantity | tonumber) != 0)'
openalgo position get --symbol SBIN --exchange NSE --product CNC
openalgo position close-all --dry-run
```

To close only one position, use `order smart` with both numbers at `0` and the `--product` of the position. If the position is already closed, nothing is placed:

```bash
openalgo order smart --symbol SBIN --exchange NSE --action SELL --quantity 0 --position-size 0 --product CNC
```

## Options

| Command | What it does | Endpoint |
|---|---|---|
| `option order` | Place an option order by distance from the money: `ATM`, `ITM1` to `ITM50`, `OTM1` to `OTM50` | `/optionsorder` |
| `option multi-order` | Place 1 to 20 option legs at once. Buys go before sells | `/optionsmultiorder` |
| `option symbol` | Find the option symbol for such a distance, with its lot size | `/optionsymbol` |
| `option chain` | Show the option chain, with `--with-greeks` also the Greeks | `/optionchain` |
| `option greeks` | Show implied volatility and Greeks of one option | `/optiongreeks` |
| `option multi-greeks` | The same for up to 50 options | `/multioptiongreeks` |
| `option synthetic-future` | Work out the synthetic future price | `/syntheticfuture` |

```bash
openalgo option order --underlying NIFTY --exchange NSE_INDEX --expiry-date 27OCT26 --offset ATM --option-type CE --action BUY --quantity 65 --product NRML
openalgo option multi-order --underlying NIFTY --exchange NSE_INDEX --expiry-date 27OCT26 --legs @legs.json
openalgo option symbol --underlying NIFTY --exchange NSE_INDEX --expiry-date 27OCT26 --offset ATM --option-type CE
openalgo option chain --underlying NIFTY --exchange NSE_INDEX --expiry-date 27OCT26 --strike-count 5 --with-greeks
openalgo option greeks --symbol NIFTY27OCT2626000CE --exchange NFO
openalgo option multi-greeks --symbols '[{"symbol":"NIFTY27OCT2626000CE","exchange":"NFO"},{"symbol":"NIFTY27OCT2626000PE","exchange":"NFO"}]'
openalgo option synthetic-future --underlying NIFTY --exchange NSE_INDEX --expiry-date 27OCT26
```

`legs.json` holds the legs, here a call and a put of the same strike:

```json
[
  {"offset": "ATM", "option_type": "CE", "action": "BUY", "quantity": 65, "product": "NRML"},
  {"offset": "ATM", "option_type": "PE", "action": "BUY", "quantity": 65, "product": "NRML"}
]
```

A failed leg does not stop the other legs, so check the result of each one. Quantities of futures and options must be a multiple of the lot size. `option symbol` and `symbol get` show it.

`option chain` does not say on which exchange its options are. For `NSE` and `NSE_INDEX` it is `NFO`, for `BSE` and `BSE_INDEX` it is `BFO`, and for an exchange that lists options itself, such as `NFO`, `MCX` or `CRYPTO`, it is that exchange.

## Strategies

These commands work with the strategies on your server.

| Command | What it does | Endpoint |
|---|---|---|
| `strategy list` | List the strategies (`--status`, `--query`) | `/strategy/list` |
| `strategy status` | Show the settings and the current run of one strategy | `/strategy/status` |
| `strategy start` | Start a run with `--mode sandbox` or `--mode live`, and place its entry orders | `/strategy/start` |
| `strategy stop` | Stop the run. Closes every position of the run at market | `/strategy/stop` |
| `strategy close-all` | Close every position of the run at market and stop the run | `/strategy/close_all` |
| `strategy close-leg` | Close one leg at market. The run goes on with the others | `/strategy/close_leg` |
| `strategy runs` | Show earlier runs | `/strategy/runs` |
| `strategy orders` | Show the orders of a strategy | `/strategy/orders` |
| `strategy events` | Show what happened in a run: stops, targets, errors (`--severity`, `--kind`, `--run-id`) | `/strategy/events` |

```bash
openalgo strategy list --status running
openalgo strategy status --strategy-id 12
openalgo strategy start --strategy-id 12 --mode sandbox
openalgo strategy stop --strategy-id 12
openalgo strategy close-all --strategy-id 12
openalgo strategy close-leg --strategy-id 12 --leg-id 2
openalgo strategy runs --strategy-id 12 --limit 10 --csv
openalgo strategy orders --strategy-id 12 --run-id 40 --csv
openalgo strategy events --strategy-id 12 --severity critical --limit 50
```

{% hint style="danger" %}
`--mode live` places real orders, also while the server is in sandbox mode.
{% endhint %}

## Account

| Command | What it does | Endpoint |
|---|---|---|
| `account funds` | Show available cash and used margin | `/funds` |
| `account holdings` | Show the shares you hold | `/holdings` |
| `account margin` | Work out the margin for 1 to 50 positions together. Not every broker supports this | `/margin` |
| `account charges` | Estimate brokerage, taxes and fees for one order | `/charges` |

```bash
openalgo account funds
openalgo account holdings --csv
openalgo account margin --positions '[{"symbol":"NIFTY27OCT26FUT","exchange":"NFO","action":"BUY","quantity":"65","product":"NRML","pricetype":"MARKET"}]'
openalgo account charges --symbol RELIANCE --exchange NSE --action BUY --product CNC --quantity 50 --price 1350
```

`account charges` uses the brokerage plan saved in OpenAlgo. A market order needs a `--price` too: give the price you expect.

## Market Data

| Command | What it does | Endpoint |
|---|---|---|
| `data quote` | Show the price of one symbol: last, open, high, low, bid, ask, volume | `/quotes` |
| `data quotes` | The same for several symbols | `/multiquotes` |
| `data depth` | Show the market depth | `/depth` |
| `data history` | Get past candles from your broker, or from Historify with `--source db` | `/history` |
| `data intervals` | List the candle intervals that your broker supports | `/intervals` |
| `data ticker` | Get past candles as JSON or as plain text (`--format`) | `GET /ticker/{symbol}` |

```bash
openalgo data quote --symbol NIFTY --exchange NSE_INDEX --jq '.data.ltp'
openalgo data quotes --symbols '[{"symbol":"RELIANCE","exchange":"NSE"},{"symbol":"INFY","exchange":"NSE"}]'
openalgo data depth --symbol SBIN --exchange NSE
openalgo data history --symbol NIFTY --exchange NSE_INDEX --interval 5m --start-date 2026-09-24 --end-date 2026-09-25 --csv
openalgo data intervals
openalgo data ticker --symbol NSE:SBIN --interval 5m --from 2026-09-24 --to 2026-09-25 --format txt
```

## Symbols

| Command | What it does | Endpoint |
|---|---|---|
| `symbol get` | Show one symbol with lot size, tick size and expiry | `/symbol` |
| `symbol search` | Search by name, strike, month or type | `/search` |
| `symbol expiry` | List the expiry dates of futures or options | `/expiry` |
| `symbol instruments` | Download all symbols of one exchange | `GET /instruments` |

```bash
openalgo symbol get --symbol NIFTY27OCT26FUT --exchange NFO
openalgo symbol search --query "NIFTY 26000 OCT CE" --exchange NFO
openalgo symbol expiry --symbol NIFTY --exchange NFO --instrumenttype options
openalgo symbol instruments --exchange NFO --format csv > nfo.csv
```

Only the lot size: `openalgo symbol get --symbol NIFTY27OCT26FUT --exchange NFO --jq .data.lotsize`.

## Market Calendar

| Command | What it does | Endpoint |
|---|---|---|
| `market holidays` | List the exchange holidays of a year | `/market/holidays` |
| `market timings` | Show the trading hours of a date | `/market/timings` |

```bash
openalgo market holidays --year 2026 --csv
openalgo market timings --date 2026-09-25
```

## Live Streams

These print one line for each update until you press Ctrl+C. [Streaming](streaming.md) explains them.

| Command | What it does |
|---|---|
| `stream ltp` | Last traded prices |
| `stream quote` | Prices with open, high, low and volume |
| `stream depth` | Market depth |
| `stream orders` | Changes of your orders |

```bash
openalgo stream ltp --symbols NSE:RELIANCE,NSE:SBIN --count 5
openalgo stream quote --symbols NSE:SBIN --duration 30s
openalgo stream depth --symbols NSE:SBIN --count 1
openalgo stream orders --duration 5m
```

## Backtests and Analysis

None of these commands places an order. Past results say nothing certain about the future.

| Command | What it does | Endpoint |
|---|---|---|
| `portfolio backtest` | Test a portfolio with weights on past prices | `/portfolio/backtest` |
| `portfolio tearsheet` | The same test as an HTML report for the browser | `/portfolio/tearsheet` |
| `portfolio holdings` | Analyze your holdings. Always reads the live broker account, also in sandbox mode | `/portfolio/holdings` |
| `portfolio benchmarks` | List the indexes for `--benchmark` | `GET /portfolio/benchmarks` |
| `sip backtest` | Test a regular investment (SIP) in one symbol | `/sip/backtest` |
| `sip frequencies` | List the values for `--frequency` | `GET /sip/frequencies` |
| `sector rotation` | Compare the strength of sectors or symbols with an index | `/sectorrotation` |
| `sector options` | List the values that `sector rotation` accepts | `GET /sectorrotation/options` |

```bash
openalgo portfolio backtest --holdings '[{"symbol":"RELIANCE","weight":60},{"symbol":"INFY","weight":40}]' --start-date 2023-01-01 --end-date 2025-12-31 --benchmark NIFTY --jq '.metrics'
openalgo portfolio tearsheet --holdings @holdings.json --start-date 2023-01-01 --end-date 2025-12-31 > report.html
openalgo portfolio holdings --lookback-days 730
openalgo portfolio benchmarks
openalgo sip backtest --symbol INFY --start-date 2020-01-01 --end-date 2025-12-31 --amount 5000 --include-grids=false --jq '.headline'
openalgo sip frequencies
openalgo sector rotation --benchmark NIFTY500 --timeframe weekly --csv
openalgo sector options
```

`holdings.json` holds the same list as `--holdings` in the first line. Prices come from [Historify](../new-features/historify.md) on your server; `--source api` asks the broker instead. `--brokerage-pct` is a fraction (`0.001` is 0.1 percent), but `--brokerage-percent` of `sip backtest` is a percent (`0.1` is 0.1 percent).

## Analyzer (Sandbox) Mode

| Command | What it does | Endpoint |
|---|---|---|
| `analyzer status` | Say whether the server is in sandbox mode | `/analyzer` |
| `analyzer toggle` | Switch to sandbox (`--mode=true`) or to live (`--mode=false`) | `/analyzer/toggle` |
| `analyzer pnl` | Show today's sandbox P&L of each open position. Works only in sandbox mode | `/pnl/symbols` |

```bash
openalgo analyzer status
openalgo analyzer toggle --mode=true
openalgo analyzer pnl --csv
```

`--mode=false` makes the orders of every program that uses this server real. In sandbox mode, `MIS` orders are refused after the square-off time (15:15 IST for NSE and BSE by default) until the next session; use `CNC` for equity and `NRML` for futures and options. See [API Analyzer](../new-features/api-analyzer.md).

## Notifications

First set up the service in OpenAlgo in the browser. Then these commands send messages through it.

| Command | What it does | Endpoint |
|---|---|---|
| `telegram config get` | Show the settings of the bot | `GET /telegram/config` |
| `telegram config set` | Change the settings of the bot | `POST /telegram/config` |
| `telegram start` | Start the bot | `/telegram/start` |
| `telegram stop` | Stop the bot | `/telegram/stop` |
| `telegram users` | List the linked users | `GET /telegram/users` |
| `telegram stats` | Show how much the bot is used | `GET /telegram/stats` |
| `telegram broadcast` | Message to all linked users. The server does not deliver these yet | `/telegram/broadcast` |
| `telegram notify` | Send a message to one user | `/telegram/notify` |
| `telegram preferences get` | Show which messages one user gets | `GET /telegram/preferences` |
| `telegram preferences set` | Change which messages one user gets | `POST /telegram/preferences` |
| `whatsapp notify` | Send a WhatsApp message | `/whatsapp/notify` |
| `slack notify` | Post to the Slack channel saved in OpenAlgo | `/slack/notify` |
| `discord notify` | Post to the Discord channel saved in OpenAlgo | `/discord/notify` |

```bash
openalgo telegram config get
openalgo telegram config set --broadcast-enabled=false --rate-limit-per-minute 30
openalgo telegram start
openalgo telegram stop
openalgo telegram users --csv
openalgo telegram stats --days 30
openalgo telegram broadcast --message "Markets open in 15 minutes"
openalgo telegram notify --username admin --message "Stoploss hit" --priority 9
openalgo telegram preferences get --telegram-id 123456789
openalgo telegram preferences set --telegram-id 123456789 --daily-summary=true --summary-time 15:45
openalgo whatsapp notify --self=true --message "SBIN order placed"
openalgo slack notify --message "Stoploss hit" --wait-for-delivery=true
openalgo discord notify --message "SBIN order filled"
```

For Telegram, Slack and Discord, success only means that the message was queued. With `--wait-for-delivery=true`, the command fails when Slack or Discord did not accept it. For Telegram, read the `message` field: only `Notification sent successfully` means delivered.

## Profiles and Skill

[Authentication and Profiles](authentication.md) and [AI Agents](ai-agents.md#the-agent-skill) explain these.

| Command | What it does |
|---|---|
| `profile login` | Save a server address and API key |
| `profile list` | List the saved servers |
| `profile switch` | Use another saved server from now on |
| `profile logout` | Remove a saved server |
| `skill install` | Write or update the skill for the coding agents on this computer |
| `skill status` | Say whether the skill is current |
| `skill show` | Print the skill, for any other agent |
| `skill uninstall` | Remove the skill files |

```bash
openalgo profile login --name office
openalgo profile list
openalgo profile switch office
openalgo profile logout office
openalgo skill install
openalgo skill status
openalgo skill show
openalgo skill uninstall
```

## Utilities

| Command | What it does | Endpoint |
|---|---|---|
| `tui` | Open the [trading terminal](terminal.md) | Many |
| `scalp` | Open the [keyboard scalper](scalper.md) | Many |
| `ping` | Check that the key is accepted and the broker is logged in | `/ping` |
| `doctor` | Check settings, connection, broker login, mode and agent skill, and say what to do | `/ping` and others |
| `chart open` | Open the chart of a symbol in the browser. `--no-browser` only prints the address | None |
| `chart get` | Show the saved chart settings | `GET /chart` |
| `chart set` | Change some of the saved chart settings | `POST /chart` |
| `api` | Call any endpoint yourself. See [Raw API Access](output-and-automation.md#raw-api-access) | Any |
| `update` | Look for a new version and install it (`--check`, `--yes`) | None |
| `version` | Print the version of the CLI | None |
| `completion` | Print the script for [Tab completion](installation.md#shell-completion) | None |
| `help` | Show the help of a command, like `--help` | None |

```bash
openalgo tui
openalgo scalp --symbol NIFTY --exchange NFO
openalgo ping
openalgo doctor
openalgo chart open --symbol SBIN --exchange NSE
openalgo chart get
openalgo chart set --preferences '{"theme":"dark"}'
openalgo api POST /quotes --body '{"symbol":"RELIANCE","exchange":"NSE"}'
openalgo update --check
openalgo version
openalgo completion zsh
openalgo help order place
```
