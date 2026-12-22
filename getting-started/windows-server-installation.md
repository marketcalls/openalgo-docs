# Windows Server Installation

Windows Server Installation (Updated)

Why Choose a Server over a Desktop?

* Reliability and Stability: Servers provide a stable and dedicated environment for your trading software. Unlike a desktop, servers are designed for constant operation and are less susceptible to disruptions like power outages, system crashes, or internet issues.
* Scalability: If your trading algorithms become more complex or require access to vast amounts of data, you can easily scale up your server resources to accommodate those needs.
* Security: Servers offer enhanced security measures to protect your trading strategies and data. You can control access, enforce strict firewall rules, and implement encryption protocols for better data protection.
* Accessibility: You can access your server and trading platform remotely, regardless of your location. This allows for greater flexibility and control over your operations.

This updated guide focuses on a minimal, high-performance installation of OpenAlgo on a Windows Server (Vultr/AWS/Azure), specifically targeting regions like Mumbai for optimal trading latency. It introduces the uv package manager for significantly faster dependency management compared to standard pip.

{% embed url="https://www.youtube.com/watch?v=SSF3YW9n-wo" %}

Step-by-Step Installation Process:

1. Deploy a Cloud Instance: Deploy a Windows Server 2022 instance via your preferred cloud provider. For Indian markets, choose the Mumbai data center. A minimum of 8GB RAM is recommended.
2. Access via RDP: Log into your instance using the Remote Desktop Connection tool with the Administrator credentials provided by your cloud console.
3. Install Google Chrome: Open the default browser (Edge) to download and install Google Chrome for a better browsing experience on the server.
4. Install Visual C++ Redistributable: Download and install the latest VC++ Redistributable (both x86 and x64). This is essential for libraries like Numba, which OpenAlgo uses for high-performance calculations.
5. Install Python: Download Python 3.12 or newer from python.org. OpenAlgo requires `>=3.12` and will not start on an older interpreter. Important: During installation, ensure you check the box "Add python.exe to PATH".
6. Install Git: Download and install Git for Windows from git-scm.com. This is required to clone and update the OpenAlgo source code.
7.  Install OpenAlgo: open PowerShell, create a folder for OpenAlgo and move into it, for example:

    ```powershell
    New-Item -ItemType Directory -Path C:\openalgo-new -Force
    cd C:\openalgo-new
    ```

    Then run the Windows install command from [openalgo.in](https://openalgo.in):

    ```powershell
    irm https://openalgo.in/install.ps1 | iex
    ```

    The installer installs Git with winget if Git is missing, installs uv if uv is missing, downloads OpenAlgo into `C:\openalgo-new\openalgo`, installs Python and the packages OpenAlgo needs with `uv sync`, and starts OpenAlgo at `http://127.0.0.1:5000`. See [Windows Installation](windows-installation/README.md) for what the installer does, how to update, and troubleshooting.
8.  Configure the broker: you do not need to create a `.env` file by hand. On the first start, OpenAlgo creates `.env` from `.sample.env` with fresh security keys. Broker fields can remain empty; save keys after startup in [Broker Configuration](../connect-brokers/broker-configuration.md). Existing `.env` broker keys remain supported and take precedence for that broker.
10. Set Server Timezone: For Indian markets, adjust your server time settings to (UTC +05:30) Chennai, Kolkata, Mumbai, New Delhi. Ensure you click "Sync now" to align with exchange timings.
11. Update Static IP at Broker: Copy your server's Public IP address. Log in to your broker's API portal and whitelist this IP in your App settings. This is a critical security step required by most brokers.
12. Initial Launch: the installer starts OpenAlgo when it finishes. To start it again later, open PowerShell in the `openalgo` folder and run:

    ```powershell
    uv run app.py
    ```

    Keep the PowerShell window open while OpenAlgo runs. Press `Ctrl+C` to stop it.

Node.js is not required. The repository ships the pre-built React frontend in `frontend/dist`.

Create a One-Click Launch Script

To simplify the startup process, you can create a PowerShell script on your desktop:

1. Open Notepad and paste the following code:

```powershell
# Start OpenAlgo using uv on Windows Server 2022

$OpenAlgoPath = "C:\openalgo-new\openalgo"

Write-Host "Starting OpenAlgo..."
Write-Host "Folder: $OpenAlgoPath"

# Go to OpenAlgo folder
Set-Location $OpenAlgoPath

# Check uv is available
if (-not (Get-Command uv -ErrorAction SilentlyContinue)) {
    Write-Host "ERROR: uv is not installed or not available in PATH." -ForegroundColor Red
    exit 1
}

# Run OpenAlgo
uv run app.py
```

2. Save the file to your Desktop as StartOpenAlgo.ps1.
3. To start OpenAlgo, Right-click the file and select "Run with PowerShell".

