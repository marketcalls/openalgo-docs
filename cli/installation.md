---
description: Install the OpenAlgo CLI on Windows, macOS and Linux step by step, check it, update it and remove it
---

# Installation

You install the CLI with one line in a terminal window. A terminal is a window in which you type a command and press Enter. You do not need to have used one before.

## What You Need

- A running OpenAlgo server that is logged in to your broker. It can be on this computer or on another one.
- An API key from that server. In OpenAlgo in the browser, open the profile menu and choose **API Key**.
- Windows 10 or newer, macOS 12 or newer, or Linux, on a 64-bit Intel, AMD or ARM processor.

## Install

Follow the steps for your system. Copy each line as a whole.

### Windows

1. Press the Windows key, type `terminal` and press Enter. This opens **Windows Terminal**, which is part of Windows 11. On Windows 10, install it for free from the Microsoft Store.
2. Look at the line where you type. It begins with `PS`, which means PowerShell. If it does not, type `powershell` and press Enter.
3. Copy this line, paste it with Ctrl+V or a right click, and press Enter:

```powershell
irm https://raw.githubusercontent.com/marketcalls/openalgo-cli/main/install.ps1 | iex
```

4. Wait for `Installed openalgo` and the folder it was put into. This is `Programs\openalgo` in your local application data, so you need no administrator rights.

You can go on in this window. Other terminal windows that were open before do not know the program yet: close them and open new ones.

{% hint style="info" %}
On Windows 10 the old PowerShell window can also install the CLI and run commands. For `openalgo tui` and `openalgo scalp` use Windows Terminal, because the old window can draw their frames and colors wrongly.
{% endhint %}

### macOS

1. Press Cmd+Space, type `terminal` and press Enter.
2. Copy this line, paste it with Cmd+V, and press Enter:

```bash
curl -fsSL https://raw.githubusercontent.com/marketcalls/openalgo-cli/main/install.sh | sh
```

3. Wait for `Installed openalgo` and the folder it was put into.
4. If it also says that the folder `is not on your PATH yet`, copy the line that it prints below, paste it and press Enter. Then open a new terminal window. You do this only once.

### Linux

1. Open the terminal of your desktop. On many systems this is Ctrl+Alt+T.
2. Copy the same line as for macOS, paste it with Ctrl+Shift+V, and press Enter:

```bash
curl -fsSL https://raw.githubusercontent.com/marketcalls/openalgo-cli/main/install.sh | sh
```

3. Go on with steps 3 and 4 of [macOS](#macos).

The script needs `tar`, and `curl` or `wget`. If you have only `wget`, use `wget -qO- https://raw.githubusercontent.com/marketcalls/openalgo-cli/main/install.sh | sh`.

## Log In

Type this and press Enter:

```bash
openalgo profile login
```

It asks two things:

1. **OpenAlgo host.** Press Enter when OpenAlgo runs on this computer at `http://127.0.0.1:5000`. Otherwise type the address, for example `https://algo.example.com`.
2. **API key.** Paste the key and press Enter. The key is not shown while you paste it.

The program tests the key with your server and then says `Logged in to default` with the address. You do this once. [Authentication and Profiles](authentication.md) has the details.

## Check

```bash
openalgo version
openalgo doctor
```

`version` prints the number of the version. `doctor` checks your settings, the server, the API key, the broker login and the mode, and says whether there is an update. A check that is fine starts with `[ok]`. If it starts with `[FAIL]`, that line, or the one below it, says what to do.

<figure><img src="../.gitbook/assets/openalgo-cli-35-doctor.png" alt="openalgo version prints 0.1.0, and the first checks of openalgo doctor start with ok: settings, connection, broker login and mode"><figcaption></figcaption></figure>

If a check fails, see [Troubleshooting](troubleshooting.md). If all is well, open the [trading terminal](terminal.md#your-first-order):

```bash
openalgo tui
```

The window needs at least 80 columns by 24 rows.

## Update

```bash
openalgo update
```

It shows the new version and asks before it installs. Type `y` and press Enter. `openalgo update --yes` does not ask, and `openalgo update --check` only looks.

Close `openalgo tui` and `openalgo scalp` first: an open window goes on with the old version. The stops of the scalper do not run while it is closed.

If you come from a version before v0.1.0: it needs macOS 12 or newer, and `LIMIT` and `SL` orders without a price above 0 are now refused before they are sent. The [changelog](https://github.com/marketcalls/openalgo-cli/blob/main/CHANGELOG.md) names every change.

If `openalgo update` in v0.0.1 or v0.0.2 stops with `GitHub API returned 403`, install again with the command from the top of this page. That replaces the old version and keeps your profiles.

## Remove

1. Close your open windows. If a position has a stop in `openalgo scalp`, first close the position or [leave a stop order at the broker](scalper-stops.md#when-you-quit). Without the program nothing watches it.
2. Remove the [agent skill](#agent-skill). A skill that you edited stays:

```bash
openalgo skill uninstall
```

3. Delete the program:
   - **Windows:** delete the folder `%LOCALAPPDATA%\Programs\openalgo`. Then open Settings, search for "Edit environment variables for your account", and remove this folder from `Path`.
   - **macOS and Linux:** `command -v openalgo` prints where the program is. Delete that file.
4. Your settings stay, with the **API key** and the saved stops. To delete them too:

```powershell
Remove-Item -Recurse $HOME\.config\openalgo
```

```bash
rm -r ~/.config/openalgo
```

The first line is for Windows, the second for macOS and Linux. The API key itself stays valid until you make a new one in OpenAlgo. Nothing changes on the server: open orders, positions and strategies go on.

## Agent Skill

The installer also writes a small text file, the [agent skill](ai-agents.md#the-agent-skill), for the coding agents it finds on your computer. If you do not use coding agents, there is nothing to do. To install without it:

```powershell
$env:OPENALGO_NO_SKILL = "1"; irm https://raw.githubusercontent.com/marketcalls/openalgo-cli/main/install.ps1 | iex
```

```bash
curl -fsSL https://raw.githubusercontent.com/marketcalls/openalgo-cli/main/install.sh | OPENALGO_NO_SKILL=1 sh
```

## Installer Settings

Set these variables in the same way:

| Variable | Purpose |
|---|---|
| `OPENALGO_CLI_VERSION` | Version to install, for example `v0.1.0`. Default: the latest |
| `OPENALGO_INSTALL_DIR` | Folder to install to. Default: `%LOCALAPPDATA%\Programs\openalgo` on Windows; `/usr/local/bin` on macOS and Linux, or `~/.local/bin` when that is not writable |
| `OPENALGO_NO_SKILL` | `1` leaves out the agent skill |

### macOS 11

v0.0.3 is the last version for macOS 11. It has the commands, but not `openalgo tui` and `openalgo scalp`:

```bash
curl -fsSL https://raw.githubusercontent.com/marketcalls/openalgo-cli/main/install.sh | OPENALGO_CLI_VERSION=v0.0.3 sh
```

## The Programs Are Not Signed

The programs carry no signature of a publisher that Windows or macOS knows. The install scripts compare each download with the checksum of the release and stop when it does not match. Use them, or `openalgo update`, rather than a download with your browser.

If you do download a file from the [releases page](https://github.com/marketcalls/openalgo-cli/releases), compare it with `checksums.txt` there. Your system can then refuse to open the program: see [macOS refuses to open the program](troubleshooting.md#macos-refuses-to-open-the-program).

## Go and Source

For developers. Only these ways need Go, version 1.26 or newer:

```bash
go install github.com/marketcalls/openalgo-cli/cmd/openalgo@latest
```

```bash
git clone https://github.com/marketcalls/openalgo-cli.git
cd openalgo-cli
make build            # program at bin/openalgo
```

`go install` puts the program into `$(go env GOPATH)/bin`, usually `~/go/bin`. That folder must be on your `PATH`. It does not write the agent skill: run `openalgo skill install` if you want it. A Homebrew formula is not published yet.

## Shell Completion

With completion, the Tab key completes commands, flags and values such as `NSE` or `LIMIT`. `openalgo completion` prints the script for your shell, and its help says where to save it:

```bash
openalgo completion zsh --help
openalgo completion bash --help
openalgo completion fish --help
openalgo completion powershell --help
```
