# Upgrade

Follow the steps for **your installation method**. The procedure differs depending on how you installed OpenAlgo.

{% hint style="info" %}
**Changed OpenAlgo's source code?** Follow [Maintaining a Custom Repository](maintaining-a-custom-repository.md) before updating. Merge official updates into your custom branch, test them, and push that branch to your fork first. The native update scripts pull `origin` on the current branch; they do not merge the official repository into your fork, and stashed local changes are not restored automatically.
{% endhint %}

{% hint style="danger" %}
**Never run `cp .sample.env .env` on an existing installation.** It erases your broker keys and replaces your `API_KEY_PEPPER`, which permanently invalidates every stored password hash and encrypted broker token. Your `.env` is not tracked by git, so `git pull` always preserves it. When an update introduces new environment variables, copy **only those new lines** from `.sample.env` into your existing `.env` (see "Handling new environment variables" below).
{% endhint %}

***

### Knowing when an update is out

OpenAlgo looks for a newer release on GitHub when it starts and every 12 hours after. When one is out:

* The dashboard header shows a badge such as **v2.0.4.3 available** (**Update** on phones, an arrow icon on mid-size screens). It opens a panel with the release name and date, the first points of the release notes, the steps to update your kind of install (Docker, Podman or Kubernetes, Termux, an Ubuntu server, a git checkout or a downloaded copy), and links to the release notes and this page. **Not now** hides it until the next release.
* Telegram and WhatsApp send one message about it, through the **OpenAlgo updates** group on the **Alerts** page (`/alerts`). It is sent once per release, also across restarts, to the admin user: Telegram to its linked account while the bot runs, WhatsApp to the paired device when the admin is its owner. Slack and Discord get it too when the group is ticked there.
* The log names the new release once each time OpenAlgo starts.

The check sends nothing about your install, and OpenAlgo never downloads or installs anything itself: you update with the steps below. To turn it off, set `OPENALGO_UPDATE_CHECK = 'False'` in `.env` and restart; no request is made then. A `.env` without the line keeps the check on, and the update scripts list it as a new variable you may copy across. OpenAlgo Desktop has updates of its own and does not run this check.

***

### Option 1: Ubuntu Server (installed via install.sh)

Your installation lives at `/var/python/openalgo` and runs as the systemd service `openalgo`. Use the bundled update script, it performs the entire upgrade safely in one command:

```bash
cd /var/python/openalgo
sudo bash install/update.sh
```

The script automatically:

1. Stops the `openalgo` service
2. **Backs up its configured database set** (openalgo, logs, latency, sandbox, historify) to a timestamped `db/backup_<timestamp>/` folder
3. Pulls the latest code (`git pull`)
4. Compares your `.env` against `.sample.env` and **lists any new variables** you should add (it never overwrites your `.env`)
5. Updates Python dependencies
6. Runs all database migrations
7. Restarts the service

Back up `db/health.db` separately: the current automatic backup list does not include it. Keep the matching `.env` and user strategies with your backups too.

Legacy multi-deployment installs (`/var/python/openalgo-flask/<name>/openalgo/`) are detected automatically and the correct `openalgo-<name>` service is updated.

The updater also recognizes numbered instances created by `install/install-multi.sh`. Run it from inside the instance you intend to update, one at a time:

```bash
cd /var/python/openalgo-flask/openalgo1
sudo bash install/update.sh
```

It selects that instance's configuration and service. Review the backup, migration and restart result before updating the next one.


***

### Pre-built images on Docker Hub

CI publishes a multi-architecture image (amd64 and arm64) on every push to
`main`:

* [`marketcalls/openalgo`](https://hub.docker.com/r/marketcalls/openalgo) on Docker Hub
* `marketcalls/openalgo:latest`, the current `main`
* `marketcalls/openalgo:<commit-sha>`, every build, so you can pin or roll back to an exact version

**Which upgrade path applies to you depends on how you installed:**

| Install method | Image source | Upgrade |
| --- | --- | --- |
| `docker-run.sh` (Desktop) | Pulls `marketcalls/openalgo:latest` | `./docker-run.sh pull` then `./docker-run.sh restart` |
| `install-docker.sh` (custom domain) | **Builds locally** from the repo | `git pull` then rebuild, Option 2a |
| `install-docker-multi-custom-ssl.sh` | **Builds locally** per instance | Re-run the installer in update mode, Option 2b |
| Manual clone | **Builds locally** | Option 2 |

The server install scripts build locally rather than pulling, so a `docker pull`
alone will not update them. If you would rather pull than build, it is much
faster, since no build step runs, see "Using the pre-built image instead of
building" below.

***

### Option 2: Docker: manual clone (no custom domain)

Use this if you cloned OpenAlgo yourself and run it with `docker compose`.

```bash
# From the folder where you cloned openalgo
cd ~/openalgo

# Pull the latest code (includes the pre-built frontend)
git pull

# Rebuild and restart the container
sudo docker compose down
sudo docker compose build --no-cache
sudo docker compose up -d

# Watch startup logs
sudo docker compose logs -f
```

Your `.env` file and the named volumes persist across the rebuild, no reconfiguration needed. Database migrations run automatically on container startup.

{% hint style="warning" %}
**If you installed with `install-docker.sh` or `install-docker-multi-custom-ssl.sh`, your installation is NOT in `~/openalgo`.** It is under `/opt/openalgo`. Use Option 2a or 2b below instead.
{% endhint %}

***

### Option 2a: Docker + Custom Domain (single instance)

For installations created with **`install-docker.sh`**, which sets up nginx, a Let's Encrypt certificate and your domain.

**Your installation lives at `/opt/openalgo`.**

```bash
cd /opt/openalgo

# 1. Back up the database volume first (see "Backing up" below)

# 2. Pull the latest code
sudo git pull

# 3. Rebuild and restart
sudo docker compose down
sudo docker compose build --no-cache
sudo docker compose up -d

# 4. Watch it come up
sudo docker compose logs -f
```

**What is preserved automatically, and why:**

| Item | Location | Survives because |
| --- | --- | --- |
| Your `.env` | `/opt/openalgo/.env` | Not tracked by git, bind-mounted into the container |
| Database, logs, strategies, keys | Docker named volumes | Volumes are independent of the image |
| nginx site configuration | `/etc/nginx/sites-available/<domain>` | Outside the repository entirely |
| SSL certificate | `/etc/letsencrypt/live/<domain>/` | Outside the repository entirely |

Because nginx and the certificate live outside the repo, **a Docker upgrade cannot break your domain or SSL.** You do not need to re-run certbot, and you do not need to touch nginx.

You also do **not** need to change your broker's redirect URL, it stays `https://<your-domain>/<broker>/callback`.

***

### Option 2b: Docker + Custom Domain (multi-instance)

For installations created with **`install-docker-multi-custom-ssl.sh`**, where each domain is its own instance under `/opt/openalgo/<domain>`.

**The installer doubles as the upgrade script.** Re-run it and choose update mode:

```bash
cd /opt/openalgo
sudo bash install-docker-multi-custom-ssl.sh
```

When it finds an existing instance it asks:

```
Instance for yourdomain.com already exists. Update code only? (y=update, n=skip, r=reinstall):
```

Answer **`y`**. It pulls the latest code and **preserves your existing configuration**, broker keys, API secrets and domain settings are read back out of the instance's `.env` and reused. Answer `n` to skip an instance you do not want to touch.

To upgrade a single instance by hand instead:

```bash
cd /opt/openalgo/yourdomain.com
sudo git pull
sudo docker compose down
sudo docker compose build --no-cache
sudo docker compose up -d
```

{% hint style="info" %}
Each instance has its own directory, its own `.env`, its own volumes and its own nginx site. Upgrading one does not affect the others, which is also why you must repeat the steps for each domain you want on the new version.
{% endhint %}

***

### Using the pre-built image instead of building

Optional. Building locally takes several minutes and needs build tooling on the
server; pulling the published image takes seconds. The trade-off is that you
give up local modifications to the source.

Edit `docker-compose.yaml` in your install directory:

```yaml
services:
  openalgo:
    image: marketcalls/openalgo:latest    # was: openalgo:latest
    # build:                              # comment out or delete this block
    #   context: .
    #   dockerfile: Dockerfile
```

Then upgrades become:

```bash
cd /opt/openalgo
sudo docker compose pull
sudo docker compose up -d
```

**Pinning to an exact version** is the main practical benefit, it makes
rollback immediate and unambiguous:

```yaml
    image: marketcalls/openalgo:a1b2c3d    # a specific commit SHA
```

```bash
sudo docker compose pull && sudo docker compose up -d
```

{% hint style="info" %}
Keep `git pull` in your routine even when using the pre-built image. The
repository still supplies `docker-compose.yaml`, the installer scripts and the
migration files, and you want those current alongside the image.
{% endhint %}

{% hint style="warning" %}
Only `main` is published as `latest`. If you are testing a branch, you must
build locally, there is no published image for it.
{% endhint %}

***

### Backing up before a Docker upgrade

Named volumes are not touched by `docker compose build`, but take a copy before any upgrade.

**The simplest method, copy straight out of the running container:**

```bash
cd /opt/openalgo
sudo docker compose cp openalgo:/app/db ./db-backup-$(date +%Y%m%d)
```

Here `openalgo` is the compose **service** name, not the container name.

**If you prefer to archive the volume itself, look up its real name first:**

```bash
sudo docker volume ls | grep db
```

Docker Compose prefixes volume names with the project name, which is taken from
the directory. An install in `/opt/openalgo` produces `openalgo_openalgo_db`,
while `/opt/openalgo/yourdomain.com` produces something different. Always read
the name rather than assuming it:

```bash
VOL=$(sudo docker volume ls --format '{{.Name}}' | grep 'openalgo_db$' | head -1)
echo "Backing up volume: $VOL"

sudo docker run --rm \
  -v "$VOL":/data \
  -v "$(pwd)":/backup \
  alpine tar czf /backup/db-backup-$(date +%Y%m%d).tar.gz -C /data .
```

{% hint style="warning" %}
**Check that your backup is not empty.** If you pass a volume name that does not
exist, Docker silently creates a new empty volume and the archive succeeds with
nothing in it:

```bash
ls -lh db-backup-*.tar.gz     # a few KB means it is empty
tar tzf db-backup-*.tar.gz | head    # should list openalgo.db and friends
```
{% endhint %}

Also copy your `.env`, which is the only file that cannot be regenerated:

```bash
sudo cp /opt/openalgo/.env /opt/openalgo/.env.backup-$(date +%Y%m%d)
```

***

### Rolling back a Docker upgrade

```bash
cd /opt/openalgo

# Go back to the previous commit
sudo git log --oneline -5          # find the commit you were on
sudo git checkout <previous-commit>

sudo docker compose down
sudo docker compose build --no-cache
sudo docker compose up -d
```

Restore the database only if the upgrade actually migrated it and you need the earlier schema, migrations are forward-only, so a rollback of code without the matching database can fail to start.

***

### After a Docker + custom domain upgrade

Check these in order:

```bash
# Container healthy
sudo docker compose ps

# App answering locally
curl -I http://127.0.0.1:5000/auth/check-setup

# Domain and certificate still good
curl -I https://yourdomain.com

# Certificate expiry unchanged
sudo certbot certificates
```

Then in the browser: log in, confirm the dashboard loads, and confirm live data updates, a working page with frozen prices means the WebSocket upgrade through nginx is not working, which is the one thing worth checking specifically on a custom-domain setup.

***

### Option 3: Desktop / Local: One-Command Update (Recommended)

If you installed OpenAlgo with the one-line installer from [openalgo.in](https://openalgo.in), update it by running the same command again. Stop OpenAlgo first (`Ctrl+C` in the window where it runs), then open a terminal in the folder that contains your `openalgo` folder, or inside the `openalgo` folder itself.

#### Windows (PowerShell)

```powershell
irm https://openalgo.in/install.ps1 | iex
```

#### macOS / Linux

```bash
curl -fsSL https://openalgo.in/install.sh | bash
```

On an existing install, the command performs the same safe sequence on every platform: it refuses to continue while OpenAlgo is running or its port is in use, **backs up your databases** to a timestamped `db/backup_<date>_<time>` folder, sets aside any changes to OpenAlgo's own files with `git stash`, downloads the latest code with `git pull --ff-only`, updates the Python packages with `uv sync`, and upgrades the databases with `uv run upgrade/migrate_all.py`. Your `.env` file and your databases are never replaced. It then starts OpenAlgo again.

See [Windows Installation](windows-installation/README.md), [macOS Installation](mac-os-installation/README.md) and [Linux Installation](ubuntu-no-custom-domain.md) for details.

#### Bundled update scripts

The scripts bundled with OpenAlgo also update a local installation:

Windows:

```bat
cd openalgo
install\update.bat
```

macOS / Linux:

```bash
cd openalgo
bash install/update.sh
```

Both scripts detect a local (non-server) installation automatically and perform the same safe sequence: **back up all databases** (openalgo, logs, latency, sandbox, historify) to a timestamped `db/backup_<timestamp>/` folder, `git pull`, report any new `.env` variables, update dependencies via uv, and run all database migrations. Your `.env` is never touched.

After the script finishes, start OpenAlgo as usual:

```bash
uv run app.py
```

You should see the configuration check pass and all databases initialize:

```
Configuration version check passed
INFO in telegram_db: Telegram database initialized successfully
INFO in base: Scheduler started
INFO in traffic_db: Initializing Traffic Logs DB at: sqlite:///db/logs.db
INFO in latency_db: Initializing Latency DB at: sqlite:///db/latency.db
INFO in auth_db: Initializing Auth DB
INFO in symbol: Initializing Master Contract DB
```

***

### Option 4: Manual Upgrade (any platform)

If you prefer to run the steps yourself, only the backup step differs by platform, everything else is identical on Windows, macOS and Linux.

#### 1. Backup the databases

**Windows (PowerShell):**

```powershell
cd openalgo
New-Item -ItemType Directory -Force db\backup | Out-Null
Copy-Item db\*.db db\backup\
Copy-Item db\historify.duckdb db\backup\ -ErrorAction SilentlyContinue
```

**macOS / Linux:**

```bash
cd openalgo
mkdir -p db/backup
cp db/*.db db/backup/ 2>/dev/null
cp db/historify.duckdb db/backup/ 2>/dev/null
```

#### 2. Pull the latest application code

```bash
git pull
```

#### 3. Update dependencies

```bash
uv sync
```

(Legacy pip setups: `pip install -r requirements.txt` inside your virtual environment.)

#### 4. Run the migration script

Migrations are idempotent, safe to run on every upgrade. From the project root:

```bash
uv run upgrade/migrate_all.py
```

Or use the equivalent command from the upgrade directory:

```bash
cd upgrade
uv run migrate_all.py
```

The Strategy RMS migration is required on releases that include it. It creates the `sm_` strategy tables on an older installation and adds compatible nullable columns/indexes to an earlier Strategy RMS schema. Existing rows are retained; unknown historical values are not invented. If this required migration fails, the runner exits non-zero: do not start the updated application until the failure is resolved.

**Upgrading to 2.0.3.7 or later** adds two migrations. Device sign-in (`migrate_device_auth.py`) is required: it creates the device sign-in tables, among them the one that keeps the **Admin**, **Device sign-in** settings. Chart sync (`migrate_chart_sync.py`) is optional, because OpenAlgo creates its tables at startup; a failure there never stops the upgrade. OpenAlgo also creates the device sign-in tables when it starts. Nothing is added to `.env`: device sign-in is **off** after the upgrade until you turn it on in **Admin**, **Device sign-in**. See [Turn On Device Sign-in](../new-features/device-sign-in/turn-on-device-sign-in.md).

**Upgrading to 2.0.4.3 or later** adds `migrate_alert_openalgo_updates.py`, which is optional. It ticks the new **OpenAlgo updates** alert group once on every alert channel that is switched on and whose groups were saved on the **Alerts** page before the group existed, so an existing install hears about releases too. A channel that is off is left alone, a channel saved since keeps your choice, and a group you untick afterwards stays unticked: each channel offered the group is recorded in a new `alert_channel_offers` table, which OpenAlgo also creates at startup. A new install has nothing to change. To see what it would change first, run `uv run upgrade/migrate_alert_openalgo_updates.py --status`.

**Upgrading to 2.0.4.3 or later** also adds two agent migrations, both optional, which `migrate_all.py` runs after `migrate_agent.py`. Skills per bot (`migrate_agent_skills_per_bot.py`) settles the change that makes every agent skill start off for every bot: an install that was in use (it has a chat or a bot) gets one Inbox item asking whether to turn OpenScript and Flow on for a bot, and a new install is asked nothing. The item is made once, whether this script or OpenAlgo's start gets there first. See [Skills](../new-features/agent/skills.md#after-an-upgrade). The built-in bot (`migrate_agent_builtin_bot.py`) gives the agent's built-in bot a row of its own, in a new `ag_builtin_bot` table, so its panel changes it like any bot. It carries over the bot's name, skills and Automations on switch, keeps the rest as the bot ran before (the default model, every tool and connector, May place orders on and Trade on paper off), and gives it the green hexagon look. A row already there is never changed, except that a row with no look gets the green hexagon; OpenAlgo also makes the row when it starts. See [The Built-in Bot](../new-features/agent/bots.md#the-built-in-bot). Both are safe to run again. To see what either would change first, run it with `--status`, for example `uv run upgrade/migrate_agent_builtin_bot.py --status`.

**RMoney users upgrading to 2.0.4.3 or later:** the RMoney login now uses your Interactive API secret, which it did not need before. Save it as the **Interactive Secret Key** on the broker page, or set `BROKER_API_SECRET` in `.env`, before you log in. RMoney's redirect URL is no longer used. See [RMoney](../connect-brokers/brokers/rmoney.md).

#### 5. Start OpenAlgo

```bash
uv run app.py
```

***

### Handling new environment variables

Newer releases often introduce new environment variables that OpenAlgo needs to function. **Do not recreate your `.env` from the sample**, merge instead:

1. Open `.sample.env` and check `ENV_CONFIG_VERSION` at the top. If it is newer than the version in your `.env`, new variables were added.
2. On startup, OpenAlgo's configuration check reports exactly which variables are missing.
3. Copy **only the missing lines** from `.sample.env` into your `.env` and set appropriate values, keeping all your existing settings (broker keys, `APP_KEY`, `API_KEY_PEPPER`, domain configuration) untouched.

The update scripts (`install/update.sh` on Linux/macOS, `install\update.bat` on Windows) print this comparison for you automatically.

{% hint style="warning" %}
**Never copy `APP_KEY` or `API_KEY_PEPPER` values from documentation or `.sample.env` into a real installation.** Generate your own:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

And never change `API_KEY_PEPPER` on an installation that already has users or broker logins, it is used to hash passwords and encrypt broker tokens, and rotating it makes that data unrecoverable. If you genuinely need to rotate it, use the dedicated migration: `uv run python upgrade/rotate_pepper.py`. Rotating the pepper also signs out every phone and TV signed in with [device sign-in](../new-features/device-sign-in/README.md); each signs in again from its app.
{% endhint %}

***

### Post-Upgrade Checklist

* Configuration version check passes on startup (no missing variable warnings)
* All databases initialize correctly
* Scheduler, WebSocket proxy (port 8765) and ZeroMQ services are running
* Broker login works and the master contract downloads
* API requests and strategies function normally
* If you use the OpenAlgo mobile or TV app with device sign-in, it is turned on in **Admin**, **Device sign-in** (it is off after an upgrade to 2.0.3.7)

If anything fails after an upgrade, check `log/errors.jsonl` first, it contains structured error details including full tracebacks.

***

### Optional: testing the gthread worker

OpenAlgo currently runs on Gunicorn's **eventlet** worker, which Gunicorn has announced it will drop in its next major version. The threaded **gthread** worker is available as an opt-in setting on current main. It has a fixed pool of 64 request threads per instance.

It is **opt-in and not the default**: a normal upgrade leaves you on eventlet with no change in behaviour.

If you would like to help test it, see [The gthread Web Server (Optional)](gthread-migration.md).

####
