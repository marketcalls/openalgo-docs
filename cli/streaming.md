---
description: Print live prices, market depth and order updates in a terminal window or a script, one line for each update
---

# Streaming

`openalgo stream` prints live prices or order updates as they happen. It is made for scripts and for a quick look. To watch the market, use the [trading terminal](terminal.md).

```bash
openalgo stream ltp --symbols NSE:RELIANCE,NSE:SBIN
```

Press Ctrl+C to stop. Each update is one JSON object on one line (NDJSON), so other programs can read it line by line.

| Command | Streams |
|---|---|
| `stream ltp` | Last traded price ticks |
| `stream quote` | Quote ticks: OHLC, LTP, volume, and average price |
| `stream depth` | Market depth (order book) ticks |
| `stream orders` | Order status updates for the account |

The command connects to the WebSocket server of OpenAlgo with your API key. When it ends, it unsubscribes and closes the connection. It does not connect again by itself: when the connection breaks, it ends with an error and [exit code](output-and-automation.md#exit-codes) `1`.

## Symbols

Market data streams take symbols in one of two forms:

| Flag | Form | Example |
|---|---|---|
| `--symbols` | Comma-separated `EXCHANGE:SYMBOL` list | `--symbols NSE:RELIANCE,NSE:SBIN,NSE_INDEX:NIFTY` |
| `--symbol` with `--exchange` | A single symbol | `--symbol RELIANCE --exchange NSE` |

`--exchange` also applies to bare symbols in `--symbols`. `stream depth` accepts `--depth` for the number of order book levels (`5`, `20`, `30`, `50`, or `200`, broker dependent; default `5`). On Fyers, ask for 50 levels in the symbol as well: `--symbols NSE:SBIN:50 --depth 50`. See [Depth levels](../api-documentation/v1/websockets.md#depth-levels-5-20-30-50-and-200).

`--csv` does not work with streams, and `OPENALGO_OUTPUT=csv` does not change them. Use `--jq` to choose fields.

`stream orders` takes no symbols. It reports status updates for orders on the account; the `mode` field says whether an update is `live` or `analyze` (analyzer mode).

## Ending a Stream

| Flag | Effect |
|---|---|
| (none) | Run until Ctrl+C |
| `--count N` | Exit after N data messages |
| `--duration 30s` | Exit after a duration such as `30s` or `5m` |
| `--raw` | Also print control messages (auth, subscribe, and unsubscribe acknowledgements) |

In scripts and agent sessions always give `--count` or `--duration`, so that the command ends.

## Examples

For futures and options, use an expiry that still trades.

```bash
openalgo stream ltp --symbol RELIANCE --exchange NSE --count 5
openalgo stream ltp --symbols NSE_INDEX:NIFTY --duration 30s --jq '{symbol, ltp: .data.ltp}'
openalgo stream quote --symbols NFO:NIFTY27OCT2626000CE --count 10
openalgo stream depth --symbols NSE:SBIN --depth 20 --count 1 --jq '.data.depth.buy[0]'
openalgo stream orders --duration 5m
openalgo stream orders --count 1 --jq '{orderid, order_status}'
```

`--jq` is applied to each message, so the output stays NDJSON:

```bash
openalgo stream quote --symbols NSE:SBIN,NSE:RELIANCE --count 2 \
  --jq '{symbol, ltp: .data.ltp, open: .data.open, high: .data.high, low: .data.low}'
```

<figure><img src="../.gitbook/assets/openalgo-cli-06-stream.png" alt="Two quote ticks streamed as NDJSON and shaped with --jq"><figcaption></figcaption></figure>

Other programs can read the lines while they come:

```bash
# Append ticks to a file for a trading session
openalgo stream ltp --symbols NSE:SBIN,NSE:INFY --duration 6h --quiet >> ticks.ndjson

# React to fills as they happen. The order number comes with double quotes
openalgo stream orders --quiet --jq 'select(.order_status == "complete") | .orderid' |
  while read -r id; do echo "filled: $id"; done
```

The same in PowerShell:

```powershell
# Append ticks to a file for a trading session
openalgo stream ltp --symbols NSE:SBIN,NSE:INFY --duration 6h --quiet | Add-Content ticks.ndjson

# React to fills as they happen
openalgo stream orders --quiet | ForEach-Object {
  $order = $_ | ConvertFrom-Json
  if ($order.order_status -eq "complete") { "filled: $($order.orderid)" }
}
```

For the single and double quotes of `--jq` on Windows, see [Quotes on Windows](output-and-automation.md#quotes-on-windows).

## Message Shapes

Run `--schema` on any stream command to print its message shape without connecting:

```bash
openalgo stream ltp --schema
openalgo stream orders --schema
```

Market data messages have `type`, `symbol`, `exchange`, `mode` (`1` LTP, `2` quote, `3` depth), `broker`, and a `data` object whose exact fields depend on the broker. Order updates have `type` `order_update`, `orderid`, `symbol`, `exchange`, `action`, `quantity`, `price`, `order_status`, `filled_quantity`, `average_price`, `rejection_reason`, and related fields.

## WebSocket URL

The WebSocket URL is derived from the REST host. `openalgo tui` and `openalgo scalp` use the same one:

| Host | WebSocket URL |
|---|---|
| `http://127.0.0.1:5000` | `ws://127.0.0.1:8765` |
| `http://127.0.0.1:5001` (a second server) | `ws://127.0.0.1:8766` |
| `https://algo.example.com` | `wss://algo.example.com/ws` |

For the ports 5000 to 5099 both numbers go up together. With any other port the CLI expects the WebSocket on 8765.

The server has two settings in its `.env`: `FLASK_PORT` and `WEBSOCKET_PORT`. If you changed only `FLASK_PORT`, for example to 5001, the WebSocket is still on 8765 and the CLI looks on 8766. Then save the right address:

```bash
openalgo profile login --name second --host http://127.0.0.1:5001 --ws-url ws://127.0.0.1:8765
```

See [More Than One OpenAlgo Server](authentication.md#more-than-one-openalgo-server).

Override the derived URL when your deployment differs:

| Credentials from | Override |
|---|---|
| A profile | `openalgo profile login --ws-url wss://ws.example.com`, stored as `ws_url` in the profile file |
| `OPENALGO_API_KEY` | `OPENALGO_WS_URL=wss://ws.example.com` |

With a profile, `OPENALGO_WS_URL` is ignored. See [Which Key Is Used](authentication.md#which-key-is-used).

## Diagnostics

| Flag | Shows on stderr |
|---|---|
| `--verbose` | The WebSocket URL and connect time |
| `--debug` | Every frame sent and received, with the API key redacted |

`openalgo doctor` prints the WebSocket URL that your active profile uses.

If a stream does not start, or prints nothing, see [Live Prices Are Missing](troubleshooting.md#live-prices-are-missing).

See [WebSockets](../api-documentation/v1/websockets.md) for the underlying protocol.
