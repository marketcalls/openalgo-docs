# Mini FOSS Universe

The **OpenAlgo Mini FOSS Universe** is a curated collection of open-source projects, SDKs, libraries, and integrations that extend the OpenAlgo ecosystem across languages, platforms, and workflows.

Whether you’re building trading strategies, data pipelines, dashboards, or AI-driven systems, OpenAlgo provides open-source tools that integrate seamlessly into every modern trading workflow.

This ecosystem is designed to be:

* **Modular**: use only what you need
* **Extensible**: customize and build on top of existing components
* **Language-agnostic**: work in the stack you’re most comfortable with
* **Production-ready**: stable APIs with long-term support

All projects in the Mini FOSS Universe are community-driven and built with real-world trading and automation use cases in mind.

***

### Core Projects

OpenAlgo comes in two builds of the same platform. Both are core, and you can run either one.

| Component                              | Repository                                                                                         |
| -------------------------------------- | -------------------------------------------------------------------------------------------------- |
| **OpenAlgo Web** (Python, Flask)       | [https://github.com/marketcalls/openalgo](https://github.com/marketcalls/openalgo)                 |
| **OpenAlgo Desktop** (Rust, Tauri)     | [https://github.com/marketcalls/openalgo-desktop](https://github.com/marketcalls/openalgo-desktop) |

**OpenAlgo Web** is the self-hosted platform, written in Python with Flask, that you run on your own server: the broker API, authentication, strategies, charts and sandbox mode.\
\
**OpenAlgo Desktop** is the same platform as a desktop app for Windows, macOS and Linux, with a Rust backend in Tauri around the same React interface. There is no server to set up and no Python to install.\
\
Both serve the same API v1 (`/api/v1`) and the same WebSocket, so every SDK, library and integration below works with either one.

***

### Libraries and SDKs

OpenAlgo provides official SDKs and libraries to help developers interact with the OpenAlgo API without making raw HTTP calls. These packages handle authentication, request formatting, and response parsing, allowing you to focus on strategy and logic.

#### API Version

The current stable version of the OpenAlgo API is **v1**.

* All SDKs and integrations listed below are built against **API v1**
* v1 is stable, backward-compatible, and recommended for production use
* Future versions will be introduced without breaking existing v1 integrations

***

### SDKs

SDKs are officially supported client packages intended for application development and system-level integrations.

| Language / Platform | Repository                                                                                                       |
| ------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Python              | [https://github.com/marketcalls/openalgo-python-library](https://github.com/marketcalls/openalgo-python-library) |
| Node.js             | [https://github.com/marketcalls/openalgo-node](https://github.com/marketcalls/openalgo-node)                     |
| Java                | [https://github.com/marketcalls/openalgo-java](https://github.com/marketcalls/openalgo-java)                     |
| RUST                | [https://github.com/marketcalls/openalgo-rust](https://github.com/marketcalls/openalgo-rust)                     |
| .NET / C#           | [https://github.com/marketcalls/openalgo.NET](https://github.com/marketcalls/openalgo.NET)                       |
| Go                  | [https://github.com/marketcalls/openalgo-go](https://github.com/marketcalls/openalgo-go)                         |
| R                   | [https://github.com/marketcalls/openalgo-R-library](https://github.com/marketcalls/openalgo-R-library)           |
| MATLAB              | [https://github.com/marketcalls/openalgo-matlab-library](https://github.com/marketcalls/openalgo-matlab-library) |
| MetaTrader 5 (MQL5) | [https://github.com/marketcalls/openalgo-mt5-connector](https://github.com/marketcalls/openalgo-mt5-connector)   |
| NinjaTrader 8 (NinjaScript) | [https://github.com/marketcalls/openalgo-nt8-connector](https://github.com/marketcalls/openalgo-nt8-connector) |

***

### Libraries and Platform Integrations

These libraries and tools extend OpenAlgo support to popular trading platforms, analysis tools, and user interfaces.

| Platform / Tool        | Link                                                                                                 |
| ---------------------- | ---------------------------------------------------------------------------------------------------- |
| **Excel Add-in**       | [https://github.com/marketcalls/OpenAlgo-Excel](https://github.com/marketcalls/OpenAlgo-Excel)       |
| **Amibroker Plugin**   | [https://github.com/marketcalls/OpenAlgoPlugin](https://github.com/marketcalls/OpenAlgoPlugin)       |
| **Backtrader**         | [https://github.com/p2c2e/openalgo-backtrader](https://github.com/p2c2e/openalgo-backtrader)         |
| **AI Agents**          | [https://github.com/marketcalls/TradingAgent](https://github.com/marketcalls/TradingAgent)           |
| **AlgoMirror**         | [https://github.com/marketcalls/algomirror](https://github.com/marketcalls/algomirror)               |
| **MCP**                | [https://openalgo.in/mcp](https://openalgo.in/mcp)                                                   |
| **OpenAlgo Assist**    | [https://github.com/marketcalls/openalgo-assist](https://github.com/marketcalls/openalgo-assist)     |
| **OpenAlgo CLI**       | [https://github.com/marketcalls/openalgo-cli](https://github.com/marketcalls/openalgo-cli)           |
| **Indicator Skills**   | [https://openalgo.in/skills](https://openalgo.in/skills)                                             |
| **Backtesting Skills** | [https://openalgo.in/skills](https://openalgo.in/skills)                                             |
| **OpenAlgo Mobile**    | [https://github.com/marketcalls/openalgo-mobile](https://github.com/marketcalls/openalgo-mobile)     |
| **OpenAlgo TV**        | [https://github.com/marketcalls/openalgo-tv](https://github.com/marketcalls/openalgo-tv)             |
| **Web Portal**         | [https://github.com/marketcalls/openalgo-webpage](https://github.com/marketcalls/openalgo-webpage)   |
| **Chrome Plugin**      | [https://github.com/marketcalls/openalgo-chrome](https://github.com/marketcalls/openalgo-chrome)     |
| **Fast Scalper**       | [https://github.com/marketcalls/fastscalper-tauri](https://github.com/marketcalls/fastscalper-tauri) |
| **OpenAlgo Charts**    | [https://github.com/marketcalls/openalgo-charts](https://github.com/marketcalls/openalgo-charts)     |
| **OpenStatz**          | [https://github.com/marketcalls/openstatz](https://github.com/marketcalls/openstatz)                 |
| **OpenAlgo Heatmap**   | [https://github.com/marketcalls/openalgo-heatmap](https://github.com/marketcalls/openalgo-heatmap)   |
| **OpenQuest**          | [https://github.com/marketcalls/openquest](https://github.com/marketcalls/openquest)                 |
| **tickpipe**           | [https://github.com/marketcalls/tickpipe](https://github.com/marketcalls/tickpipe)                   |
| **Marginism**          | [https://github.com/marketcalls/marginism](https://github.com/marketcalls/marginism)                 |
| **OpenScript**         | [https://github.com/marketcalls/openscript](https://github.com/marketcalls/openscript)               |
| **OpenGreeks**         | [https://github.com/marketcalls/opengreeks](https://github.com/marketcalls/opengreeks)               |
| **OpenBull**           | [https://github.com/marketcalls/openbull](https://github.com/marketcalls/openbull)                   |
| **OpenAlgo Wireframe** | [https://github.com/marketcalls/openalgo-wireframe](https://github.com/marketcalls/openalgo-wireframe) |

Two of these need a word of explanation:

* **OpenAlgo Assist.** A free helper for ChatGPT, Claude, Cursor, Codex and other AI apps. It interviews you about a trading idea, builds a strategy test, indicator, scanner or alert with you, and explains it in simple words. It needs no login and never trades. See [OpenAlgo Assist](mcp/openalgo-assist.md).
* **OpenAlgo Wireframe.** The design for OpenAlgo v3, the coming redesign of the web interface: every screen drawn for desktop, tablet and phone, with the design guide behind it. It is work in progress and not a program you can install. Nothing in OpenAlgo itself has changed yet.

Two features also ship inside OpenAlgo Web itself:

* **MCP.** OpenAlgo Web ships its own Model Context Protocol server at `mcp/mcpserver.py`, with a local stdio transport and an optional OAuth-protected remote HTTP transport. The separate `openalgo-mcp` repository is the older standalone server and its documentation. Prefer the built-in one, and see [MCP](mcp/README.md).
* **Historify.** OpenAlgo Web ships Historify as a built-in DuckDB history store at `/historify`. The standalone `historify` repository is the separate full-stack application. See [Historify](new-features/historify.md).

***

### Agent Skills

Skills are installable instruction packages that teach an AI coding agent how to drive OpenAlgo. They install through [skills.sh](https://github.com/vercel-labs/skills) with `npx skills add <repo>` and work across Claude Code, Cursor, Codex, OpenCode, Cline, Windsurf, and other agents.

| Skill package                    | Repository                                                                                                                           |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| **OpenAlgo Skills (execution)**   | [https://github.com/marketcalls/openalgo-skills](https://github.com/marketcalls/openalgo-skills)                                     |
| **Indicator Skills**              | [https://github.com/marketcalls/openalgo-indicator-skills](https://github.com/marketcalls/openalgo-indicator-skills)                 |
| **VectorBT Backtesting Skills**   | [https://github.com/marketcalls/vectorbt-backtesting-skills](https://github.com/marketcalls/vectorbt-backtesting-skills)             |
| **Execution Skills (dual-mode)**  | [https://github.com/marketcalls/openalgo-execution-skills](https://github.com/marketcalls/openalgo-execution-skills)                 |
| **Claude Code Plugin**            | [https://github.com/marketcalls/openalgo-claude-plugin](https://github.com/marketcalls/openalgo-claude-plugin)                       |

See [Skills](skills/README.md) for what each package installs and how to use it.

***

### Documentation and Examples

Each SDK and integration has dedicated documentation that includes installation steps, configuration guidance, and working examples:

* Python: [https://docs.openalgo.in/trading-platform/python](https://docs.openalgo.in/trading-platform/python)
* Node.js: [https://docs.openalgo.in/trading-platform/nodejs](https://docs.openalgo.in/trading-platform/nodejs)
* Java: [https://docs.openalgo.in/trading-platform/java](https://docs.openalgo.in/trading-platform/java)
* .NET: [https://docs.openalgo.in/trading-platform/.net](https://docs.openalgo.in/trading-platform/.net)
* Go: [https://docs.openalgo.in/trading-platform/go](https://docs.openalgo.in/trading-platform/go)
* RUST: https://docs.openalgo.in/trading-platform/rust
* R: [https://docs.openalgo.in/trading-platform/r](https://docs.openalgo.in/trading-platform/r)
* MATLAB: [https://docs.openalgo.in/trading-platform/matlab](https://docs.openalgo.in/trading-platform/matlab)
* MetaTrader 5: [https://docs.openalgo.in/trading-platform/metatrader-5](https://docs.openalgo.in/trading-platform/metatrader-5)
* NinjaTrader 8: [https://docs.openalgo.in/trading-platform/ninjatrader-8](https://docs.openalgo.in/trading-platform/ninjatrader-8)
* Excel: [https://docs.openalgo.in/trading-platform/excel](https://docs.openalgo.in/trading-platform/excel)
* Amibroker Plugin: [https://docs.openalgo.in/trading-platform/amibroker/amibroker-plugin](https://docs.openalgo.in/trading-platform/amibroker/amibroker-plugin)
* Chrome Extension: [https://docs.openalgo.in/trading-platform/chrome-extension](https://docs.openalgo.in/trading-platform/chrome-extension)
* MCP / AI Agents: [https://docs.openalgo.in/mcp](https://docs.openalgo.in/mcp)
* OpenAlgo Assist: [https://docs.openalgo.in/mcp/openalgo-assist](https://docs.openalgo.in/mcp/openalgo-assist)
* OpenAlgo CLI: [https://docs.openalgo.in/cli](https://docs.openalgo.in/cli)
* Skills: [https://docs.openalgo.in/skills](https://docs.openalgo.in/skills)

***

### Philosophy

The Mini FOSS Universe reflects OpenAlgo’s core philosophy:\
**open standards, transparent design, and tools that adapt to how traders actually work**.

You can use these projects independently, combine them into larger systems, or fork and extend them to suit your own trading infrastructure.

