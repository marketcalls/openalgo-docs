---
description: Install OpenAlgo on Windows, macOS, Linux or a Linux server with one command
---

# Getting Started

OpenAlgo is a self-hosted, open-source, complete trading ecosystem. The quickest way to install it is the one-line installer from [openalgo.in](https://openalgo.in). Pick your system, copy the command and paste it into a terminal. The same command installs OpenAlgo the first time and updates it every time you run it again.

{% embed url="https://www.youtube.com/watch?v=SSF3YW9n-wo" %}

### Install commands

| Your system | Where to run it | Command |
| --- | --- | --- |
| Windows | PowerShell | `irm https://openalgo.in/install.ps1 \| iex` |
| macOS | Terminal | `curl -fsSL https://openalgo.in/install.sh \| bash` |
| Linux (Ubuntu and other distributions) | Terminal | `curl -fsSL https://openalgo.in/install.sh \| bash` |
| Linux server with your own domain | SSH session on the server | `curl -fsSL https://openalgo.in/server.sh \| sudo bash` |

The Windows, macOS and Linux installers put OpenAlgo in an `openalgo` folder inside the folder you run the command from, install Git and [uv](https://docs.astral.sh/uv/) if they are missing, download OpenAlgo, install its Python packages with `uv`, start it and open it in your browser at `http://127.0.0.1:5000`. The server installer sets up a Linux server with nginx, a free Let's Encrypt HTTPS certificate and a service that starts on boot.

### Desktop and laptop

* [Windows Installation](windows-installation/README.md)
* [macOS Installation](mac-os-installation/README.md)
* [Linux Installation (No Custom Domain)](ubuntu-no-custom-domain.md)
* [Raspberry Pi](../installation-guidelines/getting-started/raspberry-pi.md)

### AI assistant computer

* [GrokBot](../installation-guidelines/getting-started/grokbot.md): install and run OpenAlgo from scratch inside a Grok Bot computer, with daily broker login, weekly upgrade and Historify scheduling routines

### Servers and cloud

* [Ubuntu Server with Custom Domain](ubuntu-server-installation.md)
* [OpenAlgo Desktop on Your Own Server](../openalgo-desktop/install-on-your-own-server.md): the Rust build of OpenAlgo as one program, with no Python to install, on Ubuntu or Debian
* [Windows Server](windows-server-installation.md)
* [Windows with Caddy](../installation-guidelines/getting-started/windows-with-caddy.md)
* [Amazon Elastic Beanstalk](amazon-elastic-beanstalk.md)
* [BellGlobal](../installation-guidelines/getting-started/bellglobal.md)
* [HouseOfFoss](../installation-guidelines/getting-started/houseoffoss.md)
* [Testing OpenAlgo in the Cloud (GitHub Codespaces / Google Colab)](testing-openalgo-in-cloud.md)

### Docker

* [Docker + Custom Domain](../installation-guidelines/getting-started/docker-+-custom-domain.md)
* [Docker Development](docker-development.md)
* [OpenAlgo Desktop with Docker](../openalgo-desktop/install-with-docker.md): the signed image of the Rust build

### Tunnels and remote access

* [Devtunnels](../installation-guidelines/getting-started/devtunnels.md)
* [Cloudflared with Custom Domain](../installation-guidelines/getting-started/cloudflared-with-custom-domain.md)
* [Ngrok on Windows](windows-installation/ngrok-config.md)
* [Ngrok on macOS](mac-os-installation/ngrok-config.md)

### Configuration and maintenance

* [Environment Variables on Windows](windows-installation/environmental-variables.md)
* [Environment Variables on macOS and Linux](mac-os-installation/environmental-variables.md)
* [SMTP Settings](smtp-settings.md)
* [TOTP Configuration](totp-configuration.md)
* [Forgot Password](forgot-password.md)
* [Upgrade](upgrade.md)
* [Maintaining a Custom Repository](maintaining-a-custom-repository.md)
* [The gthread Web Server (Optional)](gthread-migration.md)

{% hint style="info" %}
For live order placement with an Indian broker, SEBI rules require a registered static IP. Read [Static IP](../static-ip.md) before choosing where to install.
{% endhint %}

{% hint style="success" %}
Want OpenAlgo as an app, with nothing else to install? [OpenAlgo Desktop](../openalgo-desktop/README.md) installs with one file on Windows, macOS and Linux: no Python, no `.env` file, no server. It can also run [on your own Linux server](../openalgo-desktop/install-on-your-own-server.md) under your own domain. The other guides on this page install OpenAlgo web.
{% endhint %}

### Connect your broker after installation

[Broker Configuration and Login](../connect-brokers/broker-configuration.md) explains saving keys in the UI, existing `.env` precedence, callback URLs and switching. Official new installs start with no broker configured; add the keys after creating your administrator account.

### Related

* [Static IP](../static-ip.md)
* [Latency](../latency.md)
* [Themes](../installation-guidelines/themes.md)
