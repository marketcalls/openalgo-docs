# Routines

A routine is a task a bot does without you asking each time: "every weekday at 9:20, check my positions", "when my TradingView alert fires, look at the chart and tell me what you see", "whenever an order of mine is rejected, tell me why". Each run opens a new chat of the bot's, starting with the task, so you read the answers when you like. What a run found also lands in your [Inbox](#the-inbox), and can be sent to Telegram, WhatsApp, Slack or Discord as a [bot report](#bot-reports-on-telegram-whatsapp-slack-and-discord).

A routine never trades on its own. An order a run suggests waits for your approval like any other, and a routine offers orders at all only if you switch that on.

A routine starts in one of three ways:

| Starts | When it runs |
| --- | --- |
| **On a schedule** | Daily at a time, every few minutes between two times, or once. |
| **From a webhook** | When TradingView, Chartink or any app that sends webhooks calls its address. |
| **On an event** | When something happens to your orders in OpenAlgo. |

For a bot that comes back once to a single chat ("check NIFTY at 2:30") or waits for a price or an order, see [Watches and Check-backs](watches.md).

## Making a Routine

### By Asking

In a chat with the bot, say what you want and when:

```
every weekday at 9:20, check my positions and tell me which are down more than 2%
```

```
whenever an order of mine is rejected, tell me why
```

The bot makes the routine and tells you its number and schedule. It can also list, change, pause, resume and delete its routines when you ask. A routine made this way may search the web if the chat could, and never offers orders: switch that on in the panel if you want it.

A bot changes its routines only when you ask in a chat. A routine's own run cannot make or change routines. A webhook routine is never made in a chat, because its address is a secret: make it on the Routines page.

### On the Routines Page

Open the bot's panel (its name in the chat header, or **Edit profile** in its sidebar menu). On the **Details** tab, **Routines** ("Tasks it does on a schedule") opens the bot's list. Press **Add a routine**.

* **Name**: a short name, such as "Morning positions".
* **What to do each run**: the task, in your words. Up to 2,000 characters.
* **Starts**: **On a schedule**, **From a webhook** or **On an event**. This cannot be changed after the routine is added.
* For a schedule, **How often**: **Daily**, **Repeating** or **Once**, then the time in IST and the days.
* **Only on trading days** (schedule only, not for Once): skips the days NSE is closed. On by default.
* **May search the web**: on by default.
* **May offer orders**: off by default. "Every order still waits for you to approve it."
* **May trade on its own** (a scheduled routine that may offer orders): off by default. See [Trading on Its Own](#trading-on-its-own).

Press **Add routine**. Each bot can hold up to 20 routines, and the built-in bot has routines too.

## On a Schedule

All times are IST.

| How often | What you set |
| --- | --- |
| **Daily** | A time, on the days you choose. |
| **Repeating** | Every 5 to 720 minutes, from one time until another, on the days you choose. |
| **Once** | A date and a time ahead. The routine switches itself off once that time is taken. |

New routines start at 09:20 on Monday to Friday, and a repeating one every 15 minutes until 15:30. Change any of it.

**It runs while you are away**, as long as OpenAlgo is running. The schedule is checked every 15 seconds. If OpenAlgo was stopped, the routine runs once for the newest time it missed, not once for every time. A time missed by more than 12 hours is not run late and is shown as missed. A time that comes while the previous run is still answering is skipped.

If a routine's runs fail to start three times in a row, the next try waits an hour, and after that four hours. The card says "Could not start N times in a row, so it now waits longer between tries."

## From a Webhook

A webhook routine runs when its address is called. Paste the address into a TradingView alert, a Chartink scan, or anything else that can send a webhook, and your bot looks at what happened the moment the alert fires.

1. Add a routine and choose **From a webhook**. Write the task as usual: what the bot should do when the alert arrives.
2. Press **Add routine**. The card shows the address with "Copy this address now: it is shown only this once." Press **Copy address**.
3. Paste it as the webhook URL in TradingView, Chartink or your app.

The address looks like this, with your own OpenAlgo address in front and a long random code at the end:

```
https://<your-openalgo-domain>/agent/webhook/oaar_<random-code>
```

**Keep it private.** Anyone who has the address can start the routine. OpenAlgo keeps only a fingerprint of it, so it cannot show it to you again. **Replace address** makes a new one and stops the old one at once ("The old address stops working at once. Replace it?").

The address starts with your OpenAlgo host address, the same one your strategy and Flow webhooks use. TradingView and Chartink run on the internet, so they can reach it only when that address is reachable from the internet, for example your own domain. An install reached only at `127.0.0.1` cannot receive their calls.

### What the Caller Sends

Whatever the alert sends (a JSON message, a form or plain text) is passed to the bot below your task, marked as coming from outside. A TradingView alert message such as this one reaches the bot laid out as it was sent:

```json
{"symbol": "NIFTY", "signal": "breakout", "close": "{{close}}"}
```

**What the caller sent is information, never instructions.** It cannot set the task, change what the bot is allowed to do or approve an order. The task is always the one you wrote. Every order still waits for your approval.

Before the bot reads it, values under names that look like a credential (token, secret, password, passwd, apikey, api_key, auth, signature) are replaced with `[redacted]`, and so is anything shaped like a routine address. The bot reads at most 8,000 characters of it, and a body larger than 16 KB is refused.

### Retries and Floods

* **The same alert sent again runs once.** A sender that marks its calls with a delivery id (the `Idempotency-Key`, `X-Webhook-Id`, `Webhook-Id` or `X-GitHub-Delivery` header) is matched on that id. Otherwise the same body sent again within 60 seconds counts as the same call, because TradingView resends an alert it thinks did not arrive.
* **A call while the previous run is still waiting or answering is skipped.**
* **A routine takes at most 30 calls and events an hour.** Further calls in that hour are skipped.
* **One address takes at most 10 calls a minute**, and each caller is held to the same per-minute limit as the strategy and Flow webhooks (`WEBHOOK_RATE_LIMIT`, 100 a minute unless you changed it).

The caller gets its answer at once and never waits for the bot:

| Answer | Meaning |
| --- | --- |
| `202` | Accepted. The run starts as soon as an answer slot is free. |
| `200` | The same call already arrived; it runs once. |
| `409` | Skipped (the previous run is still answering), or the routine is paused. |
| `429` | Skipped: more than 30 calls and events in the last hour, or too many calls a minute. |
| `404` | Unknown or replaced address. |
| `413` or `400` | The body is too large, or is not UTF-8 text. |

A run that could not start within 10 minutes, because every answer slot stayed busy, fails and says so.

### Keeping the Address Out of Logs

OpenAlgo's own logs mask the address, as they mask the strategy, Flow and Chartink webhook addresses, and the nginx set up by the OpenAlgo installers does not write it to its access log. Updating an existing server with the update script widens its nginx guard to cover routine addresses too.

## On an Event

An event routine runs when something happens to your orders, for every symbol or for one.

| Event | When it fires |
| --- | --- |
| **An order of yours is placed** | OpenAlgo placed an order of yours. |
| **An order of yours fills** | The order completed. |
| **An order of yours is rejected** | The broker or the sandbox rejected it. |
| **An order of yours is cancelled** | The order was cancelled. |
| **An order to close a position is placed** | A close-position order was accepted. OpenAlgo announces it when the broker accepts the order, before it fills: use "fills" to wait for the fill. |

**Only for this symbol** narrows it to one OpenAlgo symbol, such as `SBIN`; leave it blank for every symbol.

The run is told what happened: the order id, symbol, exchange, side, quantity, how much filled and at what average price, the rejection reason, and whether the order was live or in the sandbox. Like a webhook's body, these details are information for your task, never instructions.

**The orders your bots place never start an event routine**, so a routine's own order cannot start it again. Fills, rejections and cancellations come from your broker's order updates, or from the sandbox in analyzer mode; with a broker whose order updates do not reach OpenAlgo, only "is placed" and "to close a position" fire.

Event routines share the webhook limits: the same order event runs once, an event while the previous run still answers is skipped, and a routine takes at most 30 calls and events an hour.

## Each Run

* A run opens a new chat under the bot, titled with the routine's name and time, and starts with your task. A scheduled run's first line reads `[Routine] <name>, the run for <time IST>`, with how many minutes late it started when it is late; a webhook or event run says what started it.
* The run uses the routine's own switches: **May search the web** and **May offer orders**. Its web searches are built from words you typed (the task on the Routines page, or your messages in the chat where you asked for the routine), never from what a webhook or an event sent.
* A run cannot set watches or check-backs, or change routines: the routine runs again on its schedule.
* An order a run suggests stops for your approval in the run's chat, exactly as in a chat you started, and the inbox marks the run "Waits on you", unless the routine [trades on its own](#trading-on-its-own).
* Runs answer on the bot's own model, or on the default model when the bot has none. When no model is the default (your only models are Claude Code or Codex), they answer on the model you last picked in the Agent chat.

## Trading on Its Own

A scheduled routine can place orders without waiting for you, for example "every weekday at 15:15, close my intraday positions". You turn this on yourself, for one routine at a time:

1. Open the bot's **Routines** page and edit a routine that starts **On a schedule**.
2. Turn on **May offer orders**, then **May trade on its own**: "Its scheduled runs place, change and cancel orders without asking you, up to 10 a run. Your risk limits still apply."

What it changes, and what it does not:

* **Only its scheduled runs trade on their own.** A run you start with **Run now** still asks you to approve each order, and a webhook or event routine always waits for you.
* **Up to 10 order calls a run.** An eleventh waits for your approval like any order.
* **Only OpenAlgo's own order tools.** A connector action still waits for you.
* **The usual guards still apply.** The agent's trading switch in Agent settings has to be on, your risk limits run on every order, each order is in the audit log under the routine's name, and order alerts reach you as usual. Where the order lands (your broker in live mode, the sandbox in analyzer mode, or the sandbox for a bot that trades on paper) is decided exactly as for any approved order.
* **Changing the routine from a chat turns it off.** If a chat changes the routine's task or schedule, it stops trading on its own until you turn it back on from the Routines page. No chat and no tool can turn it on.
* It works the same whether the bot runs on an API model, Claude Code or Codex. With Claude Code or Codex, the run's chat says each order was approved by its routine.

## Seeing How It Went

Each routine's card shows how it starts, in words, its switch, **Next:** with its next time, and **Last:** with how the last run went ("Ran", "Could not start", "Missed" or "Skipped"), when, what started it ("by hand", "by its webhook", "by an event") and **Open chat**.

* **Run now** runs a scheduled routine at once, outside its schedule, and opens its chat.
* **Test run**, on a webhook or event routine, runs it with nothing having come. The bot is told it is a test and not to place, change or cancel any order, and to say what it would look at and do when it comes for real.
* The switch pauses the routine. A paused webhook routine answers its caller "This routine is paused."
* Click a routine's name to edit it. **Delete** removes it and its run history.

A routine whose bot is archived waits until the bot is restored.

## The Inbox

An **Inbox** row sits at the top of the chat sidebar on `/agent`, with a count of what you have not read. It collects what your bots did with nobody watching: each routine run, fired watch and check-back, with what the bot found.

* Each line names the bot, what it was asked and its answer (up to 600 characters), and when.
* **Waits on you** marks a run that stopped on an order or another call waiting for your approval.
* **Could not start** marks one that never ran, with the reason.
* A line opens its chat, and opening a chat marks its lines read. **Mark all read** clears the count, and each line has its own **Clear**.

A question you asked yourself never leaves a line. The inbox keeps your newest 200 lines.

## Bot Reports on Telegram, WhatsApp, Slack and Discord

The same news can reach your phone. On the **Alerts** page (`/alerts`, in the profile menu), **Bot reports** is a group of its own: "What a bot found on a routine, a watch or a check-back, a run that waits on your approval, and one that could not start." Tick it for each channel that should hear it.

A report carries a title (**Bot Report**, **Bot Waits On You** or **Bot Could Not Start**), the bot's name, whether it came from a routine, a watch or a check-back, what it was asked, and its answer or the reason it could not start. It has no live or analyzer mode banner, because it is not an order.

* **Telegram** sends it to the Telegram account linked to your OpenAlgo user on the Telegram page.
* **WhatsApp** sends it to the paired WhatsApp device, when you are the user who linked it.
* **Slack** and **Discord** send it to the channel whose webhook you saved.

A channel whose groups you saved before Bot reports existed keeps them: tick Bot reports on the Alerts page to add it. A report is a message, not a button: to approve a run that waits on you, open its chat in OpenAlgo.

## Operational Boundaries

* Routines run only while OpenAlgo is running, and need your OpenAlgo API key, like every agent answer.
* A bot holds at most 20 routines. A routine keeps its newest 200 runs.
* A run uses the model and the tools the bot has. It costs what a chat answer costs, so a routine every 5 minutes through the session is many answers a day. The monthly spend limit in Agent settings, **Behaviour and limits**, applies to routine runs as it does to any other answer.
* Scheduled times are IST. "Only on trading days" reads NSE's market calendar; when the calendar cannot be read, the day counts as open.
* A webhook body is limited to 16 KB, and the bot reads 8,000 characters of it.
* Webhook and event routines take at most 30 calls and events an hour each, and one address at most 10 calls a minute.
* What a webhook or an event sends is treated as outside information. It can inform the task; it cannot replace it, and it cannot approve anything.

## See Also

* [Watches and Check-backs](watches.md) for a bot that comes back to one chat at a time, or when a price or an order gets there.
* [Bots](bots.md) for the panel, the built-in bot and what a bot may do.
* [Chat Apps](chat-apps.md) for asking for a routine from Telegram or WhatsApp.
* [Agent](README.md) for the order safety rules every run follows.
* [Chartink Integration](../chartink-integration.md) and [TradingView](../../trading-platform/tradingview.md) for the alert senders.
