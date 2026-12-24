# Download and System Requirements

## Which file to download

Download from the [GitHub Releases page](https://github.com/marketcalls/openalgo-desktop/releases/latest)
(or the [OpenAlgo download page](https://www.openalgo.in/download), which links
to the same files). Pick the file for your computer:

| Your computer | File name ends in |
| --- | --- |
| Windows 10 or 11 (64-bit) | `_x64-setup.exe` |
| Windows 11 on ARM (Snapdragon and other ARM laptops) | `_arm64-setup.exe` |
| Mac with Apple Silicon (M1, M2, M3, M4 and later) | `_aarch64.dmg` |
| Mac with an Intel processor | `_x64.dmg` |
| Linux, 64-bit PC (Ubuntu, Debian, Mint) | `_amd64.deb` or `_amd64.AppImage` |
| Linux, 64-bit ARM (ARM64) | `_arm64.deb` or `_aarch64.AppImage` |
| Your own Linux server (from 1.0.14) | `openalgo-server_<version>_amd64.deb` or `_arm64.deb` (each signed, with its `.deb.sigstore.json` beside it), installed and checked by the installer script, or the signed Docker image: see [Install on Your Own Server](install-on-your-own-server.md) |

**Not sure which Windows PC you have?** Open **Settings**, **System**, **About**
and read **System type**. "ARM-based processor" takes the `_arm64-setup.exe`;
"x64-based processor" takes the `_x64-setup.exe`.

**Not sure which Mac you have?** Open the Apple menu, then **About This Mac**.
"Chip: Apple M..." means Apple Silicon; "Processor: Intel" means Intel. The same
window shows the macOS version, which must be **13.3 or later**. On an older
Mac, do not install 1.0.15: see
[Before you install or update](install-on-macos.md#before-you-install-or-update-your-macos-version).

Only download from the official Releases page. Other files on the release
(`.app.tar.gz`, `.sig`, `latest.json`) are used by the in-app updater; you do
not need them.

## Check the download (optional)

Every release has a `SHA256SUMS.txt` file listing a checksum for each
installer. Compute your file's checksum and compare it with its line in that
file. If they match, your file is exactly the one that was published.

| System | Command |
| --- | --- |
| Windows (PowerShell) | `Get-FileHash .\<file> -Algorithm SHA256` |
| macOS (Terminal) | `shasum -a 256 <file>` |
| Linux (terminal) | `sha256sum <file>` |

## Supported systems

OpenAlgo Desktop is a desktop app. It needs a signed-in user with a graphical
desktop, and it trades only while its window is open.

| System | Support | What it needs |
| --- | --- | --- |
| Windows 11, 64-bit | Supported | Nothing extra. WebView2, which draws the app's window, is part of Windows 11. |
| Windows 10, 64-bit | Supported | WebView2. Most Windows 10 PCs already have it; if not, the installer downloads it (needs internet). |
| Windows Server 2022 or 2025 with Desktop Experience | Supported | A user signed in at the desktop or over Remote Desktop. Trading stops when that user signs out. |
| Windows Server 2019 with Desktop Experience | Not tested | May work as on 2022. |
| Windows Server Core, Nano Server | Not supported | No desktop to show the app in. |
| Windows 11 on ARM | Supported (from 1.0.12) | The `_arm64-setup.exe`, which runs natively, without Windows' x64 emulation. |
| Windows 10 on ARM | Not tested | Only the `_arm64-setup.exe` can run there (Windows 10 on ARM does not run x64 apps), and it needs WebView2 installed. |
| 32-bit Windows, Windows 8.1 and older | Not supported | No installer is built for them. |
| macOS 13.3 (Ventura) or later, Apple Silicon or Intel | Supported | Pick the `.dmg` for your chip. On macOS 13.0 to 13.2, first install macOS's own updates: the app's window needs the web engine that came with 13.3. |
| macOS 12 (Monterey) and older | Not supported from 1.0.15 | macOS does not open the app: see [what you can do](install-on-macos.md#before-you-install-or-update-your-macos-version). |
| Ubuntu 22.04 or later, Debian 12 or later, Linux Mint 21 or later, 64-bit (x64) | Supported | WebKitGTK 4.1 and GTK 3 (the `.deb` installs them). The AppImage also needs FUSE 2. |
| Ubuntu 22.04 or later, Debian 12 or later, 64-bit ARM (ARM64) laptops and virtual machines | Supported | As for x64 Linux. |
| Other 64-bit Linux distributions | Not tested | The AppImage may run where WebKitGTK 4.1, GTK 3 and glibc 2.35 or newer are installed. |
| Raspberry Pi (any model) | Not supported | Use [OpenAlgo web on a Raspberry Pi](../installation-guidelines/getting-started/raspberry-pi.md). |
| Headless Linux servers, SSH-only machines, Docker | Not supported by the desktop app | The app opens a window and cannot run without a desktop. Use the server build below (from 1.0.14). |
| Running as a background service (Windows service, systemd, launchd) | Not supported by the desktop app | The app runs as the signed-in user, and its keys stay locked until that user signs in to OpenAlgo. The server build runs as a systemd service. |

"Supported" means an installer is built for that system and a problem on it is
a bug to report.

A computer with no internet connection and no WebView2 (some Windows 10 and
Windows Server installations) cannot install the app from the setup program.
Install Microsoft's WebView2 "Evergreen Standalone Installer" first, then run
the OpenAlgo setup.

## Your own server (from 1.0.14)

The server build, `openalgo-server`, is the same app without a window, opened
in a browser on your own domain over HTTPS.

| System | Support | How |
| --- | --- | --- |
| Ubuntu 22.04 or newer, x64 or ARM64 | Supported | The `.deb` with `install.sh` ([Install on Your Own Server](install-on-your-own-server.md)), or Docker ([Install with Docker](install-with-docker.md)) |
| Debian 12 or newer, x64 or ARM64 | Supported | The same |
| Older Ubuntu and Debian releases | Not tested | Docker, with `install-docker.sh` (it warns and continues) |
| Other Linux distributions with Docker | Not tested | The image with the reference `docker-compose.yaml`, and your own HTTPS in front |
| Windows Server, macOS | No server package | Use the desktop app on your own computer |

It needs a domain whose DNS points at the server, ports 22, 80 and 443
open. Two-factor sign-in with an authenticator app is optional and off by
default, and recommended for a server on the internet. Servers under 2 GB of memory get a swap file
from the installer. Each native instance may use at most 3 GB of memory, and
a Docker instance 2 GB unless you raise it.

## How each release is tested

Every change is tested automatically on Ubuntu 22.04 (x64 and ARM64), macOS on
Apple Silicon, Windows Server 2025 and Windows 11 on ARM before it is accepted. The installers of
every change are also installed on fresh machines and started as a trader
would on first use, with the account created and signed in and the app's own
window checked to have opened its page:

* the `.deb` and the AppImage on Ubuntu 22.04 (x64 and ARM64)
* the setup program on Windows Server 2022 and 2025, and the ARM64 setup on Windows 11 on ARM
* the `.dmg` on Apple Silicon macOS

On Ubuntu the installed app is also driven through its window, and a sandbox
order is placed through the app window on Linux and Windows. The server build
is installed by its installer on Ubuntu 22.04 and 24.04 (x64) and 24.04
(ARM64) and checked in Debian 12 and 13, and its Docker image is scanned for
vulnerabilities and checked for its security settings and its HTTPS site. A
release is built only from a change that passed all of them.

Windows 10 and 11 PCs, Intel Macs, ARM64 Linux computers and the other systems
in the table have not yet been installed and used by hand. The Intel Mac
installer is built by the same machines but not run by them.

## Disk space

The app itself is small. What grows is your data, in one folder (see
[Data, Security and Backups](data-security-and-backups.md)). Plan for two
things:

* **Historify.** Years of 1-minute data for many symbols take real space. Download what you use.
* **Updates.** The first time a new version opens your data, it copies every database into a backup inside the data folder before it changes anything. That needs about as much free space as your data. If the disk is full, the new version changes nothing and asks you to free some space.

## Staying awake

OpenAlgo Desktop trades only while it is open and the computer is awake.
Closing the window stops the API, the market data feed, strategies, OpenScript
runs and stop and target tracking; orders already at your broker stay there.
Sleep and network loss pause it: when the computer wakes, OpenAlgo reconnects
market data, checks your orders with your broker and catches up. If automation
must run all day, turn off sleep in your power settings for trading hours, or
run the [server build](install-on-your-own-server.md) on your own server.

Next: [Install on Windows](install-on-windows.md), [Install on macOS](install-on-macos.md), [Install on Linux](install-on-linux.md) or [Install on Your Own Server](install-on-your-own-server.md).
