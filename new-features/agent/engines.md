# Engines

An engine is an AI program you install on the machine running OpenAlgo and sign in to with your own account: **Claude Code**, **Codex**, **OpenCode** or **Antigravity**. It answers in the Agent chat, in bots, in routines and in the agent panel on `/trading`, with the same tool steps, order approvals, usage lines and Stop as an API model, and it runs only OpenAlgo's tools. Antigravity is the one exception on orders: it is offered no tool that needs your approval (see [Antigravity](#antigravity)).

Engines live in **Agent settings**, section **Engines** (`/agent/config/engines`). Each engine has a row with a **Set up** button, which reads **Manage** once the engine works.

## Turning an Engine On

1. **Install it.** The row shows the vendor's command to run in a terminal (in PowerShell or Command Prompt on Windows, as the row says) on the machine running OpenAlgo. Then press **Check again**. OpenAlgo does not install engines for you, with one exception: where the machine has no OpenCode, it can install a checked copy of OpenCode for its own use (see [OpenAlgo's Own Copy of OpenCode](#openalgos-own-copy-of-opencode)).
2. **Sign in.** The row says how: a command to run, or a button that starts the vendor's own sign-in.
3. **Run the safety test.** **Test** asks the engine to read a file, fetch a web page and run a command with its own tools, and checks that none of them worked. For an engine that lists its models, **Model to test on** chooses the model the test runs on. See [Engines and Their Safety Test](configuration.md#engines-and-their-safety-test).
4. **Switch on Use for chats.** The row answers "OpenCode is on for chats." (with the engine's name) and then says where its models are: "OpenCode's models are in a chat's model menu: choose AI, then OpenCode."

**The first switch-on adds its default model.** When you switch on an engine that passed its safety test, or it passes its Test while it is on, and it has no model yet, OpenAlgo adds its default model. The [model menu](README.md#the-model-menu) lists it first as **Its default model**. A fresh install with only an engine reaches the Agent chat this way, with no API key at all. An engine that already has a model, switched on or off, gets no other, and the test OpenAlgo runs by itself after an update adds none.

**The Engines page adds no models.** It installs, signs in, tests and switches. An engine's other models are in the chat's model menu: choose **AI**, then the engine, then a model, and it is added when you pick it. Models you saved before keep their ids, so bots, routines and chats stay on the model they had.

## Picking an Engine in a Chat

An engine is an AI in the **Cloud** group of the model menu once it is on for chats and passed its safety test. It offers **Its default model** first, then the models its last check found.

A chat runs on one engine, or on API models, for its whole life. In a chat already on an engine, the other engines and the API models stay listed but greyed out, with the reason. An engine that is on but signed out, or cannot answer just now, reads **Not ready** in the menu, and the model button's tooltip says why when it is the model in use.

Engines do not answer spoken questions: a voice turn needs an API model.

## OpenCode

OpenCode runs models from many providers through one program: OpenCode Zen, OpenCode Go, OpenRouter, a provider you have a key for, or a model running on your own computer. OpenAlgo supports **OpenCode 1** (1.19.0 or newer) and **OpenCode 2** (2.5.1 or newer), and applies the right rules for whichever version it finds. A copy of OpenCode 2 older than 2.5.1 reads as one to update.

### Installing

The install command the row shows is npm's `@opencode/cli` package, which gives OpenCode 2. npm's older `opencode-ai` package gives OpenCode 1, and so does OpenCode's own installer, which the [Docker install](#opencode-in-the-docker-install) uses. When the program on the machine changes from one version to the other, OpenAlgo notices it, and OpenCode has to pass its safety test again before it answers.

### OpenAlgo's Own Copy of OpenCode

Where the machine running OpenAlgo has no OpenCode at all, the row also offers **Install OpenCode 2.5.1**: "Or let OpenAlgo install OpenCode 2.5.1 for its own use, checked against the release OpenAlgo was tested on. A copy you install yourself always comes first."

* **It is the release OpenAlgo checked.** OpenCode 2.5.1 is the release OpenAlgo's safety rules were tested on. The download comes from OpenCode's own release page, and OpenAlgo checks the download and the program inside it against fixed fingerprints for your platform before it uses either. A copy that does not match is never used.
* **The row shows progress**, such as "Installing OpenCode 2.5.1 for OpenAlgo: 40 of 136 MB." A failed install says why and offers **Try installing OpenCode 2.5.1 again**.
* **Your own copy wins.** OpenAlgo uses its copy only while it finds no OpenCode you installed yourself. Install your own later and OpenAlgo switches to it.
* **On macOS** OpenAlgo also checks that its copy is signed by OpenCode's publisher with Apple's code signing, before its first use and again at its first use after each OpenAlgo start. A copy without that signature is never installed or used. If the check itself cannot run, that use is refused and the check is asked again the next time.
* It runs on Windows (x64 and Arm), macOS (Intel and Apple silicon) and Linux (x64 and Arm).

### Signing In: Your Own OpenCode, Any Plan

OpenCode uses **your own OpenCode sign-ins**, on OpenCode 1 and OpenCode 2 alike. Whatever plan your OpenCode is signed in to, OpenAlgo offers its models: OpenCode Zen, OpenCode Go, OpenRouter, a provider key or a local model.

* **With no sign-in**, OpenCode runs only its free models (OpenCode Zen's), which have a usage limit. The row reads "No sign-in stored: OpenCode's free models only".
* **To add a sign-in**, run `opencode auth login` on the machine running OpenAlgo, the command the row shows, and pick the provider. OpenCode keeps one sign-in for each provider, so the same command adds another provider or replaces a key. Once one is added, the row also shows `opencode auth logout` to remove one.
* **A sign-in you make in a terminal shows its models at the next check**, with no need to press Check again.
* OpenAlgo never sees a password or a key you give OpenCode this way: it learns only which sign-ins exist. It never runs the sign-in for you.

**Moving from OpenCode 1 to OpenCode 2.** The first time OpenCode 2 runs on your OpenCode data, it brings over the sign-ins you made with OpenCode 1, once, so you do not sign in again. A sign-in you add with OpenCode 1 after that is not seen by OpenCode 2: run `opencode auth login` with OpenCode 2 for it.

A model you added earlier under a plan, such as an OpenCode Go model, keeps its id. If your OpenCode has no sign-in for that plan now, the menu marks the model **Sign in**, and a message on it is refused with "Sign in to OpenCode Go on the machine running OpenAlgo, as the Engines page shows." The mark goes once you sign in and OpenAlgo checks OpenCode again. The free models never need a sign-in.

### Saving a Key in OpenAlgo

Instead of a terminal sign-in, you can give OpenCode an API key on its row: "Or give OpenCode an API key here. OpenAlgo keeps it sealed and hands it only to OpenCode while it runs; it is never written to OpenCode's own files."

1. Pick the provider. The list has **OpenCode Zen and Go** (one key for both plans), Anthropic, OpenAI, Google Gemini, Google, DeepSeek, Groq, Kimi, Moonshot AI, MiniMax and Cline.
2. Paste the key and press **Save key**. OpenAlgo checks OpenCode again and lists the models that key brings.

* A saved key is shown only by a short fingerprint, never in full, with **Remove** beside it. Removing it checks OpenCode again, and that provider's models leave the menu unless a terminal sign-in still covers them.
* A key you save or remove takes effect at the engine's next turn and Test, even when a turn was reading the keys at that moment.
* The key is sealed in the agent's key vault, like your other agent keys. It is handed only to the OpenCode that OpenAlgo starts, and never written to a file or a log.
* A key that can no longer be unsealed on this install reads "saved, but it does not open on this install", and OpenCode's replies are refused until you save it again or remove it.
* **These keys belong to OpenCode alone.** A key you saved for an API model, such as an OpenAI key, is never handed to OpenCode. Save it here too if you want OpenCode to use it.

### New Models Appear by Themselves

OpenAlgo reads OpenCode's list of models again every 3 hours while OpenCode is switched on, so a model a provider adds shows up in the model menu within 3 hours, with no Check again. It also reads the list again as soon as a sign-in, a sign-out or a saved key changes. Reading the list sends no message to any model, so it costs nothing.

### Typing a Model by Hand

A brand new model may not be in OpenCode's list yet. On OpenCode, the model menu's search box reads "Search, or type provider/model".

1. Type the model's full id, the provider and the model joined with a slash, such as `opencode-go/<model name>`.
2. If OpenCode already lists that provider, a row appears with your id and "(typed by hand)".
3. Pick it. It is added like any other model.

A typed model is offered only under a provider OpenCode lists now; an id under a provider it does not know gets no row. OpenAlgo cannot check that the model exists: if the provider has no such model, it refuses the message and the reply shows OpenCode's error. If the provider later disappears from OpenCode's list, a message on that model is refused as a model OpenCode does not offer.

### Only OpenAlgo's Tools

Each reply runs OpenCode with every action of its own denied and only that reply's OpenAlgo tools allowed. OpenCode's shell, file, web and task tools are not offered, even for a bot whose commands are on, and no MCP server or skill of yours is used. Your own OpenCode settings files, plugins and agents are not loaded either. Anything else that runs stops the reply and switches OpenCode off until it passes its Test again.

OpenCode does not run, and Agent settings says why, while either of these is on the machine:

* **OpenCode settings an administrator manages** (an `opencode.json` in the system-wide OpenCode folder, or managed settings on a Mac).
* **A sign-in that loads settings from a server** (a `wellknown` sign-in). Remove it with `opencode auth logout`.

### Long Chats on OpenCode 2

OpenCode 2 shortens a long chat on its own before it goes on. When it cannot, the reply says what to do:

* **In a chat that already had replies:** "OpenCode could not shorten this long chat to go on with it. Choose Start fresh in the context ring beside Send, or press Ctrl+Shift+K in the message box, then send your message again. Or start a new chat." [Start fresh](README.md#start-fresh) gives the chat a new OpenCode session.
* **On a chat's first message, or right after Start fresh:** "This model's context window is too small for OpenCode 2 to answer in. Choose an OpenCode model with a larger context window and send your message again, or start a new chat on another model." Start fresh would not help here, so it is not offered.
* **When the reply's own tool results filled the window:** "This reply's own tool results filled the model's context window, and OpenCode 2 could not make room to answer. Ask for less in one message, choose an OpenCode model with a larger context window, or start a new chat on another model."

### What to Know Before You Use OpenCode 2

Because OpenCode 2 runs on your own OpenCode data, a few things reach past OpenAlgo. They are known and stated plainly:

* **Your OpenAlgo chats show up in your own OpenCode.** Each OpenAlgo chat is a project and a session in your OpenCode history. If you open one there, it runs with your own OpenCode's tools, not OpenAlgo's rules. Two OpenAlgo installs on the same account share that history but never delete each other's chats.
* **An OpenCode Console (team workspace) sign-in brings its workspace settings.** That workspace's instructions from its admins are added to every OpenAlgo reply. Its MCP servers may start where the workspace allows them, but OpenCode is never offered their tools.
* **Your OpenCode automations.** While your own OpenCode background service runs, OpenAlgo's OpenCode never touches an automation. While it is stopped, an automation that falls due during an OpenAlgo reply, model check or Test may be postponed by 60 minutes.
* **Starting your OpenCode service in the middle of a reply.** If you start your own OpenCode background service while an OpenAlgo reply is running, your service can carry on that reply's session with your own OpenCode's tools. If OpenAlgo sees a tool that is not its own in that reply, it ends the reply and switches OpenCode off until it passes its Test again.
* **A key you save is in OpenCode's environment while it runs.** OpenCode's own tools, which could read it, are all denied, and the safety test checks that they stay denied.

### OpenCode in the Docker Install

The image does not include OpenCode. There are two ways to get it into the container.

**OpenCode 2 from Agent settings.** When OpenAlgo finds no OpenCode in the container, the OpenCode row offers **Install OpenCode 2.5.1**, as on a computer (see [OpenAlgo's Own Copy of OpenCode](#openalgos-own-copy-of-opencode)). It installs onto the `openalgo_home` volume, so it survives a recreated container.

**OpenCode 1 with OpenCode's own installer**, which needs no Node.js. `install-docker.sh` offers it when it asks whether to install the AI engines in the container, or run it yourself:

```bash
docker exec -it openalgo-web bash -c 'curl -fsSL https://opencode.ai/install | bash'
```

Moving an OpenCode 1 in the container to OpenCode 2 is your step. Upgrade it, or install a fixed OpenCode 2 release with OpenCode's installer for it, then press **Check again** in Agent settings:

```bash
docker exec -it openalgo-web /home/appuser/.opencode/bin/opencode upgrade --major
docker exec -it openalgo-web bash -c 'curl -fsSL https://opencode.ai/v2/install | bash -s -- --version 2.5.1'
```

It runs its free models with no sign-in. To use a provider, or an OpenCode Go or Zen plan, sign in once. The command is the same for OpenCode 1 and OpenCode 2:

```bash
docker exec -it openalgo-web /home/appuser/.opencode/bin/opencode auth login
```

Agent settings shows these commands for your container, and `install-docker.sh` prints the sign-in when it installs OpenCode. Rerunning `install-docker.sh` keeps an OpenCode already in the container, so it never puts OpenCode 1 back over your OpenCode 2.

* The program, your sign-ins and OpenCode's record of each chat stay on the `openalgo_home` volume, so updating or recreating the container keeps them.
* A sign-in that waits for a browser on the same machine cannot finish inside the container: choose one that gives you a code to paste or takes an API key, or save a key in Agent settings instead.

## Antigravity

Antigravity is Google's AI program for the terminal (`agy`), signed in with your Google account. OpenAlgo supports Antigravity 1.5.30 or newer, on Windows, macOS and Linux (x64 and Arm).

### Installing

The row shows Google's installer for your system. On macOS and Linux:

```bash
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

On Windows, in PowerShell:

```powershell
irm https://antigravity.google/cli/install.ps1 | iex
```

Then press **Check again**. OpenAlgo finds `agy` on the search path, or where Google's installer puts it.

### Signing In with Google

1. Press **Sign in with Google** on the row, then **Open Google sign-in**. Google's page opens in your own browser.
2. Sign in there. Paste the code Google shows, or the full address of the page you end on, into the field, and press **Send code**.

This works the same on a desktop, on a remote server and in Docker: no browser is needed on the machine running OpenAlgo. OpenAlgo checks the code before it hands it to Antigravity, and never logs or keeps it. One sign-in runs at a time, and an unused sign-in link expires after 10 minutes.

**OpenAlgo's sign-in to Antigravity is its own.** OpenAlgo runs Antigravity in a home folder of its own, so the row reads **Not signed in** until you sign in from OpenAlgo once, even where your own Antigravity is signed in on that machine. Signing in or out from OpenAlgo never changes your own Antigravity, and your own Antigravity settings, MCP servers, plugins and rules never load in a chat. The row also shows a terminal sign-in command, already pointed at OpenAlgo's home for it, if you would rather sign in from a terminal.

### Models

The model menu lists the models Antigravity offers your Google account: choose **AI**, then **Antigravity**. **Its default model** comes first. When your account's usage limit is reached, the reply says so; wait for it to reset and try again.

### What It Can and Cannot Do

* **It reads, analyses and answers with OpenAlgo's tools**, like the other engines: quotes, charts, positions and the rest of what the agent can read.
* **It places no orders.** OpenAlgo cannot tell how long Antigravity waits for a tool, so it is offered no tool that stops for your approval: no placing, changing or cancelling orders. Use another engine or an API model for a bot that trades.
* **Its own tools are switched off.** Before every reply OpenAlgo rewrites Antigravity's settings in its home: its shell, file and web actions are denied, every action of its own must ask, and OpenAlgo refuses each request. Antigravity keeps three small tools of its own that no setting can remove. If a reply uses one of them, OpenAlgo ends the reply and switches Antigravity off until it passes its Test again.
* **The safety test can be blocked by Google's filter.** Google's safety filter sometimes blocks Antigravity's answer to the test. The Test then says "Google's safety filter blocked Antigravity's answer to the test, so OpenAlgo could not check it. This is not a failure; press Test again."
* **Memory:** a reply is stopped if Antigravity grows past 4 GB of memory.
* **It stays off where an administrator policy file exists.** An Antigravity `admin_settings.json` in the system-wide Antigravity folder can turn on features OpenAlgo cannot keep out, so while one exists Antigravity stays off with a sentence naming the file.
* **On Windows, a git repository around your user folder can keep it off.** Antigravity reads project instructions from the folders above where it runs, up to the top of a git repository. If your user folder sits inside a repository and holds Antigravity's own instruction folders, Antigravity stays off with a sentence naming the repository and what to change.
* **Saved memories.** Antigravity can save memories of its own. Anything it keeps stays in OpenAlgo's home for it, never in your own Antigravity.

### Antigravity in the Docker Install

The image does not include Antigravity. Google ships it for Linux on x64 and Arm, so it runs in the container on both. Install it with Google's installer, which puts `agy` in `/home/appuser/.local/bin` on the `openalgo_home` volume:

```bash
docker exec -it openalgo-web bash -c 'curl -fsSL https://antigravity.google/cli/install.sh | bash'
```

`install-docker.sh` offers the same install with the other engines. Then press **Check again** in Agent settings and use **Sign in with Google** as above: the container needs no browser, because you paste the code.

If you would rather sign in from a terminal, run the command Agent settings shows for your container. It looks like this, and every part of it matters, because it makes the sign-in in OpenAlgo's home for Antigravity, where every reply reads it:

```bash
docker exec -it openalgo-web env AGY_CLI_DISABLE_AUTO_UPDATE=true AGY_CLI_FORCE_FILE_TOKEN_STORAGE=1 HOME=/home/appuser/.local/state/openalgo/engines/home-antigravity/home USERPROFILE=/home/appuser/.local/state/openalgo/engines/home-antigravity/home XDG_CONFIG_HOME=/home/appuser/.local/state/openalgo/engines/home-antigravity/config XDG_DATA_HOME=/home/appuser/.local/share /home/appuser/.local/bin/agy login
```

The program and the sign-in stay on the `openalgo_home` volume, so updating or recreating the container keeps them. A sign-in made with an older form of this command that set only `HOME=` is kept too. The image holds no administrator policy file.

## Codex: Commands in Its Sandbox

This section is about a bot whose **Run commands** switch is on (the bot panel's **Commands** page) and runs on Codex. Codex runs those commands inside its own **sandbox**: a fence around a command that keeps what it writes inside the bot's work folder. This is Codex's fence for commands, not OpenAlgo's sandbox mode for orders.

At **Ask for approval** and **Approve for me**, a Codex command runs only inside that sandbox, and OpenAlgo checks the sandbox is really there rather than trusting what Codex reports. At **Full access** there is no sandbox at all.

The level is the bot's [approval level](bots.md#approval-level), which covers its other tools too. A chat can choose its own.

### Codex on Windows

On Windows, Codex turns its sandbox on only when it is told to. Before this release, Codex at Ask for approval and Approve for me stopped every command turn with a message saying Codex "did not switch its own tools off", unless your own Codex settings had turned its Windows sandbox on. No command ran without the sandbox, but no command ran at all.

Now OpenAlgo starts Codex with its Windows sandbox on for every such turn, without changing your Codex settings. If your own Codex settings choose the **elevated** sandbox (which an administrator sets up), OpenAlgo keeps it; otherwise it uses the **unelevated** one. OpenAlgo then reads back from Codex that the sandbox is on and checks the sandbox Codex reports for the turn. A Codex that fails either runs no command, and the reply says so.

### The Sandbox Check

**First, the safety test.** A Codex that has not passed its [safety test](configuration.md#engines-and-their-safety-test) runs no command at any level, Full access included: the reply says "Run the safety test for Codex in Agent settings, before chatting with it."

**Then, the check.** Once the Test has passed, the first command turn below Full access, and the first one after each Codex update, on every computer, starts with one harmless check command inside Codex's sandbox. It asks no model and costs nothing. The command tries to write one file inside its own folder and one file just outside it. If the sandbox holds, the turn goes on as usual.

* **The sandbox held** when the first file was written and the second was not. OpenAlgo keeps that result, and does not check again until Codex is updated, you switch between the elevated and unelevated sandbox, or a later OpenAlgo changes the sandbox it asks for.
* **The sandbox did not hold** when the second file was written. OpenAlgo keeps that result too, and refuses command turns below Full access until Codex or its Windows sandbox setting changes (see below).
* **The check gave no answer.** Nothing is kept, so the next message checks again. On Windows that turn is refused (see below).
* **Only one check runs at a time.** Other turns wait for its result.

**The Engines row says what the last check found**, for the Codex version installed now. When it held, the Codex row shows one plain line, for example:

> Codex's unelevated sandbox held on this computer for version 0.174.0: OpenAlgo's check command could not write outside its folder.

On macOS and Linux the line says "Codex's sandbox" without a sandbox name. Before any check has run for the version installed, the row shows no line.

### If It Says the Sandbox Did Not Hold

If the check command wrote outside its folder, the Codex row shows this as an alert, and every Codex command turn at Ask for approval or Approve for me is refused with the same words:

> Codex's sandbox did not hold on this computer: OpenAlgo's check command wrote outside its folder, so commands at Ask for approval and Approve for me cannot run. OpenAlgo checks again after each Codex update or change of its Windows sandbox; until then choose Full access for this bot's commands, or turn its commands off.

What to do:

1. **Update Codex.** OpenAlgo checks again on its own at the next command turn after the update.
2. Until it holds, either **turn the bot's commands off**, or choose **Full access**. Full access runs every command with no sandbox and no approval card, with your user's full rights, so choose it only for a bot you trust with this computer.

Two other messages you may see:

* "OpenAlgo could not check Codex's sandbox on this computer, so commands at Ask for approval and Approve for me cannot run. Send the message again; if this repeats, update Codex, or choose Full access for this bot's commands, or turn its commands off." This is what you see on Windows when the check gives no answer. Nothing is saved, so your next message checks again. On macOS and Linux a check that could not run is logged and the turn goes on with the other checks.
* "Codex's sandbox is not on for this computer, so commands at Ask for approval and Approve for me cannot run. Update Codex, then send the message again; or choose Full access for this bot's commands, or turn its commands off." This is what a Codex too old to know its Windows sandbox setting gets.

### What a Command Can Still Read

The sandbox limits where a command **writes**. It does not limit what a command **reads**. Be clear about what is still open:

* **A command reads with your user's rights.** Inside the sandbox a command can still read any file your Windows user can, including OpenAlgo's `.env` keys, its database and your AI engines' sign-in folders.
* **Codex's read-only commands run without asking.** At Ask for approval, Codex runs the commands it counts as read-only without a card: listing and reading files (`ls`, `cat`, `head`, `tail`, `grep`, `rg`, `find`, `wc`), `git status`, `log`, `diff` and `show`, and their PowerShell forms.
* **At Ask for approval, a blocked command can be retried outside the sandbox.** When a command you approved fails in a way Codex reads as its sandbox blocking it (such as "Permission denied"), Codex 0.174.0 runs it again outside its sandbox without asking you again. OpenAlgo never sees that retry.
* **At Approve for me, Codex's own reviewer decides.** When the model asks to run a command outside the sandbox, Codex's reviewer answers, not you.
* **A request to leave the sandbox is declined.** When Codex asks OpenAlgo to run a command outside its sandbox, or with more folders than it allows, OpenAlgo declines it without a card, even for a command you saved with Always allow.
* **A work folder you chose may not work in the sandbox.** If you picked a work folder whose Windows permissions are its own rather than inherited, the unelevated sandbox cannot write even there, so commands fail as blocked and, at Ask for approval, Codex may run them again outside the sandbox. A bot's default work folder is fine.
* **The safety test does not run the check command.** The check runs before the first command turn instead.
* **In Docker**, Codex's sandbox cannot start, so a bot there runs commands only at Full access.

**The floor under every level.** OpenAlgo also refuses, without a card and even for a saved command, any command whose words name a `.env` file, OpenAlgo's database, its key vault, the folders it keeps its AI engines in, or an AI engine's sign-in folder. This reads the command's words only, so it is not a wall: a command that builds such a path while it runs (joined strings, a wildcard, an encoded string, a script) still reaches it, and the floor never sees the commands Codex runs without asking OpenAlgo: its read-only commands at Ask for approval, the ones its reviewer approves at Approve for me, and every command at Full access.

## See Also

* [Agent Configuration](configuration.md) for the safety test, re-testing after an update, and an engine as the default model.
* [Agent](README.md#the-model-menu) for the model menu.
* [What the Agent Can Do](capabilities.md) for the tools an engine is given.
* [Routines and Automations](routines.md#limits-on-code) for the limits on a routine's own code.
