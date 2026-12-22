# macOS Installation

Install OpenAlgo on macOS with one command in Terminal. The command downloads OpenAlgo, sets up everything it needs, and starts it. The same command installs OpenAlgo the first time and updates it every time you run it again.

{% embed url="https://www.youtube.com/watch?v=SSF3YW9n-wo" %}

{% hint style="info" %}
The video shows the Windows install. On macOS the steps are the same: create a project folder, open a terminal in it, and paste the macOS command from [openalgo.in](https://openalgo.in).
{% endhint %}

## Before you start

* A Mac with an internet connection
* **Terminal** (included with macOS), or the terminal in Visual Studio Code
* **Git**. If Git is missing, the installer opens the macOS window that installs the Command Line Tools, which include Git
* **Python 3.12 or newer**. OpenAlgo requires Python 3.12 or newer

Visual Studio Code is optional. Any terminal works the same way.

Node.js is **not** required to run OpenAlgo. The repository ships the pre-built React frontend in `frontend/dist`. You only need Node.js (20.20+, 22.22+ or 24.13+) if you intend to rebuild the frontend yourself.

## Step 1: Create a project folder

Create a new folder where you want to keep OpenAlgo, for example `~/openalgo-new`. The folder name can be anything.

```bash
mkdir -p ~/openalgo-new
cd ~/openalgo-new
```

The installer puts OpenAlgo in an `openalgo` folder inside the folder you run it from, so the folder you choose here is where OpenAlgo will live.

## Step 2: Run the installer

Copy the macOS command from [openalgo.in](https://openalgo.in), paste it into Terminal and press Return:

```bash
curl -fsSL https://openalgo.in/install.sh | bash
```

The installer then:

1. **Checks for Git and uv.** If Git is missing, macOS opens a window to install the Command Line Tools; when that finishes, run the command again. If [uv](https://docs.astral.sh/uv/) is missing, the installer installs it. uv sets up Python and the packages for OpenAlgo.
2. **Downloads OpenAlgo** from GitHub into the `openalgo` folder.
3. **Installs Python and the packages OpenAlgo needs** with `uv sync`, which creates the `.venv` virtual environment.
4. **Starts OpenAlgo** at `http://127.0.0.1:5000` and opens it in your browser once it is ready.

You do not need to create a `.env` file by hand. On the first start, OpenAlgo creates `.env` from `.sample.env` with fresh security keys.

## Step 3: Open OpenAlgo

If the browser did not open, go to [http://127.0.0.1:5000](http://127.0.0.1:5000). If you are a first-time user, create your account on the setup screen, sign in, and connect your broker. See [Accessing OpenAlgo](accessing-openalgo.md) and [Broker Configuration and Login](../../connect-brokers/broker-configuration.md).

Keep the Terminal window open while you use OpenAlgo. Press `Ctrl+C` in that window to stop it.

## Start OpenAlgo again later

```bash
cd ~/openalgo-new/openalgo
uv run app.py
```

## Update OpenAlgo

Stop OpenAlgo first (`Ctrl+C` in the window where it runs). Then open Terminal in the folder that contains your `openalgo` folder, or inside the `openalgo` folder itself, and run the same command again:

```bash
curl -fsSL https://openalgo.in/install.sh | bash
```

When it finds an existing install, the command updates it instead of installing again:

1. Backs up your databases to a `db/backup_<date>_<time>` folder
2. Downloads the latest code with `git pull --ff-only`. If you changed OpenAlgo's own files, they are set aside with `git stash` first, and the installer tells you how to bring them back
3. Updates the Python packages with `uv sync`
4. Upgrades the databases with `uv run upgrade/migrate_all.py`
5. Starts OpenAlgo again

Your `.env` file and your databases are never replaced. See [Upgrade](../upgrade.md) for other update paths.

## Optional settings

| Setting | What it does |
| --- | --- |
| `OPENALGO_DIR` | Installs into that folder instead of an `openalgo` folder inside the current folder, for example `curl -fsSL https://openalgo.in/install.sh \| OPENALGO_DIR="$PWD/algo" bash` |
| `OPENALGO_NO_START=1` | Installs or updates without starting OpenAlgo, for example `curl -fsSL https://openalgo.in/install.sh \| OPENALGO_NO_START=1 bash` |

## Troubleshooting

| Message | What to do |
| --- | --- |
| `Git is not installed.` | macOS is opening a window to install the Command Line Tools, which include Git. When that finishes, run the command again |
| `uv could not be installed.` | Install uv by following [the uv installation guide](https://docs.astral.sh/uv/getting-started/installation/), then run the command again |
| `The download failed.` or `Could not download the latest code.` | Check your internet connection and run the command again |
| `.../openalgo already exists and is not an OpenAlgo install.` | Move or rename that folder, then run the command again from the same folder |
| `OpenAlgo is running from ...` | Stop it with `Ctrl+C` in the window where it runs, then run the command again |
| `Another program is using port 5000, which OpenAlgo runs on.` | On macOS this is usually AirPlay Receiver. Turn it off in **System Settings > General > AirDrop & Handoff**, then run the command again |
| `Port 5000 is already in use, so OpenAlgo was not started.` | OpenAlgo was installed or updated but not started. Turn off AirPlay Receiver if it uses the port, then start OpenAlgo with `uv run app.py` from the `openalgo` folder |
| `The database upgrade did not finish, so OpenAlgo was not started.` | Your databases were backed up before the update. Ask for help on [Discord](https://openalgo.in/discord) |
| `This install has databases but no .env file, so OpenAlgo was not started.` | Restore your `.env` from a backup. Do not create a new one: it would carry new security keys and make your saved password, API key and broker keys unreadable |

For other problems, ask the community on [Discord](https://openalgo.in/discord).

## Next steps

* [Accessing OpenAlgo](accessing-openalgo.md)
* [Environment Variables](environmental-variables.md)
* [Ngrok Config](ngrok-config.md)
* [Install certifi](install-certifi.md)
