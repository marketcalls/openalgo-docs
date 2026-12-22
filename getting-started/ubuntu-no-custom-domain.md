# Linux Installation (No Custom Domain)

Install OpenAlgo on a Linux desktop or laptop, such as Ubuntu, with one command in the terminal. The command downloads OpenAlgo, sets up everything it needs, and starts it. The same command installs OpenAlgo the first time and updates it every time you run it again.

For a Linux server with its own domain name and HTTPS, use [Ubuntu Server Installation](ubuntu-server-installation.md) instead.

{% embed url="https://www.youtube.com/watch?v=SSF3YW9n-wo" %}

{% hint style="info" %}
The video shows the Windows install. On Linux the steps are the same: create a project folder, open a terminal in it, and paste the Ubuntu command from [openalgo.in](https://openalgo.in).
{% endhint %}

{% hint style="info" %}
For traders using an Indian broker, static IP configuration is mandatory for retail algo trading under SEBI regulations. This must be completed before using transactional broker APIs for live order placement. See [Static IP](../static-ip.md).
{% endhint %}

## Before you start

* A Linux computer with an internet connection
* A terminal
* **Git**. If Git is missing, the installer installs it with your distribution's package manager (apt, dnf, yum or pacman), and you may be asked for your password
* **curl** or **wget**, to download the installer and uv
* **Python 3.12 or newer**. OpenAlgo requires Python 3.12 or newer

Visual Studio Code or another editor is optional. Any terminal works the same way.

Node.js is **not** required to run OpenAlgo. The repository ships the pre-built React frontend in `frontend/dist`.

## Step 1: Create a project folder

Create a new folder where you want to keep OpenAlgo, for example `~/openalgo-new`, and open a terminal in it. The folder name can be anything.

```bash
mkdir -p ~/openalgo-new
cd ~/openalgo-new
```

The installer puts OpenAlgo in an `openalgo` folder inside the folder you run it from, so the folder you choose here is where OpenAlgo will live.

## Step 2: Run the installer

Copy the Ubuntu command from [openalgo.in](https://openalgo.in), paste it into the terminal and press Enter:

```bash
curl -fsSL https://openalgo.in/install.sh | bash
```

The installer then:

1. **Checks for Git and uv.** It installs Git if it is missing, and installs [uv](https://docs.astral.sh/uv/) if uv is missing. uv sets up Python and the packages for OpenAlgo.
2. **Downloads OpenAlgo** from GitHub into the `openalgo` folder.
3. **Installs Python and the packages OpenAlgo needs** with `uv sync`, which creates the `.venv` virtual environment.
4. **Starts OpenAlgo** at `http://127.0.0.1:5000`. On a desktop with a graphical session it also opens OpenAlgo in your browser once it is ready.

You do not need to create a `.env` file by hand. On the first start, OpenAlgo creates `.env` from `.sample.env` with fresh security keys.

## Step 3: Open OpenAlgo and set up your account

Go to [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser. If you are a first-time user:

1. Create your account on the setup screen with a username, email address and password.
2. Sign in with your OpenAlgo account. This login is separate from your broker login.
3. Connect your broker. See [Broker Configuration and Login](../connect-brokers/broker-configuration.md). Broker keys can be saved in **Select Broker > Configure** after you sign in; you do not need to edit `.env` for this.
4. Wait until the dashboard shows that OpenAlgo is ready, including the master contract download, before you start automation.

<figure><img src="../.gitbook/assets/openalgo-ui-dashboard.png" alt="OpenAlgo dashboard with account summary cards"><figcaption></figcaption></figure>

Keep the terminal open while you use OpenAlgo. Press `Ctrl+C` in that terminal to stop it.

## Start OpenAlgo again later

```bash
cd ~/openalgo-new/openalgo
uv run app.py
```

## Update OpenAlgo

Stop OpenAlgo first (`Ctrl+C` in the terminal where it runs). Then open a terminal in the folder that contains your `openalgo` folder, or inside the `openalgo` folder itself, and run the same command again:

```bash
curl -fsSL https://openalgo.in/install.sh | bash
```

When it finds an existing install, the command updates it instead of installing again:

1. Backs up your databases to a `db/backup_<date>_<time>` folder
2. Downloads the latest code with `git pull --ff-only`. If you changed OpenAlgo's own files, they are set aside with `git stash` first, and the installer tells you how to bring them back
3. Updates the Python packages with `uv sync`
4. Upgrades the databases with `uv run upgrade/migrate_all.py`
5. Starts OpenAlgo again

Your `.env` file and your databases are never replaced. Never copy `.sample.env` over an existing `.env`: it discards your credentials and replaces your security keys, which makes stored passwords and encrypted broker tokens unrecoverable. See [Upgrade](upgrade.md) for other update paths.

## Optional settings

| Setting | What it does |
| --- | --- |
| `OPENALGO_DIR` | Installs into that folder instead of an `openalgo` folder inside the current folder, for example `curl -fsSL https://openalgo.in/install.sh \| OPENALGO_DIR="$PWD/algo" bash` |
| `OPENALGO_NO_START=1` | Installs or updates without starting OpenAlgo, for example `curl -fsSL https://openalgo.in/install.sh \| OPENALGO_NO_START=1 bash` |

## Troubleshooting

| Message | What to do |
| --- | --- |
| `Git could not be installed.` | Install Git with your system's package manager, then run the command again |
| `uv is not installed, and neither curl nor wget is available to download it.` | Install curl with your system's package manager, then run the command again |
| `uv could not be installed.` | Install uv by following [the uv installation guide](https://docs.astral.sh/uv/getting-started/installation/), then run the command again |
| `The download failed.` or `Could not download the latest code.` | Check your internet connection and run the command again |
| `.../openalgo already exists and is not an OpenAlgo install.` | Move or rename that folder, then run the command again from the same folder |
| `OpenAlgo is running from ...` | Stop it with `Ctrl+C` in the terminal where it runs, then run the command again |
| `Another program is using port 5000, which OpenAlgo runs on.` | Stop the program using the port (or OpenAlgo, if it is OpenAlgo), then run the command again |
| `Port 5000 is already in use, so OpenAlgo was not started.` | OpenAlgo was installed or updated but not started. Start it later with `uv run app.py` from the `openalgo` folder |
| `The database upgrade did not finish, so OpenAlgo was not started.` | Your databases were backed up before the update. Ask for help on [Discord](https://openalgo.in/discord) |
| `This install has databases but no .env file, so OpenAlgo was not started.` | Restore your `.env` from a backup. Do not create a new one: it would carry new security keys and make your saved password, API key and broker keys unreadable |

For other problems, ask the community on [Discord](https://openalgo.in/discord).
