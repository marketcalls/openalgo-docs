---
description: Connect the OpenAlgo CLI to your OpenAlgo server with a saved profile or with environment variables
---

# Authentication and Profiles

The CLI needs two things: the address of your OpenAlgo server, and an API key from that server. The key is valid only for the server that issued it, so the CLI always keeps the two together.

## Log In

1. Open OpenAlgo in the browser and log in to your broker there.
2. Open the profile menu, choose **API Key** and copy the key.
3. In a terminal window, type:

```bash
openalgo profile login
```

4. At `OpenAlgo host`, press Enter if OpenAlgo runs on this computer at `http://127.0.0.1:5000`. Otherwise type its address.
5. At `API key`, paste the key and press Enter. You see nothing while you paste. That is on purpose.

The program tests the key with the server, saves both and says `Logged in to default`. You do this once. The trading terminal, the scalper and all commands use what you saved.

{% hint style="warning" %}
Whoever has the API key can trade in your account through your server. Do not send it to anybody, and do not paste it into a chat or a prompt.
{% endhint %}

### When You Make a New Key

A new key in OpenAlgo replaces the old one. Run `openalgo profile login` again, with the same `--name` if you gave one, and paste the new key.

## Profiles

A profile is a saved address with its API key. Most people need only one, which is called `default`.

```bash
openalgo profile login                                   # default profile, http://127.0.0.1:5000
openalgo profile login --host https://algo.example.com   # remote server
openalgo profile login --host http://192.168.1.10:5000 --name office
```

| Command | Purpose |
|---|---|
| `openalgo profile login` | Save an address and API key, and make this profile the active one |
| `openalgo profile list` | List all profiles. A star marks the active one |
| `openalgo profile switch <name>` | Make another profile the active one |
| `openalgo profile logout [name]` | Remove a profile (`default` when no name is given). The key stays valid on the server |
| `openalgo -p <name> <command>` | Use a profile for one command |

`profile login` flags:

| Flag | Purpose |
|---|---|
| `--host` | Address of the OpenAlgo server. Default `http://127.0.0.1:5000`. |
| `--key` | API key. Asked for, and not shown, when omitted. |
| `--name` | Profile name. Default `default`. |
| `--no-validate` | Save without testing the key, for example while the server is off. |
| `--ws-url` | WebSocket address for live prices (`tui`, `scalp` and `stream`). Derived from `--host` by default. See [Streaming](streaming.md#websocket-url). |

Avoid `--key` on a shared computer, because the shell then keeps the key in its history.

## More Than One OpenAlgo Server

If you have another server, for example in the cloud, save a profile for each:

```bash
openalgo profile login --name home  --host http://127.0.0.1:5000
openalgo profile login --name cloud --host https://algo.example.com
```

Then choose one for a single command with `-p`, or for all commands with `profile switch`:

```bash
openalgo -p cloud position list
openalgo -p cloud tui

openalgo profile switch home
openalgo profile list
```

Each server still connects to one broker at a time. The address for live prices [follows the port of the server](streaming.md#websocket-url).

## Checking the Connection

```bash
openalgo ping      # is the key accepted, and is the broker logged in?
openalgo doctor    # settings, server, key, broker login, mode, and what to do
openalgo doctor --profile office
```

Exit code `2` means that no key is saved, or that the server refused the request. Usually the broker login has ended, which happens daily: log in to the broker again in OpenAlgo in the browser. [Exit Code 2](troubleshooting.md#exit-code-2) explains the messages.

## Environment Variables

For scripts, scheduled jobs and agents. The variables hold the key only as long as the window or the job runs, and nothing is written to disk.

macOS and Linux:

```bash
export OPENALGO_API_KEY=<your_api_key>
export OPENALGO_HOST=http://127.0.0.1:5000   # optional, this is the default
openalgo account funds --quiet
```

PowerShell:

```powershell
$env:OPENALGO_API_KEY = "<your_api_key>"
$env:OPENALGO_HOST = "http://127.0.0.1:5000"
openalgo account funds --quiet
```

| Variable | Purpose |
|---|---|
| `OPENALGO_API_KEY` | API key. When set, every profile is ignored. |
| `OPENALGO_HOST` | Server address used with `OPENALGO_API_KEY`. Default `http://127.0.0.1:5000`. |
| `OPENALGO_WS_URL` | WebSocket address for live prices (`tui`, `scalp` and `stream`). Used only with `OPENALGO_API_KEY`; profiles use their `ws_url` field. |
| `OPENALGO_PROFILE` | Profile name to use. |
| `OPENALGO_OUTPUT` | Default output format: `json` or `csv`. |
| `OPENALGO_CONFIG_DIR` | Folder for the settings. Default `~/.config/openalgo`. |
| `OPENALGO_QUIET` | `1` leaves out warnings, hints and color, also the colors of `tui` and `scalp`. |
| `OPENALGO_VERBOSE` | `1` shows a summary of each HTTP request on stderr. |
| `OPENALGO_DEBUG` | `1` shows HTTP headers and bodies on stderr, with the API key hidden. |
| `OPENALGO_TRACE` | `1` shows the HTTP timing on stderr. |

## Which Key Is Used

The CLI takes the first complete pair and never mixes the two sources:

1. `OPENALGO_API_KEY`, with `OPENALGO_HOST` (default `http://127.0.0.1:5000`).
2. The key and address of the selected profile.

`OPENALGO_HOST` or `OPENALGO_WS_URL` alone is ignored, so that a forgotten variable cannot send a saved key to another server. The one exception is `chart open`, which sends no key: without a stored key it uses `OPENALGO_HOST`.

If a command uses the wrong server, look for a forgotten `OPENALGO_API_KEY`. `profile login`, `profile switch` and `profile list` warn about it.

The API key is never printed, not even with `--dry-run`, `--verbose` or `--debug`.

## Configuration Files

| Path | Contents |
|---|---|
| `~/.config/openalgo/config.yaml` | Global settings, including the active profile |
| `~/.config/openalgo/profiles/<name>.yaml` | One profile: `host`, `api_key`, and optional `ws_url` |
| `~/.config/openalgo/terminal/` | Watchlists, alerts and settings of [`tui`](terminal.md) |
| `~/.config/openalgo/scalp/` | Settings and saved stops of [`scalp`](scalper.md) |

`~` is your user folder, on Windows too. Do not delete the folder while a position is open, because the stops of the scalper are saved there. On macOS and Linux only your user can read the profiles.
