# Windows Installation

Install OpenAlgo on Windows with one PowerShell command. The command downloads OpenAlgo, sets up everything it needs, and starts it. The first install usually takes less than a minute, though first-time downloads can take longer.

{% embed url="https://www.youtube.com/watch?v=SSF3YW9n-wo" %}

## Before you start

* **Windows 10** or newer
* **PowerShell**: Windows PowerShell 5.1 (included with Windows) or PowerShell 7
* **Git for Windows**. If Git is missing and winget is available, the installer installs Git with winget, and Windows may ask for permission
* **Python 3.12 or newer**. OpenAlgo requires Python 3.12 or newer
* An internet connection

Visual Studio Code is optional. In the video, a new project folder is created in VS Code and the command is run in the VS Code terminal. Any PowerShell window works the same way.

Node.js is **not** required to run OpenAlgo. The repository ships the pre-built React frontend in `frontend/dist`. You only need Node.js (20.20+, 22.22+ or 24.13+) if you intend to rebuild the frontend yourself.

## Step 1: Create a project folder

Create a new folder where you want to keep OpenAlgo, for example `D:\openalgo-new`, and open it. The folder name can be anything.

## Step 2: Open PowerShell in that folder

Open a terminal in the project folder, for example **Terminal > New Terminal** in VS Code, or open PowerShell and move into the folder:

```powershell
cd D:\openalgo-new
```

The installer puts OpenAlgo in an `openalgo` folder inside the folder you run it from, so the folder you choose here is where OpenAlgo will live.

## Step 3: Run the installer

Copy the Windows command from [openalgo.in](https://openalgo.in), paste it into PowerShell and press Enter:

```powershell
irm https://openalgo.in/install.ps1 | iex
```

The installer then:

1. **Checks for Git and uv.** It installs Git with winget if Git is missing, and installs [uv](https://docs.astral.sh/uv/) if uv is missing. uv sets up Python and the packages for OpenAlgo.
2. **Downloads OpenAlgo** from GitHub into the `openalgo` folder.
3. **Installs Python and the packages OpenAlgo needs** with `uv sync`, which creates the `.venv` virtual environment.
4. **Starts OpenAlgo** at `http://127.0.0.1:5000` and opens it in your browser once it is ready.

You do not need to create a `.env` file by hand. On the first start, OpenAlgo creates `.env` from `.sample.env` with fresh security keys.

## Step 4: Open OpenAlgo

If the browser did not open, go to [http://127.0.0.1:5000](http://127.0.0.1:5000). If you are a first-time user, create your account on the setup screen, sign in, and connect your broker. See [Accessing OpenAlgo](accessing-openalgo.md) and [Broker Configuration and Login](../../connect-brokers/broker-configuration.md).

Keep the PowerShell window open while you use OpenAlgo. Press `Ctrl+C` in that window to stop it.

## Start OpenAlgo again later

Open PowerShell in the `openalgo` folder and run:

```powershell
cd D:\openalgo-new\openalgo
uv run app.py
```

## Update OpenAlgo

Stop OpenAlgo first (`Ctrl+C` in the window where it runs). Then open PowerShell in the folder that contains your `openalgo` folder, or inside the `openalgo` folder itself, and run the same command again:

```powershell
irm https://openalgo.in/install.ps1 | iex
```

When it finds an existing install, the command updates it instead of installing again:

1. Backs up your databases to a `db\backup_<date>_<time>` folder
2. Downloads the latest code with `git pull --ff-only`. If you changed OpenAlgo's own files, they are set aside with `git stash` first, and the installer tells you how to bring them back
3. Updates the Python packages with `uv sync`
4. Upgrades the databases with `uv run upgrade/migrate_all.py`
5. Starts OpenAlgo again

Your `.env` file and your databases are never replaced. See [Upgrade](../upgrade.md) for other update paths.

## Optional settings

Set these in the same PowerShell window before running the install command:

| Setting | What it does |
| --- | --- |
| `$env:OPENALGO_DIR = 'D:\openalgo'` | Installs into that folder instead of an `openalgo` folder inside the current folder |
| `$env:OPENALGO_NO_START = '1'` | Installs or updates without starting OpenAlgo |

## Troubleshooting

| Message | What to do |
| --- | --- |
| `Git is not installed.` | Install Git from [git-scm.com/download/win](https://git-scm.com/download/win), open a new PowerShell window and run the command again |
| `uv could not be installed.` | Install uv by following [the uv installation guide](https://docs.astral.sh/uv/getting-started/installation/), then run the command again |
| `The download failed.` or `Could not download the latest code.` | Check your internet connection and run the command again |
| `...\openalgo already exists and is not an OpenAlgo install.` | Move or rename that folder, then run the command again from the same folder |
| `OpenAlgo is running from ...` | Stop it with `Ctrl+C` in the window where it runs, then run the command again |
| `Another program is using port 5000, which OpenAlgo runs on.` | Stop the program using the port (or OpenAlgo, if it is OpenAlgo), then run the command again |
| `Port 5000 is already in use, so OpenAlgo was not started.` | OpenAlgo was installed or updated but not started. Start it later with `uv run app.py` from the `openalgo` folder |
| `The database upgrade did not finish, so OpenAlgo was not started.` | Your databases were backed up before the update. Ask for help on [Discord](https://openalgo.in/discord) |
| `This install has databases but no .env file, so OpenAlgo was not started.` | Restore your `.env` from a backup. Do not create a new one: it would carry new security keys and make your saved password, API key and broker keys unreadable |

For other problems, ask the community on [Discord](https://openalgo.in/discord).

## Next steps

* [Accessing OpenAlgo](accessing-openalgo.md)
* [Environment Variables](environmental-variables.md)
* [Ngrok Config](ngrok-config.md)
* [SSL Verification Failed](ssl-verification-failed.md)
