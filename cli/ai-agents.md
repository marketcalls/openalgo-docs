---
description: Use the OpenAlgo CLI from coding agents and other AI agents that can run shell commands
---

# AI Agents

Any agent that can run a shell command can use the OpenAlgo CLI, such as a coding agent or one you built yourself. It needs no MCP server, SDK or custom tool definitions.

Agents use the commands, not `openalgo tui` or `openalgo scalp`. Those are for a person and end with an error in a script.

| Property | Why it matters to an agent |
|---|---|
| Explicit `--flag` parameters | No positional guessing; flag names match the API field names |
| JSON output by default | Parsed directly, no screen scraping |
| Structured JSON errors and exit codes | `0` success, `1` API error, `2` refused |
| `--help-all` and `--schema` | The agent discovers commands and response fields at runtime |
| Checks before sending | Bad `--product` or `--pricetype` values fail locally, with the allowed values listed |
| `--dry-run` | Proposed writes can be shown to a person before they are sent |
| `--jq` | Responses are trimmed to the fields the agent needs, saving tokens |

## The Agent Skill

The skill is a text file that teaches an agent to use this CLI: check the mode, place orders safely, read errors, and leave destructive commands alone unless you ask for them. It is part of the program, so it always matches your version. The [installer](installation.md#agent-skill) writes it for you. After `go install`, or an install with `sudo`, run it yourself:

```bash
openalgo skill install                 # for the agents found on this computer
openalgo skill install --agent claude  # for one agent: claude, codex or all
openalgo skill install --project       # in the current project folder only
openalgo skill status                  # current, outdated, modified or missing
openalgo skill uninstall               # remove it
openalgo skill show                    # print it, for any other agent
```

| `--agent` | User folder | With `--project` |
|---|---|---|
| `claude` | `~/.claude/skills/openalgo-cli` | `.claude/skills/openalgo-cli` |
| `codex`, and other agents that read `.agents` | `~/.agents/skills/openalgo-cli` | `.agents/skills/openalgo-cli` |

`openalgo update` also updates the copies in the user folders. A skill you edited is not replaced without `--force`.

## Setting Up Credentials for an Agent

Give the agent credentials through environment variables so the key never appears in the conversation, the command line, or committed files:

```bash
export OPENALGO_API_KEY=<your_api_key>
export OPENALGO_HOST=http://127.0.0.1:5000
export OPENALGO_QUIET=1
```

In PowerShell:

```powershell
$env:OPENALGO_API_KEY = "<your_api_key>"
$env:OPENALGO_HOST = "http://127.0.0.1:5000"
$env:OPENALGO_QUIET = "1"
```

Then start the agent in the same window.

Alternatively, run `openalgo profile login` yourself before the session, so the agent uses the stored profile. Never paste the API key into a prompt.

## Agent-Safe Patterns

### Check the Mode Before Trading

The agent should check the mode of the server before any order:

```bash
openalgo analyzer status --quiet
```

Keep the server in analyzer (sandbox) mode while you develop an agent workflow. An agent should never go live with `openalgo analyzer toggle --mode=false` unless you ask for it.

### Dry Run, Then Send

Before every command that changes something, have the agent show the result of `--dry-run`, and send the same command only after you approve it:

```bash
openalgo order place --symbol SBIN --exchange NSE --action BUY --quantity 1 --product CNC --pricetype LIMIT --price 780 --dry-run
```

<figure><img src="../.gitbook/assets/openalgo-cli-36-dry-run.png" alt="A limit order shown with --dry-run, and the estimated charges for it"><figcaption></figcaption></figure>

### Check That an Order Was Placed

Success alone is not enough: in Semi-Auto mode the order waits for your approval, and the agent must not send it again. A placed order has an `orderid`. Then ask for its status, because the broker can still reject it:

```bash
openalgo order status --orderid 250408000989443 --jq '.data | {order_status, average_price}'
```

See [Queued Orders](output-and-automation.md#queued-orders) for the answer in Semi-Auto mode.

### Read Only What Is Needed

Full responses such as the order book or option chain can be large. Use `--schema` to learn the fields, then `--jq` to return only what the agent needs:

```bash
openalgo order list --schema
openalgo order list --jq '[.data.orders[] | select(.order_status == "open") | {orderid, symbol, action, quantity, price}]'
openalgo position list --jq '[.data[] | select((.quantity | tonumber) != 0) | {symbol, quantity, pnl}]'
openalgo data quote --symbol NIFTY --exchange NSE_INDEX --jq '.data.ltp'
```

### Never Guess Symbols

Look symbols and expiries up instead of constructing them. An expiry in an example can be over:

```bash
openalgo symbol search --query "NIFTY 26000 OCT CE" --exchange NFO
openalgo symbol expiry --symbol NIFTY --exchange NFO --instrumenttype options
openalgo option symbol --underlying NIFTY --exchange NSE_INDEX --expiry-date 27OCT26 --offset ATM --option-type CE
openalgo symbol get --symbol NIFTY27OCT26FUT --exchange NFO --jq .data.lotsize
```

### Scope with Profiles

When you have saved more than one OpenAlgo server, pass `-p` on every command so the agent cannot act on the wrong one:

```bash
openalgo -p office position list
openalgo -p office order place --symbol SBIN --exchange NSE --action BUY --quantity 1 --product CNC --dry-run
```

For a stricter boundary, start the agent with only one server's `OPENALGO_API_KEY` and `OPENALGO_HOST` in its environment.

### Bound Every Stream

`stream` commands run until Ctrl+C, which blocks an agent's shell tool. Always pass `--count` or `--duration`:

```bash
openalgo stream ltp --symbols NSE:SBIN --count 5
openalgo stream orders --duration 2m --jq '{orderid, order_status}'
```

### Handle Errors by Exit Code

- `0`: the server accepted the request. Read the answer.
- `1`: read the `error` and `hint` fields on stderr and correct the request. If the message starts with `outcome unknown`, or the `status` is 500 or higher, the order may exist: [check the order book](output-and-automation.md#retries-and-duplicate-orders) before sending it again.
- `2`: stop and tell the person; do not retry. See [Exit Codes](output-and-automation.md#exit-codes).

### Keep Destructive Commands Behind Explicit Intent

The [destructive commands](output-and-automation.md#destructive-commands), such as `position close-all`, ask nothing. Tell the agent to run them only when you ask for them by name, and set your agent program to require approval for them.

## Example Prompts

- "Check whether OpenAlgo is in analyzer mode, then show my open positions with non-zero quantity."
- "Find the ATM NIFTY call for the next weekly expiry and show me a dry run for buying one lot as NRML."
- "Pull 5-minute SBIN candles for the last week as CSV into `sbin.csv`."
- "Stream order updates for two minutes and tell me if anything is rejected."

## CLI or MCP

Use the CLI when the agent already has a shell tool, for scripted or repeatable workflows, for scheduled jobs, and when you want `--dry-run`, `--csv`, or streaming. Use [MCP](../mcp/README.md) for conversations in a chat program that supports MCP. For strategies that react to every tick, use the Python SDK or the WebSocket API: each command starts a new process.
