# Updating and Uninstalling

## How updates reach you

OpenAlgo Desktop checks for a newer version each time it starts. To check at
any time, open the account menu (your initial, at the top right) and choose
**Check for Updates**.

When a new version is available, a button with an upward arrow appears at the
top of every page, beside your initial (in 1.0.14 and older, a small notice at
the bottom right). It opens the update window with the release notes. **Later**
hides it until OpenAlgo starts again. **Nothing is downloaded until you choose
Update**.

**Update** downloads the new version, checks its signature against the key
built into the app (an update that does not match is refused), installs it and
restarts. Then you sign in again.

Before it downloads, and again before it restarts, OpenAlgo names anything a
restart would interrupt (running Live strategies, OpenScript runs, scalping
stops, open orders at your broker) and asks you to confirm. While something is
running Live, choose **Not now** and update after the market closes. **Update
and restart anyway** stops OpenAlgo from watching those trades until it has
started again and you have signed in. Sandbox-only activity gets a lighter
warning. It never restarts on its own.

{% hint style="warning" %}
**On a Mac, 1.0.15 needs macOS 13.3 or later.** Version 1.0.14 does not look at
your macOS version, so it offers 1.0.15 to an older Mac too. Do not install it
there: macOS does not open it. Choose **Later** and see
[Before you install or update](install-on-macos.md#before-you-install-or-update-your-macos-version).
{% endhint %}

| Installed from | How it updates |
| --- | --- |
| Windows setup `.exe` (x64 or ARM64) | In the app: runs the new installer for your user, with a progress window. The app updates to the build for the processor it was built for, so an x64 copy on a Windows 11 on ARM PC stays x64 until you install the `_arm64-setup.exe` once by hand. If that setup offers to uninstall the old copy first, leave **Delete the application data** unticked, and your account and data are kept |
| macOS `.dmg` | In the app: replaces OpenAlgo Desktop in Applications |
| Linux AppImage (x64 or ARM64) | In the app: replaces the `.AppImage` file |
| Linux `.deb` (x64 or ARM64) | The app tells you, and **Open the release page** in the update window takes you there; download the new `.deb` and run `sudo apt install ./<new file>.deb` |

You can always install a newer version by hand over the old one from the
[Releases page](https://github.com/marketcalls/openalgo-desktop/releases/latest).
Your account, settings, broker keys, strategies, sandbox data and Historify
data are kept either way.

**On a Mac**, a new `.dmg` downloaded with a browser needs the same one-time
step as the first install on Apple Silicon (see
[Install on macOS](install-on-macos.md#apple-silicon-mac-openalgo-desktop-is-damaged-and-cant-be-opened)).

**On your own server** (from 1.0.14) nothing updates by itself and there is no
notice in the app. **Check for Updates** in the account menu names the commands
to run on the server; they are in
[Updating](install-on-your-own-server.md#updating). To remove it, see
[Removing it](install-on-your-own-server.md#removing-it), or for Docker,
[Removing it](install-with-docker.md#removing-it).

## Your data during an update

The first time the new version starts, it backs up every database inside the
data folder before it changes anything. If it then cannot open the data, it
puts the backup back and says so; start it again, or install the previous
version, which opens the data as before. The backup is deleted as soon as the
new version has opened your data. Details in
[Data, Security and Backups](data-security-and-backups.md#your-data-is-backed-up-before-every-update).

An older version never opens data that a newer version has used: it says so
and changes nothing.

## What is new in each version

The release notes are on the
[Releases page](https://github.com/marketcalls/openalgo-desktop/releases) and in
the [CHANGELOG](https://github.com/marketcalls/openalgo-desktop/blob/master/CHANGELOG.md).

## Uninstalling

| System | How |
| --- | --- |
| Windows | **Settings**, **Apps** (**Installed apps** on Windows 11, **Apps & features** on Windows 10), **OpenAlgo Desktop**, **Uninstall**. Tick **Delete the application data** only if you want your account and data gone too |
| macOS | Quit the app, then drag **OpenAlgo Desktop** from **Applications** to the Trash |
| Linux `.deb` | `sudo apt remove open-algo-desktop`, or your software manager |
| Linux AppImage | Delete the `.AppImage` file |

Uninstalling removes the app and keeps your data folder (unless you tick that
box on Windows), so a reinstall picks up where you left off. To remove your account and data as well, delete the
data folder (back it up first if you may come back):

| System | Data folder |
| --- | --- |
| Windows | `%APPDATA%\com.openalgo.desktop` |
| macOS | `~/Library/Application Support/com.openalgo.desktop` |
| Linux | `~/.local/share/com.openalgo.desktop` |
