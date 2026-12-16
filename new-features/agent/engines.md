# Engines

An engine is an AI program you install on the machine running OpenAlgo and sign in to with your own account: **Claude Code**, **Codex**, **OpenCode** or **Antigravity**. It answers in the Agent chat, in bots, in routines and in the agent panel on `/trading`, with the same tool steps, order approvals, usage lines and Stop as an API model, and it runs only OpenAlgo's tools.

Engines live in **Agent settings**, section **Engines** (`/agent/config/engines`). Each engine has a row with a **Set up** button, which reads **Manage** once the engine works.

## Turning an Engine On

1. **Install it.** OpenAlgo never installs an engine for you. The row shows the vendor's command to run in a terminal (in PowerShell or Command Prompt on Windows, as the row says) on the machine running OpenAlgo. Then press **Check again**.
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

OpenCode runs models from many providers through one program. OpenAlgo supports **OpenCode 1** (1.19.0 or newer) and **OpenCode 2** (2.5.1 or newer), and applies the right rules for whichever version it finds. A copy of OpenCode 2 older than 2.5.1 reads as one to update.

### Installing

The install command the row shows, npm's `opencode-ai` package, gives OpenCode 1, and so does OpenCode's own installer, which the [Docker install](#opencode-in-the-docker-install) uses. OpenCode 2 is a separate install from OpenCode. When the program on the machine changes from one version to the other, OpenAlgo notices it, and OpenCode has to pass its safety test again before it answers.

### Free Models and a Provider Sign-in

With no sign-in stored, OpenCode runs only its free models (OpenCode Zen's), which have a usage limit. The row reads "No sign-in stored: OpenCode's free models only".

To use a provider you have an account with, such as OpenCode Go, add its sign-in with the command on the row. OpenCode keeps one sign-in for each provider, so the row always shows the command to add one or replace a key, and once one is added, the command to remove one. The model menu then lists that provider's models under OpenCode. OpenAlgo never sees a password or a key: it learns only which sign-ins exist.

### OpenCode 1: Your Own Sign-ins

On OpenCode 1 the sign-ins are your own OpenCode's. The row shows `opencode auth login` (to add a provider or replace a key) and `opencode auth logout` (to remove one), and OpenAlgo reads which sign-ins exist from `opencode auth list`. OpenCode still runs with a home and a settings folder of OpenAlgo's own, so your own OpenCode settings, rules, agents, plugins and MCP servers are not loaded. Your sign-ins still work: OpenCode keeps reading them from its usual data folder.

### OpenCode 2: OpenAlgo's Own OpenCode

On OpenCode 2, OpenAlgo runs **an OpenCode of its own, one per OpenAlgo install**, with its own sign-ins. It has its own home, data folder, database, settings folder and cache, in OpenAlgo's engines folder. Your own OpenCode is untouched: OpenAlgo never reads or changes its sign-ins, its sessions, its automations or its background service, and signing OpenAlgo's OpenCode in or out never changes yours.

Why: OpenCode 2 keeps sign-ins, sessions and automations in one database, and every OpenCode 2 server runs its automation scheduler on the database it opens. On your own database, OpenAlgo's OpenCode could postpone your OpenCode automations and put OpenAlgo's chats in your session list. A profile of its own keeps the two apart.

So OpenAlgo's OpenCode starts with **no sign-in, on the free models only**, even where your own OpenCode is signed in. To sign it in:

1. Open **Agent settings**, **Engines**, **OpenCode**, **Set up** (**Manage** once OpenCode works).
2. Copy the sign-in command shown there and run it once on the machine running OpenAlgo: in PowerShell on Windows (there is no Command Prompt form), in a terminal elsewhere. It is `opencode auth login --standalone` with every folder pointed at OpenAlgo's profile, so it signs in OpenAlgo's OpenCode and not yours.
3. Press **Check again**.

The row says the same: "OpenAlgo's sign-ins to OpenCode are its own, apart from your own OpenCode: it has none until you add one with the command below, even where OpenCode is signed in on the machine running OpenAlgo. Signing in or out with these commands never changes your own." Once a provider is signed in, the sign-out command beside it removes one of OpenAlgo's sign-ins the same way.

**A model you added on OpenCode 1** under your own sign-in, such as an OpenCode Go model, keeps its id and stays in the menu after you move to OpenCode 2. Until OpenAlgo's OpenCode has that sign-in, the menu marks it **Sign in**, Agent settings, Models shows the same sentence under its name, and a message on it is refused with that sentence before it starts: "Sign in to OpenCode Go for OpenAlgo on the Engines page." The mark goes once you sign in and OpenAlgo checks OpenCode again. The free models never need a sign-in.

### Only OpenAlgo's Tools

Each reply runs OpenCode with every permission of its own denied and only that reply's OpenAlgo tools allowed, so its shell, file, web and task tools are not offered, even for a bot whose commands are on. Anything else that runs stops the reply and switches OpenCode off. While the machine holds OpenCode settings an administrator manages, OpenAlgo does not run OpenCode, and Agent settings says why.

### OpenCode in the Docker Install

The image does not include OpenCode. Install it inside the container with OpenCode's own installer, which needs no Node.js and gives OpenCode 1:

```bash
docker exec -it openalgo-web bash -c 'curl -fsSL https://opencode.ai/install | bash'
```

It runs its free models with no sign-in. To use a provider, sign in once:

```bash
docker exec -it openalgo-web /home/appuser/.opencode/bin/opencode auth login
```

Agent settings shows these commands for your container. The program, the sign-in and OpenCode's record of each chat stay on the `openalgo_home` volume, so updating the image keeps them. A sign-in that waits for a browser on the same machine cannot finish inside the container: choose one that gives you a code to paste or takes an API key.

## See Also

* [Agent Configuration](configuration.md) for the safety test, re-testing after an update, and an engine as the default model.
* [Agent](README.md#the-model-menu) for the model menu.
* [What the Agent Can Do](capabilities.md) for the tools an engine is given.
