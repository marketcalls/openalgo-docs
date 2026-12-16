# ChatGPT Subscription

A ChatGPT Plus or Pro plan can drive the OpenAlgo agent instead of an OpenAI API key. This is a second billing path, not a second key. The same model name exists on both paths and bills differently:

| Model id you register | How it authenticates | What it spends |
| --- | --- | --- |
| `openai/gpt-5.4` | an API key you paste | your OpenAI API credits |
| `chatgpt/gpt-5.4` | an OAuth sign-in | your ChatGPT Plus or Pro plan |

Most plan models share a bare name with an OpenAI API model. So two rows in your model registry can both read GPT-5.4 and send the bill to two different places, and the only thing separating them is the prefix on the stored model name. Everything described below exists to make that difference visible before you send a question rather than after.

## When to Use Which

Use the plan path for high-volume, routine work: repeated chart reads, option chain questions, indicator tables, anything you run many times a day. Those turns come out of quota you have already paid for.

Use an API key when you need a model the plan does not serve. New frontier models reach the API first, and the plan catalogue lags it. The plan is a way to move volume off metered billing, not a replacement for a key.

A plan turn is never free. It consumes plan quota, which is why OpenAlgo reports it as tokens with no cost rather than as `$0.00`.

## Where the Panel Is

The plan lives in **Agent settings** (`/agent/config`). Reach it from the admin section, where it is the **Agent Config** tile, or from the settings gear in the `/agent` chat header.

Agent settings opens on **Models**. Under **Your models** is a group titled **Plans**, with one row: **ChatGPT plan**. Its status reads "Not signed in" or "Signed in" with the account's email, and its button reads **Set up** or **Manage**.

## Signing In on the Computer Running OpenAlgo

This is the path when OpenAlgo runs on the computer in front of you, such as the desktop app or a local install opened at `127.0.0.1`.

1. Open **Agent settings**, **Models**, and press **Set up** on the **ChatGPT plan** row.
2. Press **Continue with ChatGPT**. OpenAI's own sign-in page opens in a new tab.
3. Sign in there with the account your ChatGPT plan belongs to, and allow plan usage. **Your ChatGPT password and any second factor go to OpenAI in that tab and never pass through OpenAlgo.** There is no code to copy or type.
4. OpenAI hands the sign-in back to OpenAlgo on this computer, and the tab says "OpenAlgo is finishing your ChatGPT sign-in. You can close this tab and return to OpenAlgo."
5. Come back to the OpenAlgo tab. The panel notices on its own within a few seconds, without a refresh.

While it waits, the panel says "Waiting for you to finish signing in", offers a link to open OpenAI's page again if no tab opened, counts down the time left, and offers **Cancel sign-in**. A sign-in not finished in fifteen minutes stops, and the panel says so: cancel it and start again.

OpenAI returns the sign-in to port 1455 on `127.0.0.1`, or to another free port when that one is taken. If no port can be opened, the panel says "OpenAlgo could not open a local port for the ChatGPT sign-in." Close other programs that are signing in to ChatGPT and try again.

## Signing In for a Remote Server or a Docker Install

OpenAI's sign-in page can hand a sign-in back only to the computer the browser runs on. When OpenAlgo runs on a remote server, in Docker, or behind nginx or a tunnel, the panel offers **Sign in on your own computer** instead, in four steps:

1. **Download the sign-in tool** from the panel. It is one file, `chatgpt_sign_in.py`, and needs Python 3.8 or newer on your computer.
2. **Get an import code**. It works once, for ten minutes, and has a **Copy code** button. An expired code offers **Get a new code**. "Enter this code only in the sign-in tool on your own computer. If anything else asks you for it, get a new code."
3. On your computer, open a terminal in the folder you saved the tool to and run the command the panel shows, with your own OpenAlgo address in it (on Windows, type `py` in place of `python3`):

   ```
   python3 chatgpt_sign_in.py --server https://<your-openalgo-domain>
   ```

   The tool opens OpenAI's sign-in page in your browser. Sign in with the account your plan belongs to, allow plan usage, then enter the import code when the tool asks for it.
4. Come back to the panel. It notices on its own within a few seconds once the sign-in arrives. Your server checks the sign-in with OpenAI before it keeps it.

The tool sends a sign-in only to an `https` address, or to OpenAlgo on the same computer. If the settings page is open over plain `http` from another machine, the panel warns you and asks you to open OpenAlgo over `https` first.

The tool can also keep the sign-in in a file and upload it later: `--save FILE` saves it, readable only by you, and `--upload FILE --server <address>` sends it. ChatGPT refuses a saved sign-in more than 30 days old. Delete a saved file once it is uploaded, because it holds access to your plan. `--no-browser` prints the sign-in address instead of opening it. Restarting OpenAlgo voids an import code that was not used.

## What Signed In Shows

The first time, a card says "You're using your ChatGPT plan", with **Got it**. After that the panel lists:

* **Signed in as**: the email of the ChatGPT account.
* **ChatGPT plan**: "Plan usage allowed" or "Plan usage not allowed". When it is not allowed, `chatgpt/` models cannot run: disconnect, then sign in again and allow plan usage on OpenAI's page.
* **Credential**: a fingerprint of the sign-in, never the token itself.
* **Signed in from**: "The machine running OpenAlgo" or "Your own computer, with the sign-in tool".

Below them are **Disconnect** and a **Manage usage** link to your ChatGPT settings. The sign-in is kept encrypted in this instance's database, and OpenAlgo renews it on its own.

## Adding a Plan Model

Connecting the plan adds no model by itself. Once you are signed in, the **ChatGPT plan** is an AI in the chat's [model menu](README.md#the-model-menu), under **Cloud**: choose **AI**, then **ChatGPT plan**, then one of its models. A model you have not used yet is added when you pick it, so the quickest path never leaves the chat.

You can also add one from Agent settings, Models:

1. Scroll to **Add a model**, under **Plans**. The ChatGPT provider is not one of the pinned cards, so use the provider search box or **Show more providers** to find the card named **ChatGPT**. It carries a `runs on your plan` badge instead of the key badges the other providers show.
2. Open it. A notice at the top reads "These bill to your plan, not to API credits", and repeats that most of these models also exist under OpenAI with the same name and a per-token price.
3. Pick a model and add it. The dialog offers no API key field for a `chatgpt/` model, because there is no key to give: its credential is the sign-in you just made. The model is stored with its `chatgpt/` prefix intact and its provider kind is LiteLLM.
4. The suggested display name is **ChatGPT Plan: GPT-5.4** rather than GPT-5.4. The billing path leads because that is the half you scan for when two rows share a model name, and because the model column is the one most likely to truncate. The name stays editable.
5. Press **Test** on the new row. The test is a real one-token streamed completion against the provider, so it answers the only question that matters: whether your account can actually run that model. A refusal is stored verbatim and shown in the row's detail.

## Telling the Two Paths Apart

Once a plan model is registered, the billing path is labelled everywhere the model is named:

* In the models table, a `ChatGPT plan` badge sits next to the model id, and the Key column reads the plan fingerprint with "your ChatGPT plan sign-in" under it. Before a plan is connected it reads "No plan connected yet" instead.
* In the model button (in the chat header, or in the composer on a phone), the word `on plan` appears next to the model name.
* In the model menu, plan models sit under their own AI, **ChatGPT plan**, in the **Cloud** group, apart from OpenAI's API models under **API keys**.
* When **Show token usage in chats** is on (Agent settings, **Behaviour and limits**; it is off by default), the usage line under an answer reports tokens as usual and then, in place of a price, the words `included in your ChatGPT plan`. Not `$0.00`, which would claim the turn was free, and not the dash used for a model whose price is unknown. A conversation held entirely on the plan says so instead of showing a running total.

A plan model can also answer in the chart panel on [`/trading`](../trading-terminal.md): pick it in the panel's own model menu, or make it the default.

## Which Models the Plan Serves

Once you are signed in, the ChatGPT provider card lists the models OpenAI offers your account, read from OpenAI and refreshed every five minutes, so a new model appears without an OpenAlgo update. The model menu's **ChatGPT plan** lists the same models, those that can call tools. With no sign-in, or when OpenAI's list cannot be read, the card shows OpenAlgo's own list instead and says so.

Treat the list as advisory. Which models a particular plan may use is between you and OpenAI, and a Plus plan need not match a Pro one. The **Test** button on the model row is what answers for your account.

## Signing Out, and a Lapsed Plan

**Disconnect** asks first, in a dialog titled "Disconnect your ChatGPT plan": "OpenAlgo deletes its copy of your ChatGPT sign-in and asks OpenAI to withdraw OpenAlgo's access." A sign-in made with the sign-in tool cannot be withdrawn by OpenAI from here, so the dialog asks you to remove OpenAlgo's access in your ChatGPT settings as well. Any model you registered under `chatgpt/` stays in the registry and stops working until you sign in again, which is why those rows are not removed for you: they are your configuration, and you probably want them back the moment you sign in again.

OpenAlgo remembers the account it was last signed in to, and the next sign-in has to use that same account. To move this instance to a different ChatGPT account, disconnect, then press **Remove saved ChatGPT account**, then sign in with the other account.

The same applies when a subscription lapses rather than being disconnected. The model row stays, and the plan behind it does not. A `chatgpt/` model with no usable credential is refused before the first token of the answer, with "Sign in with ChatGPT in agent settings to use your ChatGPT plan.", rather than being allowed to start and fail halfway. Press **Test** on the row to see the provider's own reason.

## Upgrading From an Earlier Sign-In

Earlier versions signed in to a ChatGPT plan with a code typed on OpenAI's device page. That sign-in cannot be carried over, so the upgrade removes it. Run the upgrade migrations (`cd upgrade && uv run migrate_all.py`), then sign in again as described above. Until you do, `/agent` shows a banner, "Sign in to ChatGPT again", with **Sign in again** and **Dismiss**, and the ChatGPT plan panel says your earlier sign-in was removed.

## Operational Boundaries

* A plan turn reports tokens and no cost. It is neither free nor unpriced: it consumed quota you pay for monthly, and there is no per-token price to show.
* A plan is not an entitlement. Model availability is decided by OpenAI for your account, and the newest frontier models reach the API before the plan.
* Nothing here is read from `.env`. The sign-in is one encrypted row in this instance's own database.
* If the panel cannot read whether a plan is signed in, it says "OpenAlgo could not read whether a ChatGPT plan is signed in." and offers **Try again**. Every other model on the page is unaffected.
* One sign-in runs at a time. While one is waiting, the panel offers only **Cancel sign-in**.
* Signing in directly needs a browser on the computer running OpenAlgo, with nothing such as nginx or a tunnel in between. Anything else uses the sign-in tool.
* The billing path changes nothing about order safety. Every order tool still pauses for your approval whichever model proposed it. See [Agent](README.md) for that path, and [Analyzer mode](../api-analyzer.md) for where an approved order lands.

## See Also

* [Agent](README.md) for the overview and the three surfaces.
* [Voice Agent](voice.md) for Vega, the microphone on `/agent`.
* [Agent Configuration](configuration.md) for the rest of Agent settings: registering a model, storing an API key, the trading switch and web search.
* [What the Agent Can Do](capabilities.md) for the toolkits a plan model is given, which are the same ones any other model gets.
* [Agent by Example](examples.md) for what a plan turn looks like in a conversation.
