# Routines and Automations

A routine is a task a bot does without you asking each time: "every weekday at 9:20, check my positions", "every 15 minutes in market hours, look at NIFTY and tell me of a breakout", "when my TradingView alert fires, look at the chart and tell me what you see", "whenever an order of mine is rejected, tell me why". Each run opens a new chat of the bot's, starting with the task, so you read the answers when you like. What a run found also lands in your [Inbox](#the-inbox), and can be sent to Telegram, WhatsApp, Slack or Discord as a [bot report](#bot-reports-on-telegram-whatsapp-slack-and-discord).

You see and steer every routine of a bot on its **Automations** page. The page calls each one an automation; it is the same thing as a routine.

A routine offers orders only if you switch that on, and every order it suggests waits for your approval like any other, unless you let a scheduled routine [trade on its own](#trading-on-its-own).

A routine starts in one of three ways:

| Starts | When it runs |
| --- | --- |
| **On a schedule** | Every few minutes between two times, daily, weekly, monthly, yearly or once, or any schedule you type in words or as a cron line. All times are IST. |
| **From a webhook** | When TradingView, Chartink or any app that sends webhooks calls its address. |
| **On an event** | When something happens to your orders in OpenAlgo. |

For a bot that comes back once to a single chat ("check NIFTY at 2:30") or waits for a price or an order, see [Watches and Check-backs](watches.md).

## The Automations Page

Two ways open it:

* **Automations** in the chat sidebar on `/agent`, just under the Inbox row. It opens the page for the bot whose chat you are in.
* The **Automations** row in a bot's panel. Open the panel (the bot's name in the chat header), and on the **Details** tab, under **What it keeps**, the row reads "Tasks it does on a schedule or when called" with how many are on, such as "2 on", or "None". The panel no longer holds a list of its own: the row opens this page.

The page shows one bot at a time. The picker at the top left switches to another bot (the built-in bot comes first; an archived bot is not offered). Beside it, **List** and **Calendar** switch the view, and **New automation** opens the editor. **Back to chat** returns to `/agent`.

<figure><img src="../../.gitbook/assets/openalgo-ui-agent-automations.png" alt="Automations page: a limit warning above the list of automations, and the card of one that reached its daily limit of AI runs"><figcaption></figcaption></figure>

### The List

Each row shows the automation's name, its rule in words ("Weekdays at 09:20 IST, on trading days"), a short status line with its next run, and a switch. Under the list, a line reminds you that you can also ask the bot in a chat.

Every automation is in one of five states:

| State | What it means |
| --- | --- |
| **On** | It runs at its times, or when it is called. The status line shows the next run, how many runs a repeat has left, and whether it reached its AI-run limit today. |
| **Paused** | Switched off. It runs nothing until you turn it on. |
| **Waiting to start** | A one-time automation whose time has come, but whose run has not started yet, for example because every answer slot was busy. It keeps trying until 12 hours after its time, then is recorded as missed. Pause it to stop it. |
| **Needs you** | Its runs could not start three times in a row, so it now waits longer between tries. Run it now to try again. |
| **Done** | A one-time automation after its time. It has no switch. Edit it and pick a new time, and it turns on again. |

The list puts the ones that need you first, then waiting, on, paused and done; within each, the soonest next run comes first.

The switch turns an automation on or off at once. If OpenAlgo refuses, the reason shows beside the switch. While a change is on its way the switch holds what you asked and cannot be pressed again, so a double click sends one change.

### Limit Warnings

A yellow warning above the list names an automation that is on and held back by its [daily limit on AI runs](#the-daily-limit-on-ai-runs):

* one whose schedule comes due more often in a day than its limit, such as "Read the tape comes due up to 376 times a day, more than its limit of 24 AI runs a day, so runs past the limit are skipped.";
* one that reached its limit today, such as "Opening check reached its limit of 24 AI runs today, so its other runs today are skipped. It runs again tomorrow."

Each warning has **Edit**, which opens the editor so you can choose fewer runs or type a higher limit yourself. Nothing raises the limit in one click: the limit is your safeguard.

### An Automation's Card

Click a row to open its card. On a wide screen it sits beside the list; on a phone it opens as a full-height sheet. The card shows:

* **The state** (On, Paused, Waiting to start, Needs you or Done), with the reason when it needs you.
* **Next runs**: the next three runs as the clock will start them. Runs past today's AI-run limit are left out, and a repeat never shows more runs than it has left. A paused automation shows **Next runs if turned on**. A webhook or event automation says what starts it instead, such as "It runs each time an order of yours fills."
* **AI runs**: today's use against the limit, such as "1 of 24 AI runs today", and "Run now is not counted." Once it reaches the limit, a red line says "It reached its limit today, so its other runs today are skipped. It runs again tomorrow."
* **Settings**: "Searches the web" or "No web search", "May offer orders" or "Offers no orders", and "Trades on its own" when that is on.
* **Its address**, for a webhook automation (see [From a Webhook](#from-a-webhook)).
* **Each run is asked**: the instructions.
* **Recent runs**: the last ten, each with how it went and when, such as "Ran, Thu 10 Dec 2026, 09:20", "Skipped 12 times in a row", "Could not start" with the reason, or "Missed", and **Open chat** for a run that opened one. A run you started reads ", by hand"; one a call or an event started reads ", by its webhook" or ", by an event".

Its buttons:

* **Run now** runs a scheduled automation at once, outside its schedule. It is not counted against the daily limit and is never held back by it. It is refused while the previous run is still answering: "The run before is still answering: wait for it to finish, then run it again."
* **Test run**, on a webhook or event automation, runs it with nothing having come. The bot is told it is a test and not to place, change or cancel any order, and to say what it would look at and do when it comes for real.
* **Pause** or **Resume**. A paused webhook automation answers its caller "This routine is paused."
* **Edit** opens the editor.
* **Undo** puts back your last change (see [Undo](#undo)).
* **Delete** asks first: "It stops running, and its run history goes with it. The chats its runs opened stay."

### Undo

**Undo** puts an automation back as it was before your last change on the Automations page: its name, instructions, schedule, trading days, repeat count, AI-run limit, settings and switch. Hover over it to see what it would put back, such as "Puts back its switch as it was before your last change here."

* **Once, for the last change.** Only the last change made on this page can be undone, and only once.
* **It never gives back runs already made.** A repeat keeps the runs it used, and today's AI runs still count.
* **It never runs a time already passed.** Undoing a pause or a move counts from the moment you press Undo, like any other change (see [Missed, Late and Skipped Runs](#missed-late-and-skipped-runs)).
* **Saving without changing anything** keeps what Undo can put back.

It is greyed out, with "Nothing to undo: its last change was not made on this page.", when there is nothing to undo, including after a change made in a chat or a new webhook address. It refuses, says why and changes nothing when:

* the automation used its last run after your change: "It used its last run after that change, so the change cannot be undone: edit it instead.";
* it is a one-time automation whose earlier time has passed: "Its earlier time has passed, so it cannot be put back: edit it to pick a new time."

### The Calendar

**Calendar** shows the week's runs, Monday to Sunday, in IST, with today's column shaded and a line at the current time.

<figure><img src="../../.gitbook/assets/openalgo-ui-agent-automations-calendar.png" alt="Automations calendar: a week with a busy day drawn as one band of runs and the runs past the daily limit drawn as a muted band labelled skipped"><figcaption></figcaption></figure>

* **Each run is a mark at its time.** A day on which an automation runs many times (every minute in market hours, say) is drawn as one band from its first to its last run, with its count, such as "24 runs, 09:15 to 09:38".
* **Runs past the daily AI-run limit are drawn as a muted, dashed band labelled skipped**, such as "352 skipped, 09:39 to 15:30". An automation that reached its limit today shows the rest of today as skipped rather than as runs to come.
* **It shows what is still to come**, from now on, for automations that are on. Runs already made today are in each card's Recent runs.
* **Previous week**, **This week** and **Next week** move through the weeks, from this week up to a year ahead.
* Click a mark to open its card.
* Webhook and event automations run when called, so they are not on it.

On a phone the calendar shows one day at a time, with a Monday to Sunday day picker above it.

## Making a Routine

### By Asking

In a chat with the bot, say what you want and when:

```
every weekday at 9:20, check my positions and tell me which are down more than 2%
```

```
every 15 minutes from 9:30 to 15:15 on trading days, look at NIFTY and BANKNIFTY and tell me of a break of the opening range
```

```
on the last day of every month at 16:00, review my holdings and list what to rebalance
```

```
whenever an order of mine is rejected, tell me why
```

The bot makes the routine and tells you its number, its rule in words and its next three times. When the schedule comes due more often in a day than its daily limit on AI runs, the reply says so and that the rest of each day's runs are skipped. Ask for another limit in the same message ("allow 30 AI runs a day") if you need one. The bot can also list, change, pause, resume and delete its routines when you ask.

A routine made this way may search the web if the chat could, and never offers orders: switch that on in the editor on the Automations page if you want it.

A bot changes its routines only when you ask in a chat. A routine's own run cannot make or change routines. A webhook routine is never made in a chat, because its address is a secret: make it on the Automations page.

### On the Automations Page

Press **New automation**. The editor reminds you that each run is a turn of the bot in a new chat of its own, and that times are IST.

<figure><img src="../../.gitbook/assets/openalgo-ui-agent-automations-editor.png" alt="New automation editor: a monthly schedule on the last day, with the preview showing the rule and the next three runs"><figcaption></figcaption></figure>

* **Name**: a short name, such as "Morning positions". Up to 80 characters.
* **What to do each run**: the task, in your words. Up to 2,000 characters.
* **Started by**: **Schedule**, **Webhook** or **Event**. This cannot be changed after the automation is added.
* For a schedule, **Repeats**: one of the presets or **Custom** (see [Schedules](#schedules)), then **Only on trading days** and **Stop after this many runs** for any schedule that repeats.
* For an event, **When** and **Only for this symbol** (see [On an Event](#on-an-event)).
* **AI runs a day, at most**: 24 unless you change it, from 1 to 1,440. "Run now is not counted."
* **May search the web**: on by default.
* **May offer orders**: off by default. "Every order still waits for you to approve it."
* **May trade on its own** (a scheduled automation that may offer orders): off by default. See [Trading on Its Own](#trading-on-its-own).

Press **Add automation**. A new automation starts as Weekly at 09:20 on Monday to Friday, on trading days only; change any of it. Each bot can hold up to 20 automations, and the built-in bot has them too.

**Edit** on a card opens the same editor, with **Save**. Saving sends only what you changed, so renaming an automation or rewriting its instructions keeps its schedule exactly as it was.

## Schedules

All times are IST, to the minute. The clock looks every 15 seconds, so an automation every minute starts within 15 seconds of its minute. Anything faster belongs in [Flow](../flow-visual-strategy-builder.md) or a [Python strategy](../python-strategy-hosting.md).

### The Presets

| Repeats | What you set | Example, as the editor reads it back |
| --- | --- | --- |
| **Every N minutes** | Every 1 to 720 minutes, **From** one time **To** another (both included), on the days you pick. | Every 15 minutes from 09:15 to 15:30 IST, on trading days |
| **Daily** | A time, every day. | Every day at 07:00 IST |
| **Weekly** | A time, on the days you pick. | Weekdays at 09:20 IST, on trading days |
| **Monthly** | A day of the month (1 to 31, or **Last day**) and a time. | Monthly on the last day at 16:00 IST |
| **Yearly** | A month, a day and a time. | Yearly on 15 Mar at 15:30 IST |
| **One time** | A date and a time ahead. | Once, at 09:15 IST on Tue 15 Dec 2026 |
| **Custom** | Any schedule in words or as a cron line (below). | |

A monthly day that some months lack (29, 30 or 31) skips those months: "Months without day 31 are skipped. Choose Last day for the end of every month." **Last day** runs on the 28th, 29th, 30th or 31st, whichever ends the month.

A one-time automation turns itself off once its time is taken, and then reads **Done**.

### Custom: in Words or Cron

**Custom** takes the schedule as you would say it. The same words work when you ask the bot in a chat.

| You type | It reads | Comes due in a day |
| --- | --- | --- |
| `every 15m from 9:15 to 15:30 on trading days` | Every 15 minutes from 09:15 to 15:30 IST, on trading days | up to 26 times |
| `every minute from 9:15 to 15:30 on trading days` | Every minute from 09:15 to 15:30 IST, on trading days | up to 376 times |
| `every 30m from 9:15 to 15:15` | Every 30 minutes from 09:15 to 15:15 IST, every day | up to 13 times |
| `every 2h` | Every 2 hours, all day, every day | up to 12 times |
| `weekdays at 9:15` | Weekdays at 09:15 IST | once |
| `every monday 9am` | Mon at 09:00 IST | once |
| `monday, wednesday at 9am` | Mon, Wed at 09:00 IST | once |
| `daily at 7am` | Every day at 07:00 IST | once |
| `weekdays at 9:20, 5 times` | Weekdays at 09:20 IST, stops after 5 runs | once |
| `in 30m` | Once, at the time 30 minutes from now, rounded up to the minute | runs once |
| `tomorrow at 9:15` | Once, at 09:15 IST on tomorrow's date | runs once |
| `2026-12-15 09:15` | Once, at 09:15 IST on Tue 15 Dec 2026 | runs once |
| `0 8 * * MON-FRI` | Weekdays at 08:00 IST | once |
| `45 15 * * 4 on trading days` | Thu at 15:45 IST, on trading days | once |
| `0 9 L * *` | Monthly on the last day at 09:00 IST | once |
| `0 9 1,L * *` | Monthly on day 1 and the last day at 09:00 IST | once |
| `0 16 L * * on trading days` | Monthly on the last day at 16:00 IST, skipped when the market is closed that day | once |
| `30 15 15 3 *` | Yearly on 15 Mar at 15:30 IST | once |

* **A step with no window runs all day, every day.** `every 15m` comes due 96 times a day from midnight, so with the default limit of 24 its runs are used up by 05:45. Give it a window: `every 15m from 9:15 to 15:30`. The window needs "from" (or "between") and "to".
* **"on trading days"** at the end skips the days NSE is closed. It works for every schedule that repeats, cron lines included.
* **"5 times"** at the end stops a repeating schedule after five runs.
* An ISO time such as `2026-12-15T09:15:00+05:30` works too; a time with no zone is read as IST.

**Cron lines** have five fields, `minute hour day-of-month month weekday`, read in IST:

* names such as `MON-FRI` and `JAN` work, and `0` and `7` are both Sunday;
* `L` in the day of the month is its last day, so `0 9 L * *` runs at month end;
* when both the day of the month and the weekday are set, either one is enough, as in a standard crontab;
* a step such as `*/15 9-15 * * MON-FRI` runs through the whole of each hour, so it ends at 15:45, after the close. For market hours, the words form `every 15m from 9:15 to 15:30` is the better fit;
* `W`, `#`, macros such as `@daily` and seconds are refused, and so is a line that never comes due, such as 30 February. `0 9 29 2 *` is kept: it next runs on 29 Feb 2028.

### Only on Trading Days

In the editor, **Only on trading days** is on by default for every schedule that repeats (it is not offered for One time). When you ask a bot, add "on trading days" to get the same. It reads NSE's market calendar and skips the days NSE is closed: weekends and market holidays. A special session on a weekend counts as open. When the calendar cannot be read, the day counts as open.

A date that falls on a closed day is skipped, not moved. "Monthly on the last day at 16:00 IST" with trading days only reads "skipped when the market is closed that day": if the month ends on a Sunday, that month has no run. The editor's hint says the same: "Skips the days NSE is closed. A monthly or yearly date that falls on one is skipped, not moved."

In Custom, the switch and the words "on trading days" do the same thing; either one is enough.

### Stop After a Number of Runs

**Stop after this many runs** (0 to 1,000; "Leave it at 0 to keep it running.") counts down as each scheduled run starts. The last run turns the automation off, and turning it on again starts the count again. Run now does not count towards it.

### The Preview

As you type, the editor shows what it will save:

* the rule in words;
* **Next runs**: the next three times;
* how often it comes due on a day it runs: "Comes due once a day.", "Comes due up to 26 times a day." or "Runs once.";
* a warning when that is more than the automation's AI-run limit: "It comes due up to 376 times a day, more than its limit of 24 AI runs a day, so runs past the limit are skipped. Choose fewer runs, or a higher limit below."

A schedule it cannot read is refused in red, with what it reads: "That is not a schedule OpenAlgo reads: try 'every 15m', 'every minute from 9:15 to 15:30 on trading days', 'weekdays at 9:15', 'every monday 9am', 'in 30m', '2026-12-15 09:15' or a cron line such as '0 8 * * MON-FRI', all in IST." A one-time schedule in the past is refused with "That time has passed: choose one ahead."

## The Daily Limit on AI Runs

Each run asks the bot's model, and costs what a chat answer costs. So that a schedule every minute cannot run the model all day by mistake, each automation starts at most a set number of AI runs in an IST day: **24** unless you set another, from 1 to 1,440, in the editor (**AI runs a day, at most**) or by asking the bot.

* **What counts:** its scheduled runs, its webhook calls and its events. **Run now** and **Test run** are never counted and never held back.
* **The day** runs from midnight to midnight IST. A webhook call taken in just before midnight that starts just after counts once, on the new day.
* **Past the limit,** the day's remaining runs are skipped with the reason "Skipped: it reached its limit of 24 AI runs for today." A webhook past the limit answers `429`.
* **You are told once a day.** The first skipped run of the day leaves one line in your [Inbox](#the-inbox), sent to your alert channels as a [bot report](#bot-reports-on-telegram-whatsapp-slack-and-discord): "It reached its limit of 24 AI runs for today, so its other runs today are skipped and it runs again tomorrow. Raise the limit on its Automations page if it needs more."
* **When the day's runs cannot be counted,** nothing starts on that tick, and a webhook call or event is skipped ("Skipped: its runs today could not be counted against its daily limit.").

The limit skips the **last** runs of the day, not the first. Count before you save: every 15 minutes from 09:15 to 15:30 comes due 26 times, so with the default limit the 15:15 and 15:30 runs are skipped. Either raise the limit to 26, or choose `every 15m from 9:30 to 15:15`, which comes due exactly 24 times. The preview and the limit warnings show the count for you.

The monthly spend limit in Agent settings, **Behaviour and limits**, still applies to routine runs as it does to any other answer.

## Missed, Late and Skipped Runs

**A routine runs while you are away**, as long as OpenAlgo is running. What happens when a time cannot run as planned:

* **OpenAlgo was stopped.** When it starts again, a routine that came due while it was stopped runs once, late, for the newest time it missed, not once for every time. A routine every minute that missed an hour runs once, not sixty times. A time more than 12 hours late is not run and is recorded as missed: "Missed: OpenAlgo was not running at 09:20 IST on Thu 10 Dec."
* **A late run says so.** A scheduled run's first line reads `[Routine] <name>, the run for 09:20 IST on Thu 10 Dec`, and adds "(started 7 minutes after its time)" when it started more than 2 minutes late.
* **Turning a routine on or moving it never runs a time already passed.** Resume, the switch, Edit, Undo, a change made in a chat and restoring an archived bot all count from the moment you make them. Resuming at 13:00 a routine paused before its 09:20 runs next tomorrow at 09:20, not at once. Editing a 15:00 routine at 11:00 to run at 10:00 also waits for tomorrow's 10:00. This matters most for one that trades on its own. A time missed while OpenAlgo was stopped still runs once, late, as above.
* **The previous run is still answering.** A time that comes while the previous run is still starting or answering is skipped, so two runs of a routine never overlap. Skips for the same reason one after another share one line in Recent runs ("Skipped 12 times in a row"), so a routine every minute does not flood its history.
* **Past the daily limit.** Skipped, as above.
* **Every answer slot is busy.** The run waits and is tried again on the next tick. A one-time routine shows **Waiting to start** meanwhile and keeps trying until 12 hours after its time. A webhook or event run that could not start within 10 minutes fails and says so.
* **It cannot start.** If a routine's runs fail to start three times in a row, the next try waits an hour, and after that four hours. The routine reads **Needs you**: "It could not start 3 times in a row, so it now waits longer between tries. Run it now to try again."
* **Its bot is archived.** The routine waits. Restoring the bot runs none of the times that passed meanwhile.

## From a Webhook

A webhook routine runs when its address is called. Paste the address into a TradingView alert, a Chartink scan, or anything else that can send a webhook, and your bot looks at what happened the moment the alert fires.

1. On the Automations page, press **New automation** and choose **Webhook** under **Started by**. Write the task as usual: what the bot should do when the alert arrives. "Whatever the caller sends reaches the bot as information only: the instructions above are always yours."
2. Press **Add automation**. Its card shows the address under **Its address**, with "Copy this address now: it is shown only this once." Press **Copy address**, then **Done**.
3. Paste it as the webhook URL in TradingView, Chartink or your app.

The address looks like this, with your own OpenAlgo address in front and a long random code at the end:

```
https://<your-openalgo-domain>/agent/webhook/oaar_<random-code>
```

**Keep it private.** Anyone who has the address can start the routine. OpenAlgo keeps only a fingerprint of it, so it cannot show it to you again. **Replace address** makes a new one, after asking: "Replace its address? The old address stops working at once. Paste the new one into every app that calls it."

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
* **A routine takes at most 30 calls and events an hour**, and no more than its [daily limit on AI runs](#the-daily-limit-on-ai-runs). Further calls are skipped.
* **One address takes at most 10 calls a minute**, and each caller is held to the same per-minute limit as the strategy and Flow webhooks (`WEBHOOK_RATE_LIMIT`, 100 a minute unless you changed it).

The caller gets its answer at once and never waits for the bot:

| Answer | Meaning |
| --- | --- |
| `202` | Accepted. The run starts as soon as an answer slot is free. |
| `200` | The same call already arrived; it runs once. |
| `409` | Skipped (the previous run is still answering), or the routine is paused. |
| `429` | Skipped: more than 30 calls and events in the last hour, past the routine's daily limit on AI runs, or too many calls a minute. |
| `404` | Unknown or replaced address. |
| `413` or `400` | The body is too large, or is not UTF-8 text. |

A run that could not start within 10 minutes, because every answer slot stayed busy, fails and says so.

### Keeping the Address Out of Logs

OpenAlgo's own logs mask the address, as they mask the strategy, Flow and Chartink webhook addresses, and the nginx set up by the OpenAlgo installers does not write it to its access log. Updating an existing server with the update script widens its nginx guard to cover routine addresses too.

## On an Event

An event routine runs when something happens to your orders, for every symbol or for one. In the editor, choose **Event** under **Started by**, then **When**:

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

Event routines share the webhook limits: the same order event runs once, an event while the previous run still answers is skipped, and a routine takes at most 30 calls and events an hour and no more than its daily limit on AI runs.

## Each Run

* A run opens a new chat under the bot, titled with the routine's name and time, and starts with your task. A scheduled run's first line reads `[Routine] <name>, the run for <time IST>`, with how many minutes late it started when it is late; a webhook or event run says what started it.
* The run uses the routine's own switches: **May search the web** and **May offer orders**. Its web searches are built from words you typed (the instructions on the Automations page, or your messages in the chat where you asked for the routine), never from what a webhook or an event sent.
* A run cannot set watches or check-backs, or change routines: the routine runs again on its own schedule or trigger.
* An order a run suggests stops for your approval in the run's chat, exactly as in a chat you started, and the inbox marks the run "Waits on you", unless the routine [trades on its own](#trading-on-its-own).
* Runs answer on the bot's own model, or on the default model when the bot has none. When no model is the default (your only models are Claude Code or Codex), they answer on the model you last picked in the Agent chat.

## Trading on Its Own

A scheduled routine can place orders without waiting for you, for example "every weekday at 15:15, close my intraday positions". You turn this on yourself, for one routine at a time:

1. On the bot's **Automations** page, open a scheduled automation's card and press **Edit**.
2. Turn on **May offer orders**, then **May trade on its own**: "Its scheduled runs place, change and cancel orders without asking you, up to 10 a run. Your risk limits still apply."

What it changes, and what it does not:

* **Only its scheduled runs trade on their own.** A run you start with **Run now** still asks you to approve each order ("Run now still asks you to approve each one."), and a webhook or event routine always waits for you.
* **Up to 10 order calls a run.** An eleventh waits for your approval like any order.
* **Only OpenAlgo's own order tools.** A connector action still waits for you.
* **The usual guards still apply.** The agent's trading switch in Agent settings has to be on, your risk limits run on every order, each order is in the audit log under the routine's name, and order alerts reach you as usual. Where the order lands (your broker in live mode, the sandbox in analyzer mode, or the sandbox for a bot that trades on paper) is decided exactly as for any approved order.
* **It never fires late after a change.** Resuming it, editing its time, undoing a change or restoring its bot never runs a time that already passed.
* **Changing the routine from a chat turns it off.** If a chat changes the routine's task or schedule, it stops trading on its own until you turn it back on from the Automations page. No chat and no tool can turn it on.
* It works the same whether the bot runs on an API model, Claude Code or Codex. With Claude Code or Codex, the run's chat says each order was approved by its routine.

## The Inbox

An **Inbox** row sits at the top of the chat sidebar on `/agent`, with a count of what you have not read. It collects what your bots did with nobody watching: each routine run, fired watch and check-back, with what the bot found.

* Each line names the bot, what it was asked and its answer (up to 600 characters), and when.
* **Waits on you** marks a run that stopped on an order or another call waiting for your approval.
* **Could not start** marks one that never ran, with the reason. The day's notice that a routine reached its daily limit on AI runs is one of these.
* A line opens its chat, and opening a chat marks its lines read. **Mark all read** clears the count, and each line has its own **Clear**.

A question you asked yourself never leaves a line. An engine that OpenAlgo safety-tested by itself after an update and that did not pass also leaves a line here, from "Engine safety test" (see [Engines and Their Safety Test](configuration.md#engines-and-their-safety-test)). The inbox keeps your newest 200 lines.

## Bot Reports on Telegram, WhatsApp, Slack and Discord

The same news can reach your phone. On the **Alerts** page (`/alerts`, in the profile menu), **Bot reports** is a group of its own: "What a bot found on a routine, a watch or a check-back, a run that waits on your approval, and one that could not start." Tick it for each channel that should hear it.

A report carries a title (**Bot Report**, **Bot Waits On You** or **Bot Could Not Start**), the bot's name, whether it came from a routine, a watch or a check-back, what it was asked, and its answer or the reason it could not start. A routine that reached its daily limit on AI runs sends one **Bot Could Not Start** report that day. A report has no live or analyzer mode banner, because it is not an order. An engine's safety-test line arrives as **Engine Safety Test**, from the engine safety test rather than a bot.

* **Telegram** sends it to the Telegram account linked to your OpenAlgo user on the Telegram page.
* **WhatsApp** sends it to the paired WhatsApp device, when you are the user who linked it.
* **Slack** and **Discord** send it to the channel whose webhook you saved.

A channel whose groups you saved before Bot reports existed keeps them: tick Bot reports on the Alerts page to add it. A report is a message, not a button: to approve a run that waits on you, open its chat in OpenAlgo.

## Operational Boundaries

* Routines run only while OpenAlgo is running, and need your OpenAlgo API key, like every agent answer.
* A bot holds at most 20 routines. A routine keeps its newest 200 runs; its card shows the last ten.
* A name is up to 80 characters, the instructions up to 2,000, and a schedule in words up to 200.
* A repeating schedule runs every 1 to 720 minutes, and can stop after up to 1,000 runs.
* Each routine starts at most its daily limit of AI runs: 24 unless you set another, from 1 to 1,440. A run costs what a chat answer costs, and the monthly spend limit in Agent settings applies to routine runs as it does to any other answer.
* Scheduled times are IST. "Only on trading days" reads NSE's market calendar; when the calendar cannot be read, the day counts as open.
* A time more than 12 hours late is recorded as missed, not run.
* A webhook body is limited to 16 KB, and the bot reads 8,000 characters of it.
* Webhook and event routines take at most 30 calls and events an hour each, and one address at most 10 calls a minute.
* What a webhook or an event sends is treated as outside information. It can inform the task; it cannot replace it, and it cannot approve anything.

## See Also

* [Watches and Check-backs](watches.md) for a bot that comes back to one chat at a time, or when a price or an order gets there.
* [Bots](bots.md) for the panel, the built-in bot and what a bot may do.
* [Chat Apps](chat-apps.md) for asking for a routine from Telegram or WhatsApp.
* [Agent](README.md) for the order safety rules every run follows.
* [Chartink Integration](../chartink-integration.md) and [TradingView](../../trading-platform/tradingview.md) for the alert senders.
