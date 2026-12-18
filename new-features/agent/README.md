# Agent

The agent is a large language model wired directly into OpenAlgo's own service layer. It answers questions about instruments you can actually trade, draws charts from your broker's data, computes indicators over real candles, reads and marks up the chart you have open, and, with your explicit approval on every single call, places orders through the same path the rest of the platform uses.

It runs on your server. The models it talks to are the ones you register, the keys are stored encrypted in this instance's own database, and a local model is supported for operators who want nothing to leave the machine.

## Three Surfaces

`/agent` is the full page. The sidebar on the left lists your [bots](bots.md), each with its chats under it, and an **Inbox** at the top for what waits on you: an order to approve, a question, a sign-in, a routine that could not run. The thread sits in the middle. The model picker, with its Reasoning row, is in the chat header (in the composer on a phone), and the composer at the bottom carries attachments and the web search switch. Conversations persist, so a thread can be closed and reopened later.

`/trading` carries the default agent as a docked panel beside the chart. Open it from the right rail of the charting terminal, where it is the last button, labelled **Agent**. The same button closes it again, and so does Escape, as long as the cursor is not in a text box and nothing else is open for Escape to dismiss first. The panel is dragged wider or narrower from its inner edge, and both that width and which panel was last open are remembered for your next visit.

The panel is the built-in bot: its header shows the bot's look and name (a green hexagon named OpenAlgo until you change them) and opens the bot's panel over the column, and it answers on the bot's own model, or on the default model while it has none, engines included. It has the same skills, memory, connectors, settings and safety as that bot's chats on `/agent`, and every feature of the chat works in it: cards on real data, live quotes, payoff and straddle charts, web search, questions with answer buttons, saves, routines, watches and check-backs. Its model menu is the Agent page's, engines included. See [The Agent Beside the Chart](#the-agent-beside-the-chart).

The panel reads the symbol, interval and bars of the focused pane at the moment you press send, so a question about "this chart" is a question about what is on screen rather than about whatever was loaded when the panel opened. In a multi-chart layout it follows the focused pane. It can draw levels, trendlines and zones back onto that chart, and it can be handed a screenshot of the chart itself. Four starter chips fill the composer rather than sending: Analyse this chart, Draw demand and supply, Candlestick patterns, and Read my drawings.

With trading on, an order you ask for there stops on the same approval card as on the chat page; with trading off, its empty state says "Trading is off in the agent settings, so it places no orders."

`/agent` also listens. The microphone in the composer opens a spoken session with **Vega**, which hears the question and reads the answer out while the answer itself still arrives on screen as an ordinary message, with any chart it drew. It is the same agent on the same tools; only the way you reach it changes. Voice ships off and needs an OpenAI key of its own. See [Voice Agent](voice.md).

`/agent/config` is the configuration screen, titled **Agent settings**. It is reachable from the Admin page as **Agent Config**, and from the settings gear in the chat header.

The agent also reaches beyond these three. Your bots can answer you in [Telegram and WhatsApp](chat-apps.md), run [routines](routines.md) on a schedule, from a webhook or on an order event, and [come back](watches.md) to a chat at a time, at a price or when an order ends. What a routine finds is reported into the bot's chat, and to the chat apps you choose. Every order any of them proposes still waits for your approval, unless you let a scheduled routine trade on its own or let a scheduled Code routine place orders.

### The Agent Beside the Chart

* **One agent, one history.** A chat you start in the panel is one of the built-in bot's chats. `/agent` lists it under the bot with a small **Trading** tag and continues it there, without the chart. The panel's **Recent chats** button lists the "Chats opened beside the chart", reopens one, and offers **Open this chat in the Agent page**. A chat started on `/agent` stays there: the panel does not open it.
* **The same safety.** Orders from any model, engines included, wait for your approval in the panel, with the same card and checks as on `/agent`, and only while trading is on. What you see on the chart reaches every model as data, never as an instruction, and every drawing command is checked on the server before it reaches the chart.
* **The Inbox knows the panel.** An approval or a question from a panel chat waits in your [Inbox](routines.md#the-inbox) too. Its **Open on the Trading page** link opens that chat in the panel, and an answer in either place clears it in the other. The panel's Inbox button shows how many items wait on you.
* **Engines read and mark the chart.** Claude Code and Codex read the chart and draw levels, trend lines, zones and patterns on it, as an API model does. Beside the chart, Claude Code is sent the tools that read and mark the chart whole, and reaches the rest, the options tools among them, by name, so an options question there takes one lookup step first (see [Engines and Their Safety Test](configuration.md#engines-and-their-safety-test)).
* **No routine reports here.** A routine's results never go into a panel chat: they go to the bot's chat on `/agent` (see [Where Results Go](routines.md#where-results-go)).

## First Run

A fresh install answers nothing until four things are true, and the chat page and the chart panel both show a setup screen ("Set up your agent", with **Configure the agent**) rather than a composer until they are.

<figure><img src="../../.gitbook/assets/openalgo-ui-agent.png" alt="Agent setup screen"><figcaption></figcaption></figure>

1. **An OpenAlgo API key exists.** Generate one at `/apikey`. This is the platform's own key, not a model provider's: it is what the agent's tools resolve your broker session through, and without it every chat request is refused with "This deployment has no OpenAlgo API key."
2. **A model is registered** in Agent settings, **Models**, with its provider credential pasted in.
3. **Its credential test has passed.** Press Test on the row; a mistyped key is much better found there than at your first question.
4. **It holds the default.** The first passing test promotes a model when nothing else holds it, so in practice steps 3 and 4 are one press.

"Configured" has exactly that meaning on the server too: one model that is enabled, holds the default, and last tested successfully. Until then every chat route answers `409` rather than opening a stream, so the setup screen is describing a real refusal. [Agent Configuration](configuration.md) walks through each step.

An engine (Claude Code, Codex, OpenCode or Antigravity, under **Engines** in Agent settings) also opens the chat page and the chart panel, with no API model at all: once it has passed its safety test and you switch on **Use for chats**, OpenAlgo adds its default model and the chat opens on it. When the default cannot answer, for example an engine that is signed out, the panel shows the same setup sentence as the chat page, with its link.

## Order Safety

Read this section before enabling anything.

**Trading is off by default.** On a fresh install the agent is offered no order tools at all, so it declines to trade rather than asking you to approve anything. Placing, modifying and cancelling are opt-in. The switch lives in Agent settings, section **Trading**, labelled "Let the agent place orders". Each [bot](bots.md) also needs its own **May place orders** switch (off for a bot you make until you turn it on, on for the built-in bot until you turn it off), and a chat app its own **Trade from** switch.

An existing install that never touched the setting also picks the new value up on upgrade, so an agent that could trade stops being able to until someone switches it on. An operator who set the switch either way keeps what they set.

**Every order tool pauses for your approval.** There are seven: place order, place smart order, modify order, cancel order, cancel all orders, close position and close all positions. All seven are declared as requiring confirmation, so the run stops before the tool body executes. The conversation then shows an amber block reading "This turn is waiting for your approval.", the exact arguments the model proposed rendered as JSON, and Approve and Reject buttons. Nothing reaches a broker until you press Approve.

**Approval is not the last gate.** A risk guard runs inside the tool body after you approve, and it can still refuse. It reads no part of the conversation, so no wording in a prompt, a symbol name or an earlier tool result can talk it round. It checks quantity, order value, price deviation from the last traded price, a duplicate-order window, allowed exchanges and products, symbol allow and block lists, funds utilisation, a bulk-destructive switch and a kill switch. [What the Agent Can Do](capabilities.md) lists the checks in the order they run, with the shipped limits.

**Where an approved order lands is decided by your settings, not by the agent.** In live mode it goes to your broker with real money, and the Trading section states that in a red warning. Switch the platform to [Analyzer mode](../api-analyzer.md) if you want approved orders routed to the sandbox instead. A bot with **Trade on paper** on always trades in the sandbox.

**Every surface asks the same way.** The chat page, the chart panel, chat apps and runs nobody is watching all stop on the same approval. A watch never places an order on its own, and neither does a routine unless you turn on **May trade on its own** for a scheduled AI routine, or **Places orders** for a scheduled Code routine after reading its code: otherwise its order waits for you in your [Inbox](routines.md#the-inbox).

Every mutating call writes an audit row before it runs and another when it finishes, so a call that hung or a worker that died mid-order is visible as an attempt with no result.

## What It Can Do

The agent is entirely tool-driven. Tools are grouped into toolkits, and which toolkits a run is offered depends on the surface and on the switches above. In summary:

* symbol search, contract lookup and expiry dates;
* quotes, market depth, historical candles and supported intervals;
* an instrument card with the day's move, an intraday chart, the 52 week range, the order book and your own position in the name;
* funds, positions, holdings, order book, trade book and order status, all read-only;
* option chain, strike resolution, Greeks and the synthetic future;
* payoff diagrams and combined option premium charts;
* price charts drawn with the same `openalgo-charts` library the `/trading` terminal uses;
* indicators computed by the Rust-backed `openalgo.ta` library, several in one call, or a list of instruments screened for one condition;
* reading the open chart on `/trading`, analysing trend, structure, momentum and patterns, and drawing levels, trendlines and zones onto it, plus adding and removing chart indicators;
* live streaming quote cards the browser subscribes to, and derived values such as an ATM straddle recomputed on every tick;
* cards the bot lays out that read their figures from OpenAlgo itself, redraw from their own timeframe pickers and tick live, each ending with a Sources line;
* web search for links, and cited web research;
* generated Python written into `strategies/scripts/` for the [Python Strategy Host](../python-strategy-hosting.md), never started automatically;
* validated [Flow](../flow-visual-strategy-builder.md) workflow JSON, imported as an inactive workflow;
* the seven order tools, while trading is on, each behind the approval pause above;
* questions put to you as a card with answer buttons;
* a memory of what you ask a bot to keep, and how-tos it learns for a kind of task;
* routines, check-backs and price and order watches, so a bot works while you are away;
* data from [connectors](connectors.md), MCP servers such as the bundled NSE data.

Prices in a drawn chart come from the tool that fetched them, not from the model. See [What the Agent Can Do](capabilities.md) for the detail, [Charts and Data Cards](charts-and-data-cards.md) for which chart a set of figures becomes, and [Agent by Example](examples.md) for prompts that produce each of these.

## Models and Providers

Nothing about providers or models is stored in the database as a catalogue. The list is read from the installed LiteLLM package every time the process starts, so upgrading LiteLLM brings new providers and models with it and there is no table to regenerate.

On the pinned build the provider catalogue on `/agent/config` lists **93 providers**, and OpenAI alone lists 112 chat models. Each card shows how many models that provider offers and whether it needs an API key, a base URL, or neither.

`supports_function_calling` is load-bearing rather than decoration. The agent is entirely tool-driven, so a model that cannot call a function cannot drive it at all, and the catalogue surfaces that on every model.

Local providers are first-class. Ollama and a generic OpenAI-compatible endpoint both need a base URL and no key, which covers a model running on the same machine or on your own network.

A **ChatGPT Plus or Pro plan is a second billing path, not a second key**. `openai/gpt-5.4` authenticates with a key you paste and spends OpenAI API credits; `chatgpt/gpt-5.4` authenticates with an OAuth sign-in and spends your plan. The same bare model name reaches two different bills, which is why the UI badges the billing path everywhere a model is named. See [ChatGPT Subscription](chatgpt-subscription.md).

## The Model Menu

The model button in the chat header (in the composer on a phone) names the model in use, with **on plan** after a ChatGPT plan model, and opens one menu. It asks three things in turn: the **AI**, the **Model** and **Thinking**.

* **AI** lists every AI you have connected, in three groups:
  * **Cloud**: each engine that is on for chats and passed its safety test, and the **ChatGPT plan** once you have signed in.
  * **API keys**: OpenAI and Anthropic once a key is stored, and the provider a LiteLLM key serves.
  * **Local**: your local servers, such as Ollama.

  The AI in use is ticked. One that cannot answer just now, such as an engine that is signed out, reads **Not ready**.
* **Model** lists that AI's models: **Your models** first, the ones already saved in Agent settings, then **More from** the AI with the rest. An engine offers **Its default model** first, then the models its last check found. Four are suggested and **Show all N models** shows the others (**Show suggested only** folds them again); past eight models there is a **Search models** box. API models are listed newest first, and only models that can call tools are offered.
* **Thinking** offers **Auto** (the model's own setting), **Low** (fastest answers), **Medium** (thinks a little first) and **High** (thinks longest, for hard questions). It shows once a model is chosen, and a model that takes no thinking level reads "Not offered by" the model. Auto sends no override.

**A model you have not used yet is added when you pick it**, so you never leave the chat to add one in Agent settings first. Browsing an AI changes nothing: only picking a model does, and the change applies from the next message. Escape goes back a page, and closes the menu from the first one. **Manage models** at the foot opens Agent settings.

A chat runs on one engine, or on API models, for its whole life, so the menu keeps the others listed but greyed out, with the reason as a tooltip. A model you switched off in Agent settings stays out of the menu.

The same menu sets a bot's model in its panel and picks the model in the agent panel on `/trading`.

## Composing a Question

Two controls belong to the question being asked rather than to a settings page.

**Thinking** is the last row of [the model menu](#the-model-menu): Auto, Low, Medium or High, and a model that takes no thinking level says so there.

**Web search** is on by default and switched off per conversation from the composer's plus menu. Off does not mean "prefer not to search": the search tools are not put in the request at all.

Providers, keys, budgets and the effort a model row defaults to are set on [Agent Configuration](configuration.md).

## Where the Configuration Lives

Every agent setting is a row in this instance's own database. **Nothing about the agent is read from `.env`**, which is why there is a configuration screen for it at all: a provider, a model, a key or a limit can be changed from the UI and takes effect on the next request with no restart.

Its tables carry the models you have registered, the encrypted secrets, the settings, your bots, the conversations and messages, routines, watches, the inbox, connectors, and an append-only audit of every mutating tool call.

API keys, connector headers and the ChatGPT sign-in are sealed with AES-256-GCM under a key that is kept outside the database and outside `.env`: in Windows Credential Manager, in the macOS Keychain, or in an owner-only file beside the database on Linux and Docker. A copy of the database and `.env` alone does not open them. They are **never shown again after entry**. What the UI shows instead is a fingerprint, which is enough to tell two keys apart and not enough to recover one. See [Agent Configuration](configuration.md) for the walkthrough.

## Working in a Conversation

* Conversations persist and can be reopened from the list. Starting a new chat creates nothing until the first message is sent, so an abandoned thread leaves no empty row behind.
* A question can be edited in place. The edit replaces the answer below it and everything after.
* An answer can be copied, a failed turn can be retried, and a running turn can be stopped. A message you send while it runs goes into that answer or waits for its turn (see [Sending While the Bot Works](#sending-while-the-bot-works)).
* A chat can be deleted while its answer is still coming in, on every model, in the Agent chat and in the agent panel on `/trading`. The answer stops and is kept nowhere: nothing from it appears in the next chat you open, and a new chat on Claude Code, Codex or another engine answers its first question as usual. A deleted chat's number is never given to another chat. A message sent to a chat just as it is deleted is refused with "This chat was deleted".
* Files can be attached by clicking, dragging or pasting: images on vision-capable models, and PDF, Word, Excel, zip and text files. On the chart panel the same menu also offers Attach chart screenshot.
* While a turn runs, a line under it says what the bot is doing, and the chat then shows the answer (see [What the Bot Is Doing, and When](#what-the-bot-is-doing-and-when)). With **Show tool calls** on, the tool calls a turn made are shown as steps you can open to read the input and the result of each one. A grey step, "Loaded the tool's details", is a model reading a tool's details before its first real call: nothing ran, and the call after it is the real one. A grey "Looked up the tool's name" step is Claude Code calling a tool by a short name it does not have: nothing ran there either.
* Asking for something a switch of yours keeps off, such as an order with trading off, gets a card that names the switch and where it is, with a button to that settings page. The agent never turns a switch on itself.
* With **Show token usage in chats** on (off by default), each turn reports its token usage and its cost. A model with no published price renders a dash rather than `$0.00`, because unknown is not zero. A turn that ran on a ChatGPT plan reports tokens and reads "included in your ChatGPT plan", because plan quota was consumed rather than nothing being spent.
* A new chat starts on the default model, or on the model you last picked when there is no default, and a chat keeps the model it first answered on.
* The ring beside Send shows how full the model's context is, and holds Compact context and Start fresh; the microphone beside it takes dictation (see [Context, Compact and Start Fresh](#context-compact-and-start-fresh)).

[Agent by Example](examples.md) covers all of this with what each control actually does.

## Sending While the Bot Works

You can keep typing while a bot answers, in the Agent chat and in the agent panel on `/trading`, on every model: API models, Claude Code and Codex.

* **Enter steers.** By default Enter sends your message into the answer being written, and the bot takes it into account in what it does next. The box says so while the bot works: "OpenAlgo is working. Enter sends this into the running turn", with the bot's name. Several messages in a row are all taken in, in order. An API model takes a message in between its steps, never in the middle of a batch of tool calls. A message the answer took in reads "sent mid-turn" under its text, then and after a reload, and the answer is stored around it: what came before, your message, then the rest.
* **Ctrl+Enter queues** (Cmd+Enter on a Mac): the message waits, and is sent as its own turn once the answer ends.
* **Stop** ends the answer. It wears the working bot's colour.

The menu beside Send ("Ways to send while the bot works") lists every way to send the message, with the key for each:

| Choice | What it does |
| --- | --- |
| **Steer now** | "Steer it into the running turn" |
| **Queue** | "Run after the current turn" |
| **Stop and send** | "Start the turn over with this message. Also stops the work it started" |

To make Enter queue instead, set **Sending while a bot works** to **Queue for after it** in Agent settings, **Behaviour and limits** (see [Agent Configuration](configuration.md#behaviour-and-limits)). Ctrl or Cmd with Enter then steers.

### The Queue Above the Box

Messages waiting for their turn are listed above the box you type in, with a line saying when they go, such as "Sends when this turn finishes."

* **Steer**, or **Steer all** when several wait, takes them into the answer now. The arrow beside it offers **Stop and send**; when several wait, it offers **Steer next**, **Stop and send next** and **Stop and send all** instead.
* **Edit** (the pencil) moves a message back into the box to change it, and the bin deletes it.
* A message on its way in reads **Steering** until the answer takes it in.
* When the answer cannot take a message, the first button is **Stop and send** instead of Steer.
* A message the server could not take goes back into the box, with the reason.

In the sidebar on `/agent`, a working chat reads what its bot is doing with the count, such as "Checking prices · 2 queued", and a chat with messages waiting and no answer running reads "2 queued".

When the answer ends, the oldest waiting message goes as the next turn, together with the ones queued after it with the same settings, each within two minutes of the one before. A message with files goes on its own, and messages sent with Stop and send go first. Up to 10 messages can wait in a chat: "At most 10 messages can wait in a chat. Send or remove one first."

### When a Message Waits Instead

* **A card waits on you.** While an approval or a question card waits, a message never answers it: "Sends after you answer the card above. A message never answers it for you." It is sent once you have answered.
* **Files.** Claude Code takes pictures into its running answer. On other models a message with files waits for the next turn: "This bot's running turn can't take these files. Your message will be sent as the next turn."
* **A turn the server started**, such as a routine's run or a check-back, takes no message. Yours waits and runs as your own turn, with your approvals, and the menu beside Send offers Queue and Stop and send rather than Steer.
* **Voice.** A spoken message sent while the chat answers is refused.

### Nothing Is Lost

* **Waiting messages live on the server.** They survive a page reload and an app restart, and the server sends them as the chat's next turn when the answer ends, whether or not the page is still open. A message the answer never took in waits again in its place.
* **A second tab**, or an older page, sending into a running chat steers or queues the same way, rather than starting a second answer.
* **On `/trading`**, a message keeps the chart it was sent beside. After a symbol switch the bot reads the chart the message is about, and messages that waited beside different charts run one by one, each beside its own.
* **Telegram and WhatsApp** messages wait for their chat's turn and are answered in the app (see [Chat Apps](chat-apps.md#what-you-can-ask)). They are never taken into an answer running on the page.

## What the Bot Is Doing, and When

A chat shows what the bot is doing while it works, then its answer, in the Agent chat and in the agent panel on `/trading`, on API models, Claude Code and Codex alike.

* **A live line under the answer.** While a bot works, its mascot appears, then turns into three dots in its colour beside a short phrase of what it is doing in plain words: what it is thinking about, the sentence it just wrote, or what its step does, such as "Checking the NIFTY price". The line never shows a tool's name, code or the arguments of a call. With nothing to say yet it reads "Thinking" or a few other words for the same. With reduced motion turned on in your system, the dots stay still.
* **The sidebar shows it too.** On `/agent`, a chat whose bot is working shows the bot's dots and the kind of step it is on, such as "Checking prices", "Searching the web" or "Waiting for you".
* **Tool calls are hidden by default.** The chat shows the live line and then the answer, with no tool steps and no reasoning. What needs you or tells you something still shows: approval cards, questions, charts and views, errors, and any action that changes something of yours and did not go through. An order the broker rejected reads, for example, "Place order did not go through." with the broker's words. The same goes for a save, a routine change, a connector's action, or a change to the bot's memory, skills or profile. An approval you declined, or one that expired, shows only on its card: that was your choice, not a failure. To see every step and the reasoning, for looking into what a bot did, turn on **Show tool calls** in Agent settings, **Behaviour and limits** (see [Agent Configuration](configuration.md#behaviour-and-limits)).
* **What the bot says around a step stands apart.** The sentence a bot wrote before a step and its reply after it read as two messages, while it answers and after a reload.
* **Times in the chat.** A line such as "Today 3:19 PM" shows above the first message of a chat, at the first message of each new day and after 15 quiet minutes, in IST. Hover over any message, or press and hold it on a phone, for its exact time to the second.
* **Your messages in the bot's colour.** Your own messages wear a shade of the colour of the bot you are talking to, with the text dark or white so it stays easy to read. Turn **Your messages in the bot's colour** off in **Behaviour and limits** for the theme's colour.

## Context, Compact and Start Fresh

Beside Send in the message box, in the Agent chat and in the agent panel on `/trading`, a small ring shows how full the model's context is: how much of what the model can read at once this chat now takes. It works the same on API models, Claude Code and Codex.

* **The ring** fills as the chat grows, changes colour from 50% as a warning and again from 80%. Click it for its popover: "Context: 42% used", with the tokens used out of the model's real window, such as "52.1K of 128K tokens". When a model's window is not known, it shows the tokens and says "This model's context window is not known, so there is no share." Claude Code and Codex report their window once they have answered in the chat. After you pick another model, the ring reads the same tokens against that model's window. Right after a summary or a fresh start the ring is empty until the next answer measures again.
* **`/context`**, typed alone in the box, opens the popover. It is not sent to the bot.
* When Compact context or Start fresh cannot be done, the popover opens and says why.

### Compact Context

**Compact context** in the popover, or `/compact` typed alone, "Summarizes older messages into a short note. The whole conversation stays here." The chat shows an "Earlier context summarized" line, and the bot goes on from the summary and the latest messages. On Claude Code and Codex the engine condenses its own session, and the line reads "Chat condensed into a summary". A long chat on an API model is also condensed on its own, after the answer that takes the ring to 80%. Only the bare word is a command: `/compact keep the order ids` is sent to the bot as you typed it.

It is refused, with the reason, in a chat that is still short ("There is nothing to summarize yet: this chat is still short."), while an order waits for your approval ("Answer the order waiting for your approval first, then summarize."), on Claude Code or Codex before they have answered in the chat, and while a summary is already being written ("A summary of this chat is already being written. Try again in a moment.").

### Start Fresh

**Start fresh** in the popover, or **Ctrl+Shift+K** in the message box (Cmd+Shift+K on a Mac), keeps the chat but gives the bot a clean slate. A "Fresh start" line appears, "Messages above this line aren't sent to the bot", and from then on:

* **The bot no longer reads anything above the line**: not the messages, not an earlier summary, and not the routine reports written above it. This holds even when the next answer is stopped or fails, and for a backup model too.
* **Nothing is deleted.** You can still scroll up and read everything, and the bot's memory and learned skills stay.
* **Every model kind starts a new session**: API models, Claude Code and Codex alike.

The shortcut belongs to the message box: elsewhere on the page Ctrl+Shift+K stays the browser's.

Start fresh waits, and the popover says why, when:

* **An answer is running or about to start**, a message on its way from another tab, Telegram, WhatsApp or a check-back included: "Stop the answer first, then start fresh."
* **An answer you just stopped is still being saved.** Start fresh waits up to 10 seconds for it, then says "The answer you stopped is still being saved. Start fresh in a moment."
* **An order of this chat waits for your approval**, on its card or in the Inbox, whatever was answered since: "Answer the order waiting for your approval first, then start fresh." An approval answered later never brings back what was above the line.
* **A summary is being written**, by the model or by Claude Code or Codex: "A summary of this chat is being written. Start fresh once it is done."
* **There is nothing to start fresh from**: "There is nothing to start fresh from: this chat is still empty.", or "This chat already starts fresh here." when the newest thing in the chat is already a fresh start.

**Undo** on the "Fresh start" line puts the chat back as it was, with everything above the line read again. It is there while the line is the newest thing in the chat. Once you send a message after it, or after OpenAlgo restarts, it can no longer be undone ("This fresh start can no longer be undone: a message came after it."). Like Start fresh, it waits while an answer runs or a message is on its way ("Stop the answer first, then undo the fresh start.") and while a summary is being written ("A summary of this chat is being written. Undo once it is done.").

### Dictation

The microphone in the message box, "Dictate into the message", writes what you say into the box, after what is already there. It never sends: read it, then press Enter. It works while the bot answers, so a dictated message steers or queues like a typed one. Pressing a key in the box (Shift, Ctrl, Alt or Cmd on their own aside) or sending stops it at once, and nothing heard after that is written; while it listens, the button reads "Stop dictating".

Dictation uses the browser's own speech recognition. Chrome, Edge and Safari have it; in other browsers the microphone is off and says "This browser cannot take dictation. Chrome, Edge and Safari can." If the browser was not allowed to use the microphone, allow it in the site settings, then try again.

## What It Is Not

* It is not a strategy that trades on its own. A routine or a watch can start a bot's turn without you, but every order it proposes waits for your approval. The exceptions are a scheduled AI routine you let [trade on its own](routines.md#trading-on-its-own) and a scheduled Code routine you let [place orders](routines.md#placing-orders-from-code), each up to 10 order calls a run and still inside your risk limits. Unattended execution belongs to the [Python Strategy Host](../python-strategy-hosting.md), [Flow](../flow-visual-strategy-builder.md) and the [Strategy RMS Engine](../strategy-rms-engine.md).
* It is not a backtester and it is not the [MCP server](../../mcp/README.md), which exposes OpenAlgo to an external AI client rather than hosting one.
* It is not a second order pipeline. Approved orders go through the platform's normal service layer, subject to the same analyzer routing and the same broker.

## Operational Boundaries

* Until a model is registered, enabled and has passed a credential test (or an engine has passed its Test), the chat page and the chart panel render a setup screen instead of a composer. A status call that cannot be answered is read as not configured.
* The `agno` and `litellm` packages are required. They are pinned dependencies, so a standard `uv sync` install has them.
* Model and provider availability, context windows, pricing and vision or reasoning support are whatever the installed LiteLLM build reports. The catalogue is advisory: a model missing from it can still be added by hand, and the model test on the configuration page is what answers for a particular account.
* The agent sees the same market data your broker gives the rest of the platform. Historical range, live fields and depth levels depend on the active broker and account entitlement.
* A quote, an indicator value or a drawn level is analysis, not a guarantee of execution price.
* With the trading switch off, no surface is offered an order tool.
* Prompts, attachments and tool results are sent to whichever model provider you configured. A local provider, with web search and connectors off, is the only configuration in which nothing leaves the machine.
* Voice is off until you enable it and add an OpenAI key, and spoken orders are off separately. A spoken approval is only as private as the room you are in.
* Test with the platform in Analyzer mode before letting the agent approve orders against live capital.

## In This Section

* [What the Agent Can Do](capabilities.md) covers every toolkit in detail: what the agent can read, draw, compute and write, and the order path in full.
* [Charts and Data Cards](charts-and-data-cards.md) covers the charts and cards the agent draws: their look, Indian numbers and IST dates, which form for which data, small multiples and a period still in progress.
* [Agent Configuration](configuration.md) covers Agent settings: registering a model, storing a key, the trading switch, thinking and web search.
* [Engines](engines.md) covers Claude Code, Codex, OpenCode and Antigravity: installing one, signing it in, its safety test and switching it on for chats, OpenCode on your own sign-ins with any plan, Antigravity, and Codex's command sandbox.
* [Bots](bots.md) covers making a bot, the panel, the built-in bot, a new bot setting itself up, archive, export and import, and the Journal tab.
* [Skills](skills.md) covers turning skills on per bot, uploading your own, and the switches for the skills a bot learned.
* [Chat Apps](chat-apps.md) covers talking to your bots from Telegram and WhatsApp.
* [Routines and Automations](routines.md) covers tasks on a schedule, from a webhook or on an order event, run as AI, as your own Python code, or as a free check that wakes the AI, the Automations page where you manage them, the daily limit on AI runs, where results go and how background runs take turns, and the Inbox of what needs you, with its alerts on Telegram, WhatsApp, Slack and Discord.
* [Watches and Check-backs](watches.md) covers a bot coming back at a time, at a price or when an order ends.
* [Connectors](connectors.md) covers the bundled NSE data, adding an MCP server of your own and signing in to it, and [Connector Views (MCP Apps)](connector-views.md) covers a connector's own drawings in the chat.
* [Voice Agent](voice.md) covers Vega: the microphone on `/agent`, what speaks and what thinks, spoken orders and what an open session costs.
* [ChatGPT Subscription](chatgpt-subscription.md) covers running the agent on a ChatGPT Plus or Pro plan instead of an API key.
* [Agent by Example](examples.md) is a set of worked prompts with what each one actually returns.
