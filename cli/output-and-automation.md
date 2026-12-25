---
description: Get OpenAlgo data as JSON or CSV, preview orders, handle errors, and run commands from scripts and scheduled jobs
---

# Output, Errors and Automation

This page is for those who put the answers into a spreadsheet, or write a script. To trade by hand, use the [trading terminal](terminal.md).

Commands that call the API, such as `order`, `account` and `data`, print the JSON answer of OpenAlgo on stdout and errors as JSON on stderr, and end with an [exit code](#exit-codes).

`version`, `doctor`, `profile`, `skill`, `chart open`, `update`, `completion` and help print plain text. Only `openalgo update --check` prints JSON.

The symbols, dates and order numbers below are examples. Use an expiry that still trades: `openalgo symbol expiry` lists them.

## Output Formats

| Flag | Effect |
|---|---|
| (none) | The OpenAlgo JSON response, pretty-printed |
| `--csv` | The list inside the response as CSV |
| `--jq <expr>` | Apply a jq expression. No external `jq` install is needed. |
| `--schema` | Print the response fields for the command without calling the API |
| `--quiet`, `-q` | Suppress warnings, hints, and color, leaving only data |

All flags: [Global Flags](command-reference.md#global-flags).

```bash
openalgo position list
openalgo position list --csv
openalgo order list --jq '.data.orders[] | {orderid, symbol, order_status}'
openalgo account funds --quiet
openalgo data history --symbol NIFTY --exchange NSE_INDEX --interval D --start-date 2025-01-01 --end-date 2026-09-25 --timeout 120
openalgo order list --schema
```

`--jq` prints a text with its double quotes, for example `"SBIN"`.

Set `OPENALGO_OUTPUT=csv` to make CSV the default, and `OPENALGO_QUIET=1` to make quiet mode the default.

To open an answer in a spreadsheet, save it as a file. macOS and Linux:

```bash
openalgo position list --csv > positions.csv
```

PowerShell:

```powershell
openalgo position list --csv | Set-Content positions.csv
```

### CSV

`--csv` turns the list in the answer into rows, for example the orders of the order book or the strikes of an option chain. A value inside another one gets a column name with a dot (`ce.ltp`), an array is written as JSON text, numbers stay exactly as the server sent them, and a list of plain values, such as expiry dates, becomes one column.

`--jq` runs before `--csv`, so you can select and rename columns first:

```bash
openalgo order list --csv --jq '[.data.orders[:5][] | {orderid, symbol, action, quantity, price, order_status}]'
openalgo option chain --underlying NIFTY --exchange NSE_INDEX --expiry-date 29SEP26 --strike-count 2 \
  --csv --jq '[.chain[] | {strike, ce_label: .ce.label, ce_ltp: .ce.ltp, pe_ltp: .pe.ltp, pe_label: .pe.label}]'
```

<figure><img src="../.gitbook/assets/openalgo-cli-05-csv-options.png" alt="Order book and option chain rendered as CSV, and an ATM option symbol resolved"><figcaption></figcaption></figure>

Non-JSON responses, such as `symbol instruments --format csv`, `data ticker --format txt` and `portfolio tearsheet` (HTML), are written to stdout verbatim. `--jq` on them is an error.

### Schemas

`--schema` shows the fields of the answer of any API command, also of `stream` commands, without a network call. Look there for the names you need in `--jq`.

```bash
openalgo order place --schema
openalgo option chain --schema
openalgo stream ltp --schema
```

## Dry Run

Every command that changes something accepts `--dry-run`. It checks the flags, prints the JSON that would be sent, without the API key, and ends without sending it. The raw `openalgo api` has no `--dry-run`.

```bash
openalgo order place --symbol SBIN --exchange NSE --action BUY --quantity 1 \
  --product CNC --pricetype LIMIT --price 950 --dry-run
```

```json
{
  "action": "BUY",
  "exchange": "NSE",
  "price": 950,
  "pricetype": "LIMIT",
  "product": "CNC",
  "quantity": 1,
  "strategy": "openalgo-cli",
  "symbol": "SBIN"
}
```

So a script or an agent can propose an order with `--dry-run`, and the same command runs without it only after you agree. The [pictures in the Command Reference](command-reference.md#from-preview-to-status) show this step by step.

## Errors

Errors are JSON on stderr with the fields `error`, `status`, `hint`, `method`, and `path`:

```json
{
  "error": "Invalid openalgo apikey",
  "status": 403,
  "hint": "Either the broker session has ended or the API key is wrong; OpenAlgo reports both the same way. First check the broker login in the OpenAlgo dashboard, because sessions usually end daily. If the broker is logged in, copy the key from API Key in the dashboard and run `openalgo profile login`. `openalgo doctor` tells the two apart.",
  "method": "POST",
  "path": "/api/v1/funds"
}
```

OpenAlgo can return HTTP 200 with `{"status":"error"}`. The CLI treats that as an error too. When the server cannot be reached, `status` is `0`.

<figure><img src="../.gitbook/assets/openalgo-cli-07-schema-errors.png" alt="The response schema for order place, and a structured error with exit code 1 for an unknown symbol"><figcaption></figcaption></figure>

### Exit Codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | API or general error |
| `2` | Refused (HTTP 401 or 403), or no API key: the broker login has ended, the key is wrong, or Semi-Auto mode does not allow the action |

Scripts should check the exit code rather than parse stderr. Do not repeat a command after exit code `2`; read the `hint` and fix the cause first. [Troubleshooting](troubleshooting.md) lists the common messages.

macOS and Linux:

```bash
if ! openalgo ping --quiet > /dev/null; then
  echo "OpenAlgo is not ready"
  exit 1
fi
```

PowerShell:

```powershell
openalgo ping --quiet | Out-Null
if ($LASTEXITCODE -ne 0) {
  "OpenAlgo is not ready"
  exit 1
}
```

## Queued Orders

In Semi-Auto mode an order command succeeds, but the order waits in the [Action Center](../new-features/action-center.md). The CLI says so on stderr (`--quiet` hides it), and the response has `"mode": "semi_auto"` and a `pending_order_id`. A placed order has an `orderid` instead, or a `trigger_id` for `gtt place`. Do not send a queued order again: that queues a second one.

## Retries and Duplicate Orders

The CLI repeats a request only when that cannot place an order twice. It tries up to three times, waits longer each time, and follows `Retry-After` on 429.

| Request type | Retried on |
|---|---|
| Read-only (quotes, books, funds, history) | 429, 502, 503, 504, and 500 responses without an OpenAlgo error body |
| Backtests, `portfolio holdings`, `sector rotation` | As above, but not 504 |
| State-changing (orders, cancels, toggles, strategy start and stop), messages, and raw `openalgo api` calls | 429 only |

An order is not sent again after a server error, because the broker may already have accepted it. **Check `openalgo order list` and `openalgo order trades` before you send an order again yourself** when:

- the message starts with `outcome unknown`. The request timed out or lost its connection after it was sent, or a gateway answered 502, 503 or 504.
- the `status` is 500.
- one item in the `results` of a basket or of several legs says that the order may have been placed.

A rate-limit 429 is refused before the request is handled. With the optional gthread worker, the server also answers 429 when the broker is busy; a single order was then not sent. After a batch or an account-wide command, check the result of each item and the order book before you repeat it.

See [Rate Limiting](../api-documentation/v1/rate-limiting.md) for the server's limits.

## JSON-Valued Flags

Flags that carry arrays or objects take literal JSON, `@path/to/file.json`, or `-` for stdin:

| Flag | Commands | Shape |
|---|---|---|
| `--orders` | `order basket` | Array of orders |
| `--legs` | `option multi-order` | Array of 1 to 20 legs |
| `--positions` | `account margin` | Array of 1 to 50 positions |
| `--symbols` | `data quotes`, `option multi-greeks` | Array of `{symbol, exchange}` |
| `--holdings` | `portfolio backtest`, `portfolio tearsheet` | Array of 1 to 50 `{symbol, weight}` |
| `--instruments` | `sector rotation` | Array of up to 40 `{symbol, exchange}` |
| `--charges` | `portfolio backtest`, `portfolio tearsheet`, `sip backtest` | Object |
| `--phones` | `whatsapp notify` | Array of up to 5 phone numbers |
| `--preferences` | `chart set` | Object |
| `--filters` | `telegram broadcast` | Object |

```bash
openalgo data quotes --symbols '[{"symbol":"RELIANCE","exchange":"NSE"},{"symbol":"INFY","exchange":"NSE"}]'
openalgo order basket --orders @basket.json
cat legs.json | openalgo option multi-order --underlying NIFTY --exchange NSE_INDEX --expiry-date 27OCT26 --legs -
```

Array flags must be JSON arrays. `--help` lists the item fields each one needs.

### Quotes on Windows

The examples on these pages use the quotes of macOS and Linux. In PowerShell 7.3 or newer they work unchanged. To see your version, type `$PSVersionTable.PSVersion`.

A file or stdin works in every version and needs no special quotes. Put quotes around the file name:

```powershell
Set-Content basket.json '[{"symbol":"SBIN","exchange":"NSE","action":"BUY","quantity":1,"product":"CNC"}]'
openalgo order basket --orders "@basket.json" --dry-run
```

In Windows PowerShell 5.1, which is part of Windows, write `\"` for each double quote inside single quotes:

```powershell
openalgo order list --jq '.data.orders[] | select(.order_status == \"open\")'
```

The Command Prompt needs double quotes outside and `\"` inside:

```bat
openalgo order list --jq ".data.orders[] | select(.order_status == \"open\")"
```

## Raw API Access

`openalgo api [METHOD] <path>` calls any endpoint, also those that have no command of their own. It skips the checks of the other commands, such as the price of a `LIMIT` order. Paths are relative to `/api/v1`, and the API key is added for you: to the JSON body for POST, and to the `apikey` query parameter for GET. The method defaults to POST, or to GET when only `--query` is given.

| Flag | Purpose |
|---|---|
| `--body` | JSON request body: an object, `@file`, or `-` for stdin |
| `--query` | Query string to append, for example `exchange=NSE&format=json` |

```bash
openalgo api POST /funds
openalgo api POST /quotes --body '{"symbol":"RELIANCE","exchange":"NSE"}'
openalgo api GET /instruments --query "exchange=NSE"
echo '{"symbol":"SBIN","exchange":"NSE"}' | openalgo api POST /depth
openalgo api POST /quotes --body @quote.json --csv
```

Piped or redirected stdin is also read as the body. Piped stdin that stays silent for 2 seconds counts as no body, so an inherited open pipe never hangs the command. With `--csv`, the response's `data` field is rendered as rows.

## Destructive Commands

These commands act immediately on everything in scope, with no confirmation:

| Command | Effect |
|---|---|
| `openalgo position close-all` | Squares off every open position in the account, across all exchanges. `--strategy` is a tag, not a filter. |
| `openalgo order cancel-all` | Cancels every open order in the account. |
| `openalgo strategy stop --strategy-id N`, `openalgo strategy close-all --strategy-id N` | Closes every position of the strategy run at market and stops the run. |
| `openalgo analyzer toggle --mode=false` | Switches the server out of analyzer mode, so every later order is live. |

Run them with `--dry-run` first when in doubt, and check `openalgo analyzer status` before placing orders.

## Automation Recipes

Try each recipe in sandbox mode first. In a scheduled job use the full path of the program, because the job may not know your `PATH`.

### Close Everything at a Fixed Time

macOS and Linux, with cron, in the time zone of the computer it runs on:

```bash
# crontab: 15:10 on weekdays
10 15 * * 1-5 OPENALGO_API_KEY=... /usr/local/bin/openalgo position close-all --quiet >> ~/squareoff.log 2>&1
```

On Windows, open **Task Scheduler**, create a basic task with the time you want, and as the action start this program with these arguments. It uses the profile that you saved with `openalgo profile login`:

| Field | Value |
|---|---|
| Program | `%LOCALAPPDATA%\Programs\openalgo\openalgo.exe` |
| Arguments | `position close-all --quiet` |

{% hint style="warning" %}
A scheduled job works only when the computer is on and awake, and OpenAlgo is running and logged in to your broker. Do not make it your only way out of a position.
{% endhint %}

### Report Rejected Orders

macOS and Linux:

```bash
rejected=$(openalgo order list --quiet --jq '[.data.orders[] | select(.order_status == "rejected")] | length')
if [ "$rejected" -gt 0 ]; then
  openalgo telegram notify --username admin --message "$rejected rejected orders" --quiet
fi
```

PowerShell:

```powershell
$orders = (openalgo order list --quiet | ConvertFrom-Json).data.orders
$rejected = @($orders | Where-Object { $_.order_status -eq "rejected" }).Count
if ($rejected -gt 0) {
  openalgo telegram notify --username admin --message "$rejected rejected orders" --quiet
}
```

### Save the Positions of the Day

macOS and Linux:

```bash
openalgo position list --csv --quiet > "positions-$(date +%F).csv"
```

PowerShell:

```powershell
openalgo position list --csv --quiet | Set-Content "positions-$(Get-Date -Format yyyy-MM-dd).csv"
```

## Diagnostics

```bash
openalgo doctor                    # settings, server, API key, broker login, mode
openalgo account funds --verbose   # request summary on stderr
openalgo account funds --trace     # DNS, TLS, TTFB, and total timing on stderr
openalgo account funds --debug     # headers and bodies on stderr
```

The API key never appears in this output. The figures of your account do: look through it before you send it to somebody.
