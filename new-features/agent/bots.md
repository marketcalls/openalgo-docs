# Bots

Every chat on `/agent` belongs to a bot. A bot is a name, a job, standing instructions of its own, a model and the tools it may use. Make one bot that watches the market, another for options, another that only reads your positions, and each keeps its own chats, memory, journal and [routines](routines.md).

OpenAlgo starts with one, the **built-in bot**, named OpenAlgo until you rename it. It answers every chat without a bot of its own, and it is a bot like any other: its panel changes its name, look, model, instructions, tools, connectors, skills and switches (see [The Built-in Bot](#the-built-in-bot)). The agent panel on `/trading` is the built-in bot, with the same skills, memory, connectors and settings: a chat started there is one of its chats, listed under it on `/agent` with a small **Trading** tag.

## What a Bot Changes

**A bot only narrows what a chat could do, never widens it.**

* **Tools.** A bot can be limited to some toolkits, such as market data and options only. A bot without web search runs with web search off, and one without connectors runs with connectors off.
* **Connectors.** A bot can be limited to some [connectors](connectors.md).
* **Orders.** A bot you make **may not trade until you switch on May place orders** in its panel, and even then only while the agent's own trading switch is on. The built-in bot starts with May place orders on, so the agent's trading switch alone decides for it until you turn it off. Every order still asks you first. Ask such a bot for an order while the switch is off and it says so, with a card whose **Open this bot's settings** button opens its panel at the switch; it never turns the switch on itself. A bot without its account or connector tools names those the same way.
* **Sandbox.** **Trade on paper** sends the bot's orders, and its funds, positions and books, to the sandbox with virtual funds, whatever the platform's own mode. Every bot starts with it off, the built-in bot too, and then follows the platform.
* **Model and reasoning.** A bot can have a model of its own and its own reasoning setting. With none, it uses the default model.
* **Skills.** Each skill is off until you turn it on for the bot, on its [Skills](skills.md) page.
* **Instructions** are added to the agent's own rules, never in place of them, so the safety rules hold in every bot.

A bot can also remember what you ask it to keep, learn how you want a task done, and keep a journal of its day.

## Making a Bot

Press **New bot** in the chat sidebar. Give it a name (one is suggested), pick its shape and colour, and press **Create**. Its chat and its panel open. A new bot starts with every tool and with trading off. You can keep up to 50 bots.

### A New Bot Sets Itself Up

A new bot's first chat offers a card, "What should I help you with first?", with five starting points and **Something else**:

* Watching the market and my watchlist
* Options: chains, Greeks and strategies
* My positions, orders and P&L
* Research on stocks and sectors
* Writing and testing strategies

Pick one and the bot asks you up to three short questions, such as which instruments, what to report and when, and how you want answers. Then it writes its own one-line description and standing instructions, and says you can change any of it in its panel. **Something else** lets you describe the job in your own words in the box.

* **Its tools, model, trading and sandbox switches stay yours.** The bot never sets them. If the job needs one, it says which, and that it is in its panel.
* You can change anything it wrote in its panel, and its **History** marks what it wrote "by the bot".
* **Only a pick starts setup.** A message typed without one is an ordinary first message. A bot that already has a description or instructions opens as usual, and so does the built-in bot.

## The Sidebar

The sidebar lists your bots, the built-in bot first, each with its chats under it, newest first. A bot's **+** starts a new chat with it. Its **...** menu, or a right click, offers:

| Item | What it does |
| --- | --- |
| **Edit profile** | Opens the bot's panel. |
| **Memory** | What the bot remembers, and the skills it learned. |
| **Journal** | Opens the panel on the Journal tab. |
| **Export** | Saves the bot to a file. |
| **Archive** | Puts the bot away, with its chats kept. |
| **Delete** | Deletes the bot. Its chats move to the built-in bot. |

The built-in bot's menu has Edit profile, Memory, Journal and Export: it cannot be archived or deleted.

The sidebar and an open panel update when a bot changes, in another tab or by the bot itself, without a reload.

## The Panel

The bot's name in the chat header opens its panel beside the chat, and so does **Edit profile** in its sidebar menu. On a phone it covers the chat instead. At the top are its mascot, its name and its job line; the name and the job edit in place. Press the mascot (**Edit avatar**) to pick its shape, **Colour** and **Face** (**Cut out**, **White** or **Black**); **Reset** makes it green with its face cut out, in the candle shape for a bot you make and the hexagon for the built-in bot, and **Done** closes the editor. Under them, two tabs.

**Details** holds:

* its **Model** and **Reasoning**. While the bot has no model of its own, the Model row names the default model set in Agent settings with "(default)" after it. Pick a model to give the bot its own, in the same AI and Model menu as the chat (see [The Model Menu](README.md#the-model-menu)); **Use the default model** in that menu goes back;
* **What it keeps**: **Memory** ("Notes and skills every chat with it reads"), **Instructions**, **Automations** ("Tasks it does on a schedule or when called", with how many are on), which opens the bot's [Automations page](routines.md#the-automations-page), and **Skills** ("Guides it reads for a kind of task", with how many are on), which opens its [Skills](skills.md) page;
* **What it may do**: **Tools**, **Connectors**, **[Approval level](#approval-level)** ("What it may do without asking you"), **May place orders** ("Every order still asks you first") and **Trade on paper** ("Orders and account reads use the sandbox");
* its latest **Conversations**, and **New chat**.

Every change but the instructions saves as you make it. The instructions save from their own page, so a half-typed instruction is not a change. The gear opens Settings: the instructions, the **History** of every change to the bot's settings, and delete (for the built-in bot, a line saying why it cannot be deleted).

**Journal** is the bot's day, beside the chat, today first, with **Previous day** and **Next day**:

* **Changes it made**: orders and other changes, each with its details, how it ended (done, failed, blocked by the risk guard, approved or declined by you), whether it was live or in the sandbox, and its chat;
* **Answers**: one line for each answer it gave that day, with the tools it used;
* **Spend**: what the bot used that day, by kind (such as answers and summaries) and by how it was billed.

A chat named in the journal opens beside the panel, so you can read the chat and go on through the day. On a phone, where the panel covers the chat, opening a chat closes the panel.

## Approval Level

Each bot has one **approval level**. It decides when any of the bot's tools asks you first: OpenAlgo's own tools, connector tools and commands. Set it in the bot's panel, under **Approval level** ("What it may do without asking you"). It came after 2.0.4.4.

**No level loosens an order.** Orders keep their own approval at every level: the bot's **May place orders** switch, the order checks, and your approval of each one, unless a routine you set to [trade on its own](routines.md#trading-on-its-own) places it.

| What the bot does | Ask for approval | Approve for me | Full access |
| --- | --- | --- | --- |
| Reads: quotes, charts, positions | Runs | Runs | Runs |
| Its own memory, skills, profile and routines | Runs | Runs | Runs |
| Saves a strategy, an OpenScript or a flow | Asks | Asks | Runs |
| Saves a routine's code, or deletes a routine | Asks | Asks | Asks |
| Uses a connector tool | Your [connector setting](connectors.md) decides | The same | The same |
| Runs a command | Asks, unless you saved it with Always allow | Claude Code and Codex use their own reviewer; an API model asks | Runs |
| Places, changes or cancels an order | Order rules | Order rules | Order rules |

* **Connector tools.** Allow, Ask first and Blocked hold at every level. A tool OpenAlgo marks as changing something always asks, Full access included.
* **One chat can differ.** The composer shows the chat's level, and so does the agent panel on `/trading`. Press it to choose another for that chat, or **As the bot** to follow the bot again.
* **You can change it while the bot works.** The new level applies to the bot's next call. On an API model, a change to Full access lets saves run without a card from your next message.
* **You can see it on the card.** Every approval card names the chat's level, and so do the approval messages in Telegram and WhatsApp.
* **Only you can change it.** No tool changes the level, and a message from another bot, a webhook or a web page that claims an approval approves nothing.
* **Routines follow their bot's level.** When a run has to ask, the request waits in your [Inbox](routines.md#the-inbox).
* **Full access runs commands with no approval card.** Choose it only for a bot you trust with the computer OpenAlgo runs on. For Codex, see [Commands in Its Sandbox](engines.md#codex-commands-in-its-sandbox).

**After an upgrade**, every bot and chat works as it did before: everything but commands asks, and commands keep the level they had. The page says "Set before approval levels" until you choose a level, which then applies to every tool.

## The Built-in Bot

The built-in bot answers every chat without a bot of its own, the agent panel on `/trading`, and the voice agent outside a bot's chat. It has the same panel as a bot you make, and every row in it works: its name, job and look, **Model** and **Reasoning**, **Memory**, **Instructions**, **Automations**, **Skills**, **Tools**, **Connectors**, **May place orders** and **Trade on paper**, and its **Journal** tab. Every change is kept in its **History**, under Settings. Open the panel from its name in the chat header, or from **Edit profile** in its sidebar menu.

How it starts, on a new install:

| Setting | Starts as |
| --- | --- |
| Name | OpenAlgo |
| Job | None, shown as "Every chat without a bot of its own" until you write one |
| Look | Green, the **Hexagon** shape, its face cut out |
| Model | The default model, shown with "(default)" |
| Tools and connectors | All |
| Skills | None on (see [Skills](skills.md)) |
| May place orders | On: the agent's own trading switch still decides, and every order asks you first |
| Trade on paper | Off |

An upgrade keeps the name, skills and Automations switch it had, and starts the rest as above (see [Upgrade](../../getting-started/upgrade.md)).

* **Its look is drawn everywhere**: in the sidebar, the chat header and its answers, its panel, the Automations page, the Memory panel and the agent panel on `/trading`. **Reset** in its look editor brings back the green hexagon.
* **It cannot be archived or deleted.** Its sidebar menu has no Archive or Delete, and its Settings page says why: it "answers every chat without a bot of its own and runs the Assistant on the trading page, so it cannot be archived or deleted."
* **Export** saves it like any bot, with the name, job, look, instructions, tools and skills you gave it.

### On the Trading Page

The agent panel on `/trading` is the built-in bot, so what you set in its panel applies there:

* **Its header** shows the bot's look and name. Press it ("About" the bot) to open the bot's panel over the column, and change it without leaving the chart.
* **Its tools, connectors, skills and switches** limit what a turn in the panel may do, and its job and instructions are given to it there as in a chat on `/agent`.
* **Its model.** The panel answers on the built-in bot's own model, an engine included, unless you pick another for that chat. With no model of its own, it answers as a new chat on `/agent` does: on the default model, or, with no model as the default, on the model you last picked. The panel's model menu offers **Use OpenAlgo's model** (with the bot's name) to go back to it.

## Renaming a Bot by Asking

Ask a bot to change its name or its one-line description, and the sidebar and the chat header follow at once. The built-in bot can be renamed this way too. Every bot is told its name and description in each chat, so it answers to the name you gave it.

That is all a bot can change about itself. Its instructions, model, tools and trading stay yours to change in its panel, and its History marks what it changed "by the bot".

## When a Change Reaches a Chat

* **What you change in a bot's panel** (its name, instructions, notes and skills) applies on the next message.
* **What the bot saves, learns or renames itself to** reaches a new chat at once. A chat already open keeps the version its first message read while you keep talking, and picks the change up after an hour without a message, or the next day. The bot already knows what it saved from the tool's own reply.

This keeps the start of each request the same from message to message, so the provider can serve it from its cache at a lower price. The chat's token total shows how much was read from the cache, such as "164,367 tokens · 115,454 cached", when token usage is shown (Agent settings, **Behaviour and limits**, **Show token usage in chats**).

## Archiving a Bot

**Archive** is in the bot's sidebar menu, before Delete. It asks first: the bot "leaves the sidebar, and every chat is kept."

An archived bot answers nothing until you restore it. Its chats stay with it, its routines wait (restoring it runs none of the times that passed meanwhile), and it is not offered in a chat app's bot list. **N archived** at the foot of the sidebar opens **Archived bots**, where each can be restored or deleted. Archiving the bot of the chat on screen starts a new chat with the built-in bot.

## Saving a Bot to a File, and a File Becoming a Bot

### Export

**Export** in a bot's menu saves it as a JSON file named after the bot. "The file holds its name, look, job, instructions, tools and skills. Its chats, journal, model, connectors and trading switches stay here."

Its memory goes in only when you tick **Include its memory**, which the dialog offers only when the bot has notes. Secrets are masked in everything the file holds, but whoever has the file can read the rest, so treat a file with memory as private.

### Import

In the **New bot** dialog, **Import a file** reads a bot file and shows what it holds before anything is added: the mascot, the name and job, the tools, the skills, how much memory, and its instructions in full. **Import** adds the bot and opens its chat.

* **An imported bot arrives with trading off**, whatever the file says: "It arrives with trading off. Read its instructions before you let it trade." It also arrives with its sandbox switch off, no model of its own and every connector.
* A tool this install does not have is dropped, so a file can only narrow a bot's tools.
* A file from a newer OpenAlgo is refused ("This file was made by a newer OpenAlgo. Update, then import it again."), and so is one over 1 MB or one that breaks a rule, with the reason. Nothing is added.

## Operational Boundaries

* Up to 50 bots. A bot can hold up to 20 routines.
* Bots belong to the chat page and to [chat apps](chat-apps.md). The agent panel on `/trading` is always the built-in bot, and the voice agent answers as the built-in bot unless the voice question is asked in a bot's chat.
* The built-in bot cannot be archived or deleted.
* A bot can never give itself tools, a model, skills, trading or a sandbox setting. Only you can, in its panel.
* Instructions are capped at 6,000 characters.
* Deleting a bot keeps its chats, under the built-in bot, and its recorded orders and spend move with them. Its memory, skills, routines, watches, check-backs and Inbox items are deleted. Archive it instead to keep everything.

## See Also

* [Agent](README.md) for the overview and the order safety rules.
* [Skills](skills.md) for the guides a bot reads, uploading your own, and the switches for the skills it learned.
* [Routines](routines.md) and [Watches and Check-backs](watches.md) for what a bot does on its own.
* [Chat Apps](chat-apps.md) for talking to your bots from Telegram and WhatsApp.
* [Agent Configuration](configuration.md) for models, trading and the rest of Agent settings.
