# Data, Security and Backups

## Where your data lives

Everything OpenAlgo Desktop stores is in one folder for your user account:

| System | Folder |
| --- | --- |
| Windows | `%APPDATA%\com.openalgo.desktop` (that is `C:\Users\<you>\AppData\Roaming\com.openalgo.desktop`) |
| macOS | `~/Library/Application Support/com.openalgo.desktop` |
| Linux (x64 or ARM64) | `~/.local/share/com.openalgo.desktop` |

On your own server (from 1.0.14) the folder is `/var/lib/openalgo/<instance>`,
or a Docker volume, and `sudo openalgo-ctl backup` copies it: see
[Backups](install-on-your-own-server.md#backups).

To open it: on Windows, paste `%APPDATA%\com.openalgo.desktop` into the
File Explorer address bar; on macOS, Finder, **Go**, **Go to Folder**, and
paste the path; on Linux, your file manager (show hidden files for
`.local`).

Inside it:

| File | Holds |
| --- | --- |
| `openalgo.db` | Your account, every setting (ports and server settings included), strategies, encrypted broker credentials, and the locked encryption keys |
| `sandbox.db` | Sandbox mode (analyzer mode), kept apart from live trading |
| `logs.db` | Order, API, traffic, latency and health logs |
| `historify.duckdb` | Historify market data (the largest file if you download a lot) |
| `historify.duckdb.damaged-<date and time>` | Only after a disk fault or another program damaged the Historify file (from 1.0.15): the damaged file, kept and never deleted for you. OpenAlgo then opens with an empty Historify. See [Troubleshooting](troubleshooting-and-faq.md#historify) |
| OpenScript and indicator files | Your OpenScript studies and custom chart indicators |
| `data-version.json` | The version of OpenAlgo that last opened this folder |

There is no `.env` file and no configuration file to edit: every setting is
changed from inside the app.

## How your secrets are protected

* **Broker credentials, broker tokens, your API key and your two-factor secret are encrypted** (AES-256-GCM).
* **The encryption key is locked with your OpenAlgo password** (Argon2id) and kept in `openalgo.db`.
* **OpenAlgo Desktop does not use your operating system's keychain** on any platform: not the macOS Keychain, not the Windows Credential Manager, not the Linux Secret Service.
* **A copy of the folder is useless to anyone without your password.**
* No screen or API ever shows a saved broker key or secret, or a password, in full after it is saved.
* **Your OpenAlgo API key is different: it can be shown.** The **API Key** page shows it in full when you choose the eye button, and the TradingView and GoCharting pages put it in the message under **Generated JSON**. Do not share your screen or a screenshot of those pages.
* Logs never contain API keys, broker tokens, OAuth codes, passwords or TOTP secrets.

What this means day to day:

* **Sign in after OpenAlgo starts.** Until you do, the API, the market data feed, TradingView and Chartink webhooks, MCP clients and your broker connection stay off; programs are told "Sign in to OpenAlgo to use the API". Telegram and WhatsApp bots you had switched on start when you sign in.
* **Logging out or quitting locks everything again** and wipes the unlocked key from memory.
* **By default only this computer can connect.** Access from other devices on your network is an explicit switch in **System**, **Server Settings**. See [Network Access and OpenAlgo Mobile](network-access-and-openalgo-mobile.md).

### Two-factor sign-in

Two-factor sign-in asks for a 6-digit code from your phone after your password.
Turn it on if you use a tunnel you run yourself or allow access from other
devices.

1. Open **System**, **Profile**, then the **TOTP** tab, and scan the QR code with any authenticator app.
2. In the **2FA Enforcement** card, turn on **Enable 2FA**, then **Dashboard sign-in** under **Apply 2FA to**. **Enable 2FA** alone asks for no code.
3. Enter the current code under **Confirm with TOTP code** and choose **Save 2FA settings**.

There are no backup codes. If you lose the phone, see below: setting a new
password also turns two-factor sign-in off.

### If you forget your password

The password cannot be recovered. In the OpenAlgo Desktop window on this
computer (not in a browser), choose **Forgot password?** on the sign-in page.
Under **Set a new password**, type the new one twice and choose **Set new
password**. Your account, settings, strategies and history stay. Then:

* enter your broker keys again on **Broker Configuration** and log in to your broker,
* copy the new API key from **System**, **API Key** into every tool that uses it.

Then, for each of these you used. The first two matter most: until you do them, alerts do not reach you.

* **Built-in ngrok tunnel:** paste your ngrok authtoken again in **System**, **Profile**, **Broker** tab, **Server Configuration**, and choose **Save authtoken and domain**. Your domain is kept.
* **Flow webhooks:** each one lost its secret and is switched off. On the Flow page open **Webhook** in the menu at the end of the workflow's row, turn on **Enable Webhook**, and put the new secret into TradingView or Chartink.
* **Two-factor sign-in:** set it up again on the **TOTP** tab.
* **Telegram and WhatsApp:** save your Telegram bot's token again, choose **Start Bot**, and send the bot `/link` again with the new API key. Pair WhatsApp again.
* **Slack and Discord:** save each webhook again in **Automate**, **Alerts**.
* **The Agent:** enter its keys again, or connect your ChatGPT plan again, in **System**, **Admin**, **Agent Config**. Then test the model and make it the default again.
* **Phones and TVs** signed in with a code: approve each one again.

The addresses of your webhooks and your AI client tokens stay the same.

**Reset account** on the same page starts over with a new account: it removes
your sign-in, API key and saved broker keys. Your trade and strategy history
stays.

On your own server this is done over SSH: see
[Troubleshooting](troubleshooting-and-faq.md#on-your-own-server).

## Backing up

1. Quit OpenAlgo Desktop.
2. Copy the whole data folder somewhere safe.

To restore, quit the app and copy the folder back. A backup opens on any
computer with the password you had when you made it, because the locked keys
travel with it.

After a password reset or an account reset, make a new backup. Backups made
before a reset still open with the password you had then.

## Your data is backed up before every update

The first time a new version opens your data folder, it copies every database
into `backups/` inside the folder before it changes anything. If the new
version then cannot open the data, it puts that copy back, so everything is
exactly as the old version left it, and says so. As soon as the new version
has opened your data, the copy is deleted, so no older copy of your account,
broker keys or API key is kept.

* That first start can take a little longer when Historify holds a lot of data.
* The backup needs about as much free disk space as your data. If the disk is full, OpenAlgo changes nothing and asks you to free some space.
* An older version never opens a folder that a newer version has used: it says so and changes nothing. Install the newer version again.

## Moving to another computer

1. On the old computer, quit OpenAlgo Desktop and copy the data folder.
2. On the new computer, install the same or a newer version of OpenAlgo Desktop, open it once and quit it.
3. Replace the new computer's data folder with your copy.
4. Open OpenAlgo Desktop and sign in with your password.

Broker sessions are tied to the day; log in to your broker again on the new
computer.

## Removing everything

Uninstalling removes the app but keeps the data folder, so a reinstall picks
up where you left off. To remove your account and data too, delete the data
folder after uninstalling (back it up first if you may come back).
