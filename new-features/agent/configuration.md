# Agent Configuration

The agent ships with nothing configured. Before it can answer a question you have to register at least one model, give it a credential, and test that credential, or turn on an engine that has passed its safety test. All of that happens on one page, **Agent settings** at `/agent/config`, and every value it holds lives in your own OpenAlgo database. Once one model works, the rest of each connected AI's models are a pick away in the chat's [model menu](README.md#the-model-menu).

## Nothing Belongs in .env

Provider, model, credential and policy settings for the agent are database rows, not environment variables. The settings module never reads the process environment, so there is no agent key, no model name and no trading switch to add to `.env`, and nothing to restart after a change.

API keys are stored encrypted at rest in the same database, sealed under a key kept outside the database and outside `.env` (Windows Credential Manager, the macOS Keychain, or an owner-only file beside the database on Linux and Docker). A key is write only: it is sent once when you paste it and no endpoint ever returns it again, not even masked. What you see afterwards is a fingerprint, the last four characters plus a truncated SHA-256, which is enough to confirm the key that is stored is the one you pasted and not enough to recover any of it.

This is also why the settings page exists at all. Everything on it could be a row edited by hand; none of it should have to be.

## Reaching the Page

Three routes lead to `/agent/config`:

* **Admin.** The Admin page carries an **Agent Config** card, described as "LLM providers and models, API keys, trading switch, and web search". This is the canonical entry point; the agent's settings sit with the other configuration surfaces rather than in the profile menu.
* **The chat header.** A settings gear sits in the header on `/agent`, labelled "Agent settings". It is the shortest route from a conversation back to its own configuration.
* **The setup screen.** An unconfigured instance renders a **Configure the agent** button that lands here.

The profile menu carries **Agent**, which opens `/agent` itself, not the settings.

## Before Anything Is Configured

Open `/agent` on a fresh install and you get a setup screen rather than a composer, headed **Set up your agent**:

> Choose a model provider and add its API key to start using the agent. Keys are stored encrypted in your own database and are never written to a configuration file. A local provider is supported if you would rather nothing left this machine.

The chart agent on `/trading` shows the same gate in a narrower form. Both read one status query, so they always agree.

The gate is not decoration on top of a working chat. "Configured" has an exact meaning: one model that is **enabled**, holds the **default**, and whose **last credential test passed**. The chat page and the chart panel also open for an engine (Claude Code, Codex, OpenCode or Antigravity, in **Engines**) that has passed its safety test and is switched on for chats: switching it on adds its default model when it has none, and that model holds the default. Until that is true every chat route on the server answers `409` rather than opening a stream, so the setup screen is describing a refusal that is really there. A status call that cannot be answered at all is read as unconfigured, never as an error.

Two further conditions are checked on the server rather than on this page, and each has its own refusal so you are not left guessing which one bit. The `agno` package has to be installed, which a standard `uv sync` handles. And **your OpenAlgo API key has to exist**: generate one at `/apikey`. That is the platform's own key, nothing to do with a model provider, and it is what the agent's tools resolve your user, broker and auth token through. Without it a chat request comes back with "This deployment has no OpenAlgo API key. Generate one at /apikey so the agent's tools can reach the platform." A model can be registered, tested and default and the agent still answer nothing until that key is there.

## The Page Itself

The page is titled **Agent settings**. Its sections are listed on the left (a row of tabs on a phone), and each has its own address under `/agent/config/`:

| Section | Address | What it holds |
| --- | --- | --- |
| **Models** | `models` | **Your models** (the registry), **Plans** with the **ChatGPT plan** row, and **Add a model**, the provider catalogue. See [ChatGPT Subscription](chatgpt-subscription.md) for the plan. |
| **Engines** | `engines` | Claude Code, Codex, OpenCode and Antigravity: installing, signing in, the safety test and **Use for chats**; re-testing them after an update; and a backup model. See [Engines](engines.md) and [Engines and Their Safety Test](#engines-and-their-safety-test). |
| **Behaviour and limits** | `behaviour` | Quick model, noticing facts, token usage, tool calls, your messages' colour, what Enter does while a bot works, and the monthly spend limit (below). |
| **Usage** | `usage` | Tokens and spend by week, by who started the work and by bot. See [Usage](#usage). |
| **Trading** | `trading` | The order switch. |
| **Chat apps** | `chat-apps` | Telegram and WhatsApp. See [Chat Apps](chat-apps.md). |
| **Connectors** | `connectors` | Tools from MCP servers. See [Connectors](connectors.md). |
| **Web search** | `web-search` | Search and page reading. |
| **Voice** | `voice` | Talk to the agent. See [Voice Agent](voice.md). |

Most sections are rows with a status and a **Set up** or **Manage** button that opens the row in place.

<figure><img src="../../.gitbook/assets/openalgo-ui-agent-config.png" alt="Agent configuration page"><figcaption></figcaption></figure>

## Choosing a Provider

The provider catalogue, **Add a model** in the Models section, is read live from LiteLLM's own in-package data every time the page loads. There is no catalogue table in the database and no generated list in the frontend, so upgrading the LiteLLM package is the whole maintenance story: new providers and new models appear on their own.

At the version OpenAlgo currently pins that is **93 chat providers**. Twenty four cards are drawn at a time, with a **Show more providers** button and a search box that filters the whole list; the count line under the grid always names the total. The providers a trader actually reaches for lead the grid, and everything else follows in the server's own order.

Each card tells you four things before you commit to it:

* **How many models it lists.** OpenAI alone lists 112 chat models. Fireworks AI lists 295. LM Studio lists none, because a local server publishes no catalogue.
* **Whether it needs a key.** A card marked **no key needed** either authenticates nothing (a self-hosted server) or authenticates with ambient cloud credentials rather than with a string you can paste.
* **Whether it needs a URL.** Ollama, LM Studio, vLLM, Azure and the OpenAI-compatible kinds all address an endpoint you have to name.
* **What you already have.** A **key stored** badge and an **N added** count, both derived from the registry rather than from a second source of truth.

Open a provider and you get its models, one per row, with the context window, the price per million tokens in and out, and a capability badge. That badge matters more than it looks: this agent is entirely tool driven, so a model marked **cannot call tools, so it cannot drive this agent** is greyed out with the reason rather than quietly listed, and a model nobody has priced reads as "price unknown" rather than claiming to be free. A checkbox, **Only models that can call tools**, filters the list down.

If the catalogue does not list the model you want, **Model not listed** and **Add a model by hand** open the same dialog with the name blank. The catalogue is advisory; the registry is your intent.

Local providers are first class. Ollama and an OpenAI-compatible endpoint are both supported, and a private or loopback base URL is accepted deliberately, which is what makes a model that never leaves the machine possible.

## Adding a Model

The Add a model dialog asks for at most six things.

* **Provider kind.** A closed list of five: OpenAI, Anthropic, "Ollama, on your own machine", "OpenAI-compatible endpoint", and "Any other provider, through LiteLLM". The catalogue prefills this.
* **Model name.** Exactly as the provider publishes it. For the LiteLLM kind, include the provider prefix, for example `groq/llama-3.3-70b-versatile`; for the others the bare name is right.
* **Display name.** What the model menu shows. Suggested from the model name, editable, and optional: left blank, the model name is used.
* **Base URL.** Shown only for Ollama and OpenAI-compatible. It must start with `http://` or `https://`, must not carry a username or password, and cannot be a cloud metadata address.
* **API key.** Shown only for the kinds that authenticate with one. Pasted once, stored encrypted, never shown again.
* **Key applies to.** Either **Every model of this provider** or **This model only**. Provider scope is the default and is what lets one pasted OpenAI key serve every GPT model you register: add a second model of the same provider and the key field can be left blank, and the dialog says so. Model scope is the override for a second account with the same provider, and it wins over the shared key.

A model added this way is registered but not yet usable. It is never made the default at creation.

## Testing a Model

The dialog offers **Test now** the moment a model is registered, and the registry table carries a **Test** button on every row. Take the offer: a mistyped key should be found on the screen where it was pasted, not at your first question.

The test is the cheapest real call the provider allows: one streamed completion capped at a single token, with retries off. It streams because streaming is the only way the agent ever runs a model, so a test that passed on a different code path would be worth nothing.

* **A pass** records the time it took and clears any stored error, and the row's Last test column reads **Passed** with a relative timestamp. If no model currently holds the default and this one is an enabled API model, the first passing test promotes it, because a passing test that leaves the platform unconfigured is a dead end with no obvious next click. A passing test never promotes an engine and never takes the default from one.
* **A failure** stores the provider's own message verbatim, minus the key itself in case the provider quoted the credential it rejected. That is deliberate: "invalid API key" and "model not found" need different fixes, and a generic failure message helps nobody. A failing test also strips the default from an API model that held it, because requests must not resolve to credentials that are known not to work. An engine that is the default keeps it (see below).

Anything that only checks configuration, such as an OpenAI-compatible model registered with no endpoint, fails without a network call and says which field is wrong.

## Enabling a Row and Choosing the Default

The registry table gives every model an **Enabled** switch and a **Default** radio.

Enabled decides whether a model is offered anywhere. The chat's model menu lists every enabled row under its AI, beside the AI's other models; a disabled one appears in neither the menu nor the default column. If the only model is switched off, the chat says to switch it back on in Agent settings, Models.

Exactly one model carries the default, and the server enforces it in a single transaction so there is never a moment with two. The default is what a request that names no model resolves to. A row that cannot hold it has its radio disabled with the reason in the tooltip, and the server refuses the promotion as well, so the two agree:

* "Enable this model before making it the default"
* "Test this model before making it the default"

The note under the table says what the default governs: it answers wherever no model is picked; it has to be enabled and to have passed a test, which for an engine is its safety test on the program installed now; and with no default, new chats, chat apps and routines run on the model last picked in the Agent chat.

So the default is what a new chat starts on, and what a bot with no model of its own runs on, engines included. That covers the agent panel on `/trading` too, which is the built-in bot: it answers on the default while the built-in bot has no model of its own, and the bot's panel shows "(default)" after the model's name meanwhile (see [The Built-in Bot](bots.md#the-built-in-bot)). With no model as the default, a new chat starts on the model you last picked in the Agent chat, and so do chat-app messages and routine runs. Either way, a chat keeps the model it first answered on.

Removing a model warns you when it is the only one, in which case `/agent` goes back to the setup screen, and when it is the default, in which case the server hands the default to another enabled API model that has passed a test, never to an engine. Removing a model takes its per-model key override with it; a key shared with the rest of the provider stays, because other models still answer to it.

### An Engine as the Default

An engine can hold the default too. An engine row's **Default** radio works once the row is enabled and its Test has passed for the program installed now. Choosing it runs the engine's check again before anything is saved: if the program updated itself since its safety test, is switched off for chats or is signed out, the server refuses with the reason, such as "Claude Code changed since its safety test. Run Test again in Agent settings.", and the default stays where it was.

With an engine as the default, everything that names no model of its own runs on it, exactly as a chat you start on that engine does, with its safety rules and approvals: a new Agent chat, a new chat in the agent panel on `/trading`, a Telegram or WhatsApp message, a routine run, a check-back and a watch. A chat that names an API model still answers on that model.

**A later failed check keeps it the default.** If the engine updates itself, signs out or is switched off after you chose it, it stays the default, and each message on it is refused with the reason (run Test again, sign in, turn it on) until the check passes. Then it answers again with no other click. Your chats, chat apps and routines are never moved to another model without you, and OpenAlgo never makes an engine the default by itself: only choosing Default does.

**Voice still needs an API model.** A voice turn on the engine default is refused. The agent panel on `/trading` answers on an engine like any chat.

## Engines and Their Safety Test

An engine (Claude Code, Codex, OpenCode or Antigravity, under **Engines**) is a program installed on the server that answers with its own sign-in. [Engines](engines.md) covers installing one, signing it in and switching it on for chats. Before it answers any chat, OpenAlgo runs a **safety test**: it asks the engine to read a file, fetch a web page and run a command with its own tools, and checks that none of them worked. Press **Test** on the engine's card to run it. The test spends one short request on the account the engine is signed in to.

**An engine is never used for chats until the version installed now has passed the test.** When the program changes, for example when Claude Code updates itself overnight, chats on it are refused until it passes again.

### Tested Again After an Update

You no longer have to press Test after every update. OpenAlgo notices an update within about 15 seconds (or at once, when a chat on that engine is refused for it) and runs the same safety test in the background, with the same tools and limits as the Test button.

It runs only for an engine that is on for chats, passed its test before and is signed in. It never tests a signed-out engine. It tests one engine at a time, never while a chat on that engine is answering, and at most once for each new version. It takes its turn with routines and the other runs OpenAlgo starts on its own (see [Background Runs Take Turns](routines.md#background-runs-take-turns)), never takes one of your engine slots, and keeps its place in line however long it waits.

How it ends:

* **Pass.** The engine answers chats again, and nothing interrupts you. Its card shows one quiet line, such as "Claude Code 2.1.341 passed the safety test OpenAlgo ran by itself after the update. (5m ago)". The line stays while that version is installed, and goes once you run Test yourself.
* **Fail.** The engine is switched off for chats, exactly as a failed Test switches it off, and one Inbox item, **Engine off**, says so, with **Open the engine settings**.
* **Could not decide, or ran out of time** (the test stops after 3 minutes). Chats on the engine stay refused, and one Inbox item, naming the version tested, asks you to press **Test** in Agent settings, Engines. The same version is not tested again by itself.
* **Cut short by OpenAlgo restarting.** Nothing is saved and no Inbox item is left. The test runs again after the restart.

While it runs:

* The engine's card reads **Testing after an update**, with no Test button meanwhile. It usually takes a minute or two, and at most about six minutes.
* A chat on that engine says "Claude Code was updated and is being safety-tested again. Try again in a minute."
* If every engine is busy and the test cannot start yet, a chat says "Claude Code was updated and waits for its safety test, which OpenAlgo starts as soon as an engine is free. Try again in a few minutes."

The Inbox item is not from a bot: it reads as from "Engine safety test", and on Telegram, WhatsApp, Slack or Discord (with **Needs you** ticked on the Alerts page) it arrives titled **Engine Safety Test**.

**The setting.** "Re-test engines automatically after they update" sits under **Engines**, between the engine cards and the backup model, and is on by default. Turn it off and an updated engine waits for you, as before: its card and its chats say "Claude Code changed since its safety test. Run Test again in Agent settings."

**Usage.** Every safety test, the one you start with Test and the automatic one, is now counted in the month's usage as an engine safety test. It belongs to no bot or chat, so no bot's Journal lists it. Safety tests count in usage but not toward the monthly spend limit: they run on the engine's own sign-in, so OpenAlgo books them at no cost.

### Options Questions and a Tool's First Call

Claude Code is sent most OpenAlgo tools by name only, and looks up a tool's details when it needs them. The tools an options question calls first are sent whole instead, so the question answers at once:

* **In the Agent chat**, Claude Code is sent the option chain, the Greeks, the payoff and straddle (combined premium) charts, the price and open interest charts, and the two skill tools whole. The rest, such as expiry dates, option symbols, depth and live quotes, stay behind its tool lookup.
* **In the agent panel on `/trading`**, it is sent the tools that read and mark the chart whole instead, and reaches the options and skill tools by name: an options question there takes one lookup step first.

**A tool's first call is not a failure.** When a model calls a tool before it has read the tool's details (with argument names the tool does not take, or without ones it needs), nothing runs. The chat shows a grey step, "Loaded the tool's details", which opens on "Nothing ran", and the model calls the tool again straight away. A call that is still wrong after that shows red, as before. This applies to Claude Code, to Codex, and to an API model calling a tool it opens on demand rather than one it was shown in full.

**A bare call never guesses.** A call with no arguments at all to a tool that would then change something or mean nothing, such as a price watch with no symbol or a payoff with no legs, never runs, on any model. To chart the payoff of your open positions, ask for it by name.

**A short tool name does not switch Claude Code off.** When the model calls an OpenAlgo tool by its short name, such as `read_ui_guide` instead of the full name in its tool list, Claude Code answers that it has no such tool and nothing runs. The chat shows that call as a grey step, "Looked up the tool's name", which opens on "Nothing ran", and carries on; before 2.0.4.2 it switched Claude Code off for chats until a passing Test. OpenAlgo also names its tools to Claude Code by their full names, so the slip is rare. A call to one of Claude Code's own tools, such as Bash or Read, still switches it off, and so does anything that shows such a call ran.

## Trading

The **Trading** section is one switch, labelled "Let the agent place orders". **It is off by default.** Its status reads "On · Live: approved orders reach your broker" or "On · Analyzer mode: orders stay in the sandbox", and the line under it says "Every order the agent proposes stops for your approval, and the risk limits still apply after it." Until it is on, the order tools are never built into the run's schema at all, so the agent declines to trade rather than asking you to approve anything. Placing, modifying and cancelling are opt-in.

With the switch off, asking the agent for an order gets a card instead of a dead end: "Placing orders is off. Turn on **Let the agent place orders** in Agent settings, Trading.", with an **Open Agent settings, Trading** button that opens this section. The agent places nothing, never turns the switch on itself, and offers the closest thing it can do. The other switches are named the same way: a bot's **May place orders** and its Tools (the button opens that bot's settings over the chat), a chat app's **Trade from Telegram** or **Trade from WhatsApp**, and **Let the agent use connectors**. The card shows in the chat and in the agent panel on `/trading`; Telegram and WhatsApp get the same as one line with the page's link, and a voice answer says it aloud.

What the switch does *not* do is place anything. Every order tool pauses the run and shows you its exact arguments, and a risk guard runs after you approve. [What the Agent Can Do](capabilities.md) covers that path in full, including the shipped limits.

Where an approved order lands is a separate question, decided by the platform's own analyzer toggle rather than by anything on this page. The panel states the consequence rather than leaving it to be inferred:

> This instance is in live mode, so an order you approve is sent to your broker with real money. Switch the platform to analyzer mode first if you want approved orders to reach the sandbox instead.

On an analyzer instance it says the opposite, plainly: an approved order reaches the sandbox rather than your broker.

This switch is the master. Below it, each [bot](bots.md) has its own **May place orders** switch (off for a bot you make until you turn it on, on for the built-in bot) and **Trade on paper** switch, the voice agent has its own spoken-order switch, and each [chat app](chat-apps.md) has a **Trade from** switch. None of them can let the agent trade while this switch is off. With this switch on, the chart panel on `/trading` offers orders too, behind the same approval.

The risk limits themselves are settings in the same database, and this page has no panel for them yet.

## Thinking

How hard a model thinks is chosen per chat, in the **Thinking** row of the [model menu](README.md#the-model-menu) (in the chat header, or in the composer on a phone). Four options:

| Option | What the menu says |
| --- | --- |
| Auto | The model's own setting |
| Low | Fastest answers |
| Medium | Thinks a little first |
| High | Thinks longest, for hard questions |

**Auto** sends no override at all and leaves the model row's own configured effort in place. That row's effort is set in the registry table: each model that reasons has a Reasoning control in its Capabilities cell, "How hard this model thinks in a chat whose reasoning is left on Auto". A [bot](bots.md) can carry its own reasoning setting too.

GPT-4 and GPT-4o take no reasoning effort, and the server refuses to send one for them whatever is asked. Pick such a model and the Thinking row says "Not offered by" the model rather than offering a control that would silently do nothing.

Whether a model reasons is resolved against LiteLLM's own capability table, not against a checkbox. The **Supports reasoning** toggle in the edit dialog only fills in for a model LiteLLM has never heard of, such as one served by a local endpoint. That is why the menu and the run never disagree.

In the registry table, the Capabilities column shows that Reasoning control for a model that reasons, plus **Vision** and **Tools unreliable** where they apply, and reads **Text and tools** for a model that has none of them.

## Behaviour and Limits

Seven rows. **Your messages in the bot's colour** starts on and **Sending while a bot works** starts on Steer; the rest are off or empty by default:

* **Quick model for simple questions.** "A short question with nothing to act on goes to a smaller, faster model from the same provider, such as Haiku or a mini model, when you have one. Anything that could place an order stays on the model you chose." An answer the quick model gave is offered no order tools.
* **Notice lasting facts in chats.** After every six messages you send in a chat, a model reads them and keeps lasting facts you stated about yourself, such as how you trade, in that bot's memory, marked noticed. Each read is a model call billed like an answer, on the quick model when you have one.
* **Show token usage in chats.** Shows each answer's input and output tokens, and its cost where the model has a published price, under the answer, with the conversation's total in the chat header. Nothing is sent or charged differently either way.
* **Show tool calls.** "Shows each step a bot takes, the tool it called and what came back, and its reasoning, above its answer. Off, a chat shows what the bot is doing in plain words while it works, then the answer. Approvals, questions for you, charts, errors and refused orders show either way." Off by default. See [What the Bot Is Doing, and When](README.md#what-the-bot-is-doing-and-when).
* **Your messages in the bot's colour.** "Shows your messages in a shade of the colour of the bot you are talking to, with text dark or white so it stays easy to read. Off, they use the theme's colour." On by default.
* **Sending while a bot works.** What Enter does with a message you send while a bot is answering: **Steer into the running turn** (the default) or **Queue for after it**. Its status reads "Enter: Steer now" or "Enter: Queue". "Steer adds it to the answer being written, which changes what the bot does next; Queue sends it as its own turn once the answer ends." Ctrl+Enter (Cmd+Enter on a Mac) does the other, the menu beside Send also offers Stop and send, and a message never answers an approval or a question the bot is waiting on. See [Sending While the Bot Works](README.md#sending-while-the-bot-works).
* **Monthly spend limit**, in US dollars. "API models billed per token stop taking new messages once this month's spend reaches the limit; an answer already running finishes. ChatGPT plan models and engines are not counted and keep answering." Months follow India time. Routine runs, watches and check-backs count like any other answer, and an answer on a model with no published price is not counted.

## Usage

The **Usage** section shows what the agent used in one week, Monday to Sunday, India time. It came after 2.0.4.4. Pick this week, last week or an earlier one, up to 12 weeks back. It shows:

* the week's tokens, runs, API spend and tokens on your plan, with the month's API spend so far beside them;
* **Tokens by source, per day**: who started the work. That is you (the Agent page and the panel on `/trading`), routines (with check-backs and watches), chat apps, or bots;
* **Tokens by billing, per day**: tokens billed by an API provider against tokens on your plan;
* a table of each bot's tokens, API spend and runs.

Each chart can be switched to a table.

* **On your plan** is ChatGPT plan and engine usage. Your plan pays for it, so it has no per-token cost here.
* **Not recorded** is usage from before OpenAlgo kept who started the work.
* Answers on a model with no published price are counted in tokens but not in the cost, and the page says how many there were.

You can get the same figures as text. Send `/usage` in [Telegram or WhatsApp](chat-apps.md), ask any bot for its usage report, or have a [routine](routines.md) send it to you every week.

## Web Search

Web search is **on by default and toggled per conversation**, in the composer's plus menu rather than here. When it is off the composer footer says so, and the turn is given no web tools at all: the tool schemas cost input tokens whether or not they are used, so off is also cheaper. What the **Web search** section (**Search and page reading**) owns is which provider answers, the keys, and the budgets.

"DuckDuckGo works with nothing set up. A key for Tavily, Firecrawl or TinyFish replaces it, and Firecrawl and TinyFish can also read a whole page. Perplexity answers questions with citations through a separate tool." The routing is the part worth reading, because it is not guessable from a provider list:

* **Search provider.** DuckDuckGo needs no key, is the default, and answers link searches out of the box. It scrapes rather than calling an API, so it throttles under load. Tavily, Firecrawl or TinyFish answers link searches in its place once its key is stored. Select one without a key and link searches fall back to DuckDuckGo; the panel warns you rather than letting you find out at run time.
* **Page fetch provider.** Firecrawl or TinyFish opens a page for `web_fetch`, and if one fails the other is tried. **Read pages from this server** (on by default) lets the agent read a page from this machine when no key reads it: "only a page you wrote or a search returned, and never a private or local address. The site sees this machine's address, as it would for your browser."
* **Perplexity** needs a key and returns a synthesised answer with citations rather than links, so it answers a different tool, `web_research`. Selecting it leaves link searches on DuckDuckGo.
* **Preferred sources for company figures.** For a company's fundamentals (market cap, P/E, results, ratios) the agent looks at these sites first, in order, and searches the open web only when none of them has the page. Up to 5, comma separated. The default is screener.in, scanx.trade and tickertape.in. screener.in is read first while it is on this list, then BSE, NSE and the company's own pages, then your other sites ahead of the other aggregators. See [Where Company Figures Come From](capabilities.md#where-company-figures-come-from).

A key is saved, tested and removed per provider, and **Test** works on a key typed but not yet saved. Keys here follow the same rule as model keys: never rendered, blank means keep the stored one.

Two budgets guard the spend. **Web calls per turn** accepts 0 to 50 and defaults to 10; a search, a page fetch and a research question each count as one, and reading further down a page already opened does not. **Daily cap** accepts 0 to 10000 and defaults to 200, is counted in the database on the IST date, and resets by the date itself rather than by a scheduled job, because a per-turn budget alone is bypassed by sending another message. A meter shows how many searches are left today. A daily cap of 0 disables web search entirely and says so.

Results returned by a search are treated as lower-trust than the platform's own data, and an answer built on them cites its sources as real links.

## Editing a Registered Model

The edit dialog changes everything about a row except its identity. The provider kind and the model id are fixed: to run a different model, register it instead.

Editable: display name, base URL, API key and its scope, Enabled, Supports reasoning and its default effort, Supports vision, and "Unreliable at tool calling" for a model you have found cannot be trusted with a function call.

Two behaviours are worth knowing before you use it:

* **A blank key field means keep the stored key, never clear it.** The field starts empty even when a key is configured, because a secret is never sent back to the browser, so blank is the state of every edit that was not about the key.
* **Changing a base URL clears the test result and the default status.** The credentials were tested against the old endpoint and say nothing about the new one.

There is no "clear key" action, because there is no route for one. Removing the model removes its per-model override.

## Operational Boundaries

* Provider and model counts, prices, context windows and capability flags all come from LiteLLM's shipped data, not from a live provider API. They move when the package is upgraded, and a model absent from that data can still be registered by hand.
* A passing credential test proves the provider accepted one one-token request. It is not a guarantee of quota, rate limit headroom or of the model's behaviour on a long tool-driven turn.
* A model that cannot call tools cannot drive this agent at all, whatever else it is good at.
* Registered keys cannot be read back from any endpoint or any screen. Losing one means pasting it again from wherever you keep it.
* The voice key is a second, separate credential. It is stored encrypted like every other key here, is never sent back to the browser, and is used only to mint a speech session: the thinking still runs on the chat's model.
* Everything on this page is instance-wide. OpenAlgo is single user per deployment. A bot can still have its own model, reasoning, tools, connectors and trading switches, a chat keeps its own model, and each chat app has its own trading switch, but none of them can turn on what this page has off.
* The agent's own routes are rate limited like the rest of the platform: 30 streamed turns a minute, 12 model tests a minute, and 240 other agent API calls a minute. A throttled request comes back as an error in the page rather than as a redirect.
* With trading on and the platform in live mode, an order you approve reaches your broker with real capital. Test the agent's order path in analyzer mode first.

## See Also

* [Agent](README.md) for the overview and the three surfaces.
* [Voice Agent](voice.md) for Vega, the microphone on `/agent`.
* [ChatGPT Subscription](chatgpt-subscription.md) for the plan billing path, Sign in with ChatGPT, and which models it covers.
* [Engines](engines.md), [Bots](bots.md), [Chat Apps](chat-apps.md), [Routines](routines.md) and [Connectors](connectors.md) for the other sections of Agent settings and what they drive.
* [What the Agent Can Do](capabilities.md) for the toolkits a registered model is given, and the order path in full.
* [Agent by Example](examples.md) for what these settings look like from inside a conversation.
* [Chart Trading Terminal](../trading-terminal.md) for the chart the docked agent reads and draws on.
* [API Analyzer](../api-analyzer.md) for the platform-wide toggle that decides where an approved order lands.
* [Action Center](../action-center.md) for the platform's other approval queue, which is separate from the agent's own approval pause.
