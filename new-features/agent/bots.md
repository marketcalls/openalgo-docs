# Bots

Every chat on `/agent` belongs to a bot. A bot is a name, a job, standing instructions of its own, a model and the tools it may use. Make one bot that watches the market, another for options, another that only reads your positions, and each keeps its own chats, memory, journal and [routines](routines.md).

OpenAlgo starts with one, the **built-in bot**: a green hexagon named OpenAlgo. It answers every chat without a bot of its own, the chart panel on `/trading` and the voice agent. It is a bot like any other: its name, job, look, model, instructions, tools, connectors, skills and switches change in its panel, as another bot's do. Until you change them it runs as it always has, on your default model with every tool, and it trades only when the agent's trading switch is on. It cannot be archived or deleted.

## What a Bot Changes

**A bot only narrows what a chat could do, never widens it.**

* **Tools.** A bot can be limited to some toolkits, such as market data and options only. A bot without web search runs with web search off, and one without connectors runs with connectors off.
* **Connectors.** A bot can be limited to some [connectors](connectors.md).
* **Orders.** A bot you make **may not trade until you switch on May place orders** in its panel, and even then only while the agent's own trading switch is on. The built-in bot starts with it on. Every order still asks you first.
* **Sandbox.** **Trade on paper** sends the bot's orders, and its funds, positions and books, to the sandbox with virtual funds, whatever the platform's own mode. It starts off, so a bot follows the platform until you turn it on.
* **Model and reasoning.** A bot can have a model of its own and its own reasoning setting. With none, it uses the default model: the picker then offers **Use the default model**, and shows "(default)" after the model's name.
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

The built-in bot's menu has Edit profile, Memory, Journal and Export: it cannot be archived or deleted, since it answers every chat without a bot of its own.

The sidebar and an open panel update when a bot changes, in another tab or by the bot itself, without a reload.

## The Panel

The bot's name in the chat header opens its panel beside the chat. On a phone it covers the chat instead. At the top are its mascot, its name and its job line; both edit in place. Under them, two tabs.

**Details** holds:

* its **Model** and **Reasoning**;
* **What it keeps**: **Memory** ("Notes and skills every chat with it reads"), **Instructions** and **Automations** ("Tasks it does on a schedule or when called", with how many are on), which opens the bot's [Automations page](routines.md#the-automations-page);
* **What it may do**: **Tools**, **Connectors**, **May place orders** ("Every order still asks you first") and **Trade on paper** ("Orders and account reads use the sandbox");
* its latest **Conversations**, and **New chat**.

Every change but the instructions saves as you make it. The instructions save from their own page, so a half-typed instruction is not a change. The gear opens Settings: the instructions, the **History** of every change to the bot's settings, and delete. The built-in bot's Settings say why it cannot be deleted in place of delete.

Press the mascot to change its colour, its face and its shape. **Reset** returns a bot you made to the green candle, and the built-in bot to the green hexagon.

**Journal** is the bot's day, beside the chat, today first, with **Previous day** and **Next day**:

* **Changes it made**: orders and other changes, each with its details, how it ended (done, failed, blocked by the risk guard, approved or declined by you), whether it was live or in the sandbox, and its chat;
* **Answers**: one line for each answer it gave that day, with the tools it used;
* **Spend**: what the bot used that day, by kind (such as answers and summaries) and by how it was billed.

A chat named in the journal opens beside the panel, so you can read the chat and go on through the day. On a phone, where the panel covers the chat, opening a chat closes the panel.

## Renaming a Bot by Asking

Ask a bot to change its name or its one-line description, and the sidebar and the chat header follow at once. The built-in bot can change both this way too. Every bot is told its name and description in each chat, so it answers to the name you gave it.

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
* Bots belong to the chat page and to [chat apps](chat-apps.md). The chart panel and the voice agent answer as the built-in bot unless the voice question is asked in a bot's chat. The chart panel keeps to the built-in bot's tools, connectors, skills and switches, and reads its job and instructions.
* A bot can never give itself tools, a model, trading or a sandbox setting. Only you can, in its panel.
* Instructions are capped at 6,000 characters.
* Deleting a bot keeps its chats, under the built-in bot, and its recorded orders and spend move with them. Its memory, skills, routines, watches, check-backs and inbox lines are deleted. Archive it instead to keep everything.

## See Also

* [Agent](README.md) for the overview and the order safety rules.
* [Routines](routines.md) and [Watches and Check-backs](watches.md) for what a bot does on its own.
* [Chat Apps](chat-apps.md) for talking to your bots from Telegram and WhatsApp.
* [Agent Configuration](configuration.md) for models, trading and the rest of Agent settings.
