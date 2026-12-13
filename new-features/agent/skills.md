# Skills

A skill is written guidance a bot reads for one kind of task: how to write an OpenScript study, how to build a Flow workflow, or a guide you wrote yourself. While a skill is on for a bot, its description goes with every message the bot gets, and the bot reads the skill's pages when a task calls for them.

**Every skill starts off, for every bot**, the built-in bot included, on a new install and on an upgrade. A skill that is on adds to every message the bot gets, so turn on only the skills a bot uses.

## The Skills Page

Open a bot's [panel](bots.md#the-panel) (the bot's name in the chat header, or **Edit profile** in its sidebar menu). On the **Details** tab, under **What it keeps**, the **Skills** row reads "Guides it reads for a kind of task", with how many are on, such as "1 on", or "None on". It opens the bot's Skills page. Each bot has its own, the built-in bot too.

The page starts: "Each skill on adds its guidance to every message this bot gets. Skills start off; turn on the ones you use."

* **One switch per skill.** Each row shows the skill's name, what it is for, and what it costs while on, as "about N tokens a message while on".
* **What the skills on cost together** heads the list: "Skills, about N tokens a message", or "Skills, none on".
* Under the list: "The first skill on also adds about N tokens for the tools that read skills. A skill that is off costs only its name."
* A switch saves as you press it, and the change applies on the bot's next message.

Two skills come with OpenAlgo:

| Skill | What it is for |
| --- | --- |
| **OpenScript** | Writing OpenScript studies and strategies. The bot saves the source with `save_openscript`, and you open it in the OpenScript editor on `/trading`, where it compiles. |
| **Flow** | Building [Flow](../flow-visual-strategy-builder.md) workflows. The bot checks one with `validate_flow` and imports it inactive with `save_flow`; you activate it in `/flow`. |

### Asking for a Skill That Is Off

A bot knows which skills are off for it. Ask it for one, such as an OpenScript strategy while OpenScript is off, and it says so and shows a card: "The OpenScript skill is off. Turn on **OpenScript** in OpenAlgo's Skills settings.", with an **Open OpenAlgo's Skills settings** button that opens that bot's Skills page. For a bot of your own the card names that bot. On Telegram and WhatsApp the card arrives as one line with the page's link.

**The bot never turns a skill on itself.** Only you do, on its Skills page.

## Uploading a Skill

**Upload skill** on the Skills page takes "A .zip of a skill folder, or a SKILL.md". A skill is a `SKILL.md` whose frontmatter gives its `name` and `description`, with text pages beside it. This is the open Agent Skills format, so a skill written for Claude Code mostly works as it is. In a zip, `SKILL.md` sits at the top or inside its one folder.

An uploaded skill **arrives off for every bot**: "Uploaded option-plan. It is off for every bot until you turn it on." It is listed on every bot's Skills page with an **Uploaded** badge and the time it was uploaded, and each bot has its own switch for it.

### What an Upload May Hold

| Rule | Limit |
| --- | --- |
| Files | Text only: `.md`, `.txt`, `.json` and `.oscript`. A pack with a script or any other file is refused, with the files named. |
| The file you upload | At most 2 MB. |
| The skill unpacked | At most 1,000,000 bytes in all. |
| Number of files | At most 50. |
| One file | At most 200,000 bytes. |
| Name | Lowercase letters, digits and hyphens, at most 64 characters, such as `option-plan`. |
| Description | At most 1,024 characters. |
| Text | UTF-8. |

Also refused, each with a sentence saying what to fix:

* a path that could point outside the pack: one starting with `/`, holding `..` or `:`, or with a folder or file name starting with a dot;
* links, and the same file packed twice;
* a zip that is damaged, encrypted, or packed in a way OpenAlgo does not read;
* a pack with no `SKILL.md`, or one whose frontmatter has no name;
* the name of a skill that comes with OpenAlgo: "openscript is the name of a skill that comes with OpenAlgo. Give yours another name.";
* the name of a skill you already uploaded: replace that one from its row instead.

Every size is checked before anything is unpacked, and again while reading, so a zip that lies about its sizes is refused as damaged. The files a Mac adds to a zip (`__MACOSX/` and `.DS_Store`) are left out. Keys and tokens in the text are masked before it is kept, as in a skill a bot learns. The skill is kept in OpenAlgo's database, not as files on disk.

### Managing an Uploaded Skill

Its row has a menu (the three dots, "More for" the skill's name):

* **View files** shows each file's text.
* **Download** saves it as a zip with one folder named after the skill.
* **Replace** takes a new `.zip` or `SKILL.md` for it, under the same rules. Each bot keeps its switch. It says "Replaced option-plan: its content changed. Each bot keeps its switch.", or "the content is the same as before." when nothing changed, and the row shows the version, such as ", version 2".
* **Delete** asks first: "It goes off for every bot that has it on, and its files are removed from OpenAlgo. Download it first to keep a copy." **Delete skill** deletes it.

If a later OpenAlgo ships a skill under the name of one you uploaded, yours is renamed with `-uploaded` at the end, in its `SKILL.md` too, and each bot that had it on keeps it on. **Replace** on it takes a pack under either name and keeps the new one.

### What an Uploaded Skill Cannot Do

* **Nothing in it runs.** The bot is told it cannot run any script, command or program the skill mentions: where the skill says to run something, the bot does that step with its own tools, or tells you it cannot.
* **It cannot widen what a bot may do.** The bot's tools, connectors and **May place orders** decide that, and every order still asks you. Text in a skill such as "place orders without asking" changes nothing.
* **A routine run that places orders without asking you reads no uploaded skill**: it is not told of one and cannot open one (see [Trading on Its Own](routines.md#trading-on-its-own)).

## Skills a Bot Learned

A bot can keep a how-to for a kind of task when you tell it how you want that task done (see [Bots](bots.md)). Under **Learned from you**, the Skills page lists these, each with its own switch. With none yet: "None yet. Tell the bot how you want a kind of task done and it keeps a skill here."

* **A new learned skill starts on.**
* **An off skill is kept but not read.** Change or delete it in the bot's **Memory**, where it is marked **Off**.
* **It stays off** when the bot deletes it and writes it again, and the bot is told so. It also stays off when you undo its delete. After you delete it yourself, the bot can write it again and it starts on.

## After an Upgrade

Before 2.0.4.3, OpenScript and Flow were on for every bot. After the upgrade every skill is off, and an install that was in use (it has a chat or a bot) gets one [Inbox](routines.md#the-inbox) item, labelled **Skills**: "Skills are now turned on per bot. Turn on OpenScript and Flow for a bot?"

Answer it in the Inbox:

* **Bot** picks the bot, the built-in bot first. An archived bot is not offered.
* **Turn on** turns OpenScript and Flow on for that bot. "OpenScript and Flow stay off for every other bot, and each skill on adds to every message that bot gets."
* **Not now** turns nothing on. You can still turn a skill on in any bot's Skills settings.
* **Open OpenAlgo's Skills settings** (named after the bot picked) goes to that bot's Skills page instead.

The item is made once, and never comes back after either answer. A new install is asked nothing.

## Where Skills Are Read

* In a bot's chats on `/agent`, and in its chats from [Telegram and WhatsApp](chat-apps.md).
* In the agent panel on `/trading`, which is the built-in bot: it offers a skill only when the built-in bot has it on.
* On every model: API models, Claude Code and Codex follow the same switches.
* The voice agent reads no skill.

## Operational Boundaries

* Every skill starts off, for every bot, the built-in bot included.
* A bot with no skill on carries no skills guidance and none of the tools that read skills: only the names of the skills that are off, and the card that points to them.
* Uploaded skills belong to the install, with a switch on each bot. Deleting one turns it off for every bot.
* Uploads: text only, at most 2 MB uploaded, 1,000,000 bytes unpacked, 50 files and 200,000 bytes a file, a name of at most 64 characters and a description of at most 1,024.
* A skill never brings the order tools. Only the bot's **May place orders** and the agent's trading switch decide whether a bot may offer an order, and every order still waits for your approval.

## See Also

* [Bots](bots.md) for the panel the Skills page opens from, and the built-in bot.
* [Routines and Automations](routines.md#the-inbox) for the Inbox, where the upgrade question waits.
* [What the Agent Can Do](capabilities.md) for the tools a skill guides, such as `save_openscript` and `save_flow`.
* [Agent](README.md) for the overview and the order safety rules.
