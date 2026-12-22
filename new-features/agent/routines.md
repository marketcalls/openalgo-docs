# Routines and Automations

A routine is a task a bot does without you asking each time: "every weekday at 9:20, check my positions", "every 15 minutes in market hours, look at NIFTY and tell me of a breakout", "when my TradingView alert fires, look at the chart and tell me what you see", "whenever an order of mine is rejected, tell me why". Each run works in a chat of its own, and what it found is [reported once into the bot's chat](#where-results-go), so you read your bot's work where you talk to it. Each routine can also send its results to Telegram, WhatsApp, Slack or Discord. Only what waits on you, such as an order to approve or a routine that could not run, goes to your [Inbox](#the-inbox).

You see and steer every routine of a bot on its **Automations** page. The page calls each one an automation; it is the same thing as a routine.

A routine runs one of three things, chosen when you make it (see [Code, AI, or Check then AI](#code-ai-or-check-then-ai)):

| What runs | What it does |
| --- | --- |
| **AI** | The bot does the task each run: judgement, news, web research. |
| **Code** | Your Python runs on its own, with no AI and no AI cost. What it prints is sent to you. |
| **Check then AI** | A free check runs first (your Python, or a watch on a web page), and the bot wakes only when the check finds something. |

A routine offers orders only if you switch that on, and every order it suggests waits for your approval like any other, unless you let a scheduled AI routine [trade on its own](#trading-on-its-own) or let a scheduled Code routine [place orders](#placing-orders-from-code).

A routine starts in one of three ways:

| Starts | When it runs |
| --- | --- |
| **On a schedule** | Every few minutes between two times, daily, weekly, monthly, yearly or once, or any schedule you type in words or as a cron line. All times are IST. |
| **From a webhook** | When TradingView, Chartink or any app that sends webhooks calls its address. |
| **On an event** | When something happens to your orders in OpenAlgo. |

For a bot that comes back once to a single chat ("check NIFTY at 2:30") or waits for a price or an order, see [Watches and Check-backs](watches.md).

## The Automations Page

Two ways open it:

* **Automations** in the chat sidebar on `/agent`, just under the Inbox row. It opens **All bots**: every bot's automations, each bot's under its name and mascot.
* The **Automations** row in a bot's panel. Open the panel (the bot's name in the chat header), and on the **Details** tab, under **What it keeps**, the row reads "Tasks it does on a schedule or when called" with how many are on, such as "2 on", or "None". The panel no longer holds a list of its own: the row opens this page for that bot.

The picker at the top left shows **All bots** or one bot (the built-in bot comes first; an archived bot is not offered). Pick a bot to see only its own automations. A bot with none says which other bots have some, such as "mossbot has 1 automation", and each of those opens that bot's list. Beside the picker, **List** and **Calendar** switch the view, and **New automation** opens the editor; in All bots it first asks "For which bot?". **Back to chat** returns to `/agent`.

<figure><img src="../../.gitbook/assets/openalgo-ui-agent-automations.png" alt="Automations page: a limit warning above the list of automations, and the card of one that reached its daily limit of AI runs"><figcaption></figcaption></figure>

### The List

Each row shows the automation's name, its rule in words ("Weekdays at 09:20 IST, on trading days"), a short status line with its next run, and a switch. A Code or Check then AI automation names its kind first ("Code, weekdays at 09:20 IST, on trading days. Places orders"); an AI one shows the rule alone. While its run waits behind other background runs, the row also reads "Waiting for a free slot (N ahead)" (see [Background Runs Take Turns](#background-runs-take-turns)). Under the list, a line reminds you that you can also ask the bot in a chat.

Each row has a menu (the three dots) with **Run now** (**Test run** for a webhook or event automation), **Pause** or **Resume**, **Edit**, and **Delete**, which asks first.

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

### Automations On, and Pause All

Two switches hold work without changing any automation's own switch:

* **Automations on**, one per bot, sits beside the picker when one bot is shown, and beside each bot's name in **All bots**. Off, none of that bot's routines, check-backs or price watches runs, and each keeps its own switch: "OpenAlgo's automations are off, so none of its routines, check-backs or price watches runs, and each keeps its own switch. Turn on Automations on to run them again." The built-in bot has one too.
* **Pause all**, beside the picker in **All bots**, holds every bot's at once: "Pause all is on, so no routine, check-back or price watch of any bot runs. A routine's times passed while paused are skipped, and a check-back waits. Press Resume all to run them again." It becomes **Resume all** while on. Shown for one bot, the page says "Pause all is on, so no automation runs. Open All bots and press Resume all to run them again."

While either holds a bot:

* **A routine's times that pass are skipped**, and a webhook or an event starts nothing. A webhook or event run still waiting for a slot ends without starting: "Not started: its bot's automations, or Pause all, were switched off before it started. Turn them on in OpenAlgo, Agent, Automations."
* **A check-back that came due** starts once the switches are back on.
* **An order watch still notes its order's end**, and the bot comes back to the chat once the switches are back on.
* **A webhook call** gets `409` with `{"status": "paused"}`, so the sender can tell nothing ran (see [From a Webhook](#from-a-webhook)).

Turning them back on never runs a time already passed, as with any switch (see [Missed, Late and Skipped Runs](#missed-late-and-skipped-runs)).

### Watches and Check-backs

Below the list, **Watches and check-backs** shows the price watches, order watches and check-backs the bot's chats wait on (every bot's in **All bots**, each starting with its bot's name). Each line shows what it watches or when it comes back, its note, **Open chat**, a switch, and **Stop** for a watch or **Cancel** for a check-back.

* **A watch switched off is not checked**: "Paused: not checked. Still ends at" its end time. Turning an order watch back on reads its order once, so an order that ended while the watch was off still brings the bot back.
* **A check-back switched off does not start**: "Paused: does not start, even once due at" its time. It waits until you turn it back on.

See [Watches and Check-backs](watches.md) for what each one does.

### Limit Warnings

A yellow warning above the list names an automation that is on and held back by its [daily limit on AI runs](#the-daily-limit-on-ai-runs):

* one whose schedule comes due more often in a day than its limit, such as "Read the tape comes due up to 376 times a day, more than its limit of 24 AI runs a day, so runs past the limit are skipped.";
* one that reached its limit today, such as "Opening check reached its limit of 24 AI runs today, so its other runs today are skipped. It runs again tomorrow."

Each warning has **Edit**, which opens the editor so you can choose fewer runs or type a higher limit yourself. Nothing raises the limit in one click: the limit is your safeguard.

### An Automation's Card

Click a row to open its card. On a wide screen it sits beside the list; on a phone it opens as a full-height sheet. The card shows:

* **The state** (On, Paused, Waiting to start, Needs you or Done), with the reason when it needs you.
* **Its place in line**, while a run waits: "Waiting for a free slot (N ahead)", or "Waiting for your approval in the Inbox" while its run waits on you (see [Background Runs Take Turns](#background-runs-take-turns)).
* **A send that failed**: "A result could not be sent on (...)", with the reason. The run still counts as done; fix the channel in the alert settings, or choose another in Edit.
* **Next runs**: the next three runs as the clock will start them. Runs past today's AI-run limit are left out, and a repeat never shows more runs than it has left. A paused automation shows **Next runs if turned on**. A webhook or event automation says what starts it instead, such as "It runs each time an order of yours fills."
* **AI runs** (not shown for Code, which uses none): today's use against the limit, such as "1 of 24 AI runs today", and "Run now is not counted." Once it reaches the limit, a red line says "It reached its limit today, so its other runs today are skipped. It runs again tomorrow."
* **Settings**: for AI and Check then AI, "Searches the web" or "No web search", "May offer orders" or "Offers no orders", and "Trades on its own" when that is on. For Code, "Places orders" or "Places no orders" and its time limit, such as "Stops after 60 s". Then where its results go: "Reports to the bot's chat", "Reports to its results chat" or "Reports to the chat" and its title, and "Also sends to" with its channels, or "Sends nowhere else".
* **Its address**, for a webhook automation (see [From a Webhook](#from-a-webhook)).
* **Its code**, in full, for a Code automation, and **Its check** for a Check then AI one: "Watches" and the page, or "Its code checks first" with the code.
* **Each run is asked**: the instructions. For a check it reads "When the check wakes it, the bot is asked".
* **Last output**, for Code and Check then AI: what the last run printed, when, how long it took, and each order call it made with what became of it ("It printed nothing." when it was quiet).
* **Recent runs**: the last ten, each with how it went and when, such as "Ran, Thu 10 Dec 2026, 09:20", "Skipped 12 times in a row", "Could not start" with the reason, or "Missed", and **See run** for a run that had a chat of its own. A run you started reads ", by hand"; one a call or an event started reads ", by its webhook" or ", by an event". Under each run, how it reported: "Checked, nothing new", "Reported in the chat", "Reported in the chat, with a question for you" or "Report waits for its chat to be free", and for each channel it went to, "Sent to Telegram" or "Not sent to Slack:" with the reason.

Its buttons:

* **Run now** runs a scheduled automation at once, outside its schedule. It is not counted against the daily limit and is never held back by it. It is refused while the previous run is still answering: "The run before is still answering: wait for it to finish, then run it again." It starts ahead of any run waiting for a slot, and when every slot is taken it says so, such as "2 background runs are already answering. Run it again when one finishes."
* **Test run**, on a webhook or event automation, runs it with nothing having come. The bot is told it is a test and not to place, change or cancel any order, and to say what it would look at and do when it comes for real.
* **Pause** or **Resume**. A paused webhook automation, or one whose bot's automations are off or held by Pause all, answers its caller with `409`, `{"status": "paused"}` and "This automation is paused, so nothing ran. Turn it on in OpenAlgo, Agent, Automations."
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

The bot makes the routine and tells you its number, its rule in words and its next three times. When the schedule comes due more often in a day than its daily limit on AI runs, the reply says so and that the rest of each day's runs are skipped. Ask for another limit in the same message ("allow 30 AI runs a day") if you need one. The bot can also list, change, pause and resume its routines when you ask.

Any bot can tidy your routines. Asked to list them, it shows every bot's, saying whose each is, and it can pause or resume any of them. Only a routine's own bot makes or changes it, and a routine that trades on its own is resumed only on the Automations page or in a chat with its own bot. A delete, from any bot, waits for you to approve a card showing the routine and its bot, because it cannot be undone.

A routine made this way may search the web if the chat could, and never offers orders: switch that on in the editor on the Automations page if you want it.

The bot also picks the kind that fits: Code for fixed, repeatable work ("every weekday at 15:35, send me how NIFTY, BANKNIFTY and my positions closed"), Check then AI for watching ("tell me when this page changes", with the address you typed), and AI for judgement and research. When it writes code for you, it shows you the whole code first and saves nothing until you approve it (see [Code a Bot Writes for You](#code-a-bot-writes-for-you)).

A bot changes its routines only when you ask in a chat. A routine's own run cannot make or change routines. A webhook routine is never made in a chat, because its address is a secret: make it on the Automations page.

### On the Automations Page

Press **New automation**. The editor asks first what runs, then the rest. Times are IST.

<figure><img src="../../.gitbook/assets/openalgo-ui-agent-automations-kinds.png" alt="New automation editor: the What runs choice of Code, AI, or Check then AI, above the name, the task and Started by"><figcaption></figcaption></figure>

* **What runs**: **Code** ("Python runs on its own, no AI. What it prints is sent to you."), **AI** ("The bot does the task each run: judgement, news, web research.") or **Check then AI** ("A free check runs first; the bot wakes only when it finds something."). AI is chosen when the editor opens. This cannot be changed after the automation is added.
* **Name**: a short name, such as "Morning positions". Up to 80 characters.
* **What to do each run**: the task, in your words. Up to 2,000 characters. For Code it is **What it is for (optional)**; for Check then AI, **What the bot does when the check wakes it**.
* For Code, the code and its time limit; for Check then AI, **The check** (see [Code, AI, or Check then AI](#code-ai-or-check-then-ai)).
* **Started by**: **Schedule**, **Webhook** or **Event**, for AI and Code. Check then AI runs on a schedule only. This cannot be changed after the automation is added.
* For a schedule, **Repeats**: one of the presets or **Custom** (see [Schedules](#schedules)), then **Only on trading days** and **Stop after this many runs** for any schedule that repeats.
* For an event, **When** and **Only for this symbol** (see [On an Event](#on-an-event)).
* **AI runs a day, at most** (AI and Check then AI): 24 unless you change it, from 1 to 1,440. "Run now is not counted."
* **May search the web** (AI and Check then AI): on by default.
* **May offer orders** (AI and Check then AI): off by default. "Every order still waits for you to approve it."
* **May trade on its own** (a scheduled AI automation that may offer orders): off by default. See [Trading on Its Own](#trading-on-its-own).
* **Places orders** (a scheduled Code automation): off by default. See [Placing Orders from Code](#placing-orders-from-code).
* **Where results go**: for a scheduled automation, **Report to** offers **The bot's chat** (the default), **Its own results chat**, and **The chat it was made in** for one you asked for in a chat. A webhook or event automation always reports to its own results chat. Below it, **Also send to Telegram**, **Also send to WhatsApp**, **Also send to Slack** and **Also send to Discord**, one switch for each channel set up in the alert settings. See [Where Results Go](#where-results-go).

<figure><img src="../../.gitbook/assets/openalgo-ui-agent-automations-editor.png" alt="New automation editor: a monthly schedule on the last day, with the preview showing the rule and the next three runs"><figcaption></figcaption></figure>

Press **Add automation**. A new automation starts as Weekly at 09:20 on Monday to Friday, on trading days only; change any of it. Each bot can hold up to 20 automations, and the built-in bot has them too.

**Edit** on a card opens the same editor, with **Save**. Saving sends only what you changed, so renaming an automation or rewriting its instructions keeps its schedule exactly as it was.

## Code, AI, or Check then AI

### Which Kind to Choose

| Kind | Use it when | Costs AI runs |
| --- | --- | --- |
| **AI** | The task needs judgement: reading news, weighing a chart, researching on the web, writing a summary in words. | Every run. |
| **Code** | The work is fixed and repeatable: fetch numbers, compute, format, and send them to you, or place a planned order. | Never. |
| **Check then AI** | You want to be told only when something happens: a price moves, a level breaks, a page changes. The check is free; the bot wakes only when it finds something. | Only the runs where the check wakes the bot. |

An **AI** routine is what the rest of this page describes: each run is a turn of the bot in a new chat.

### Code

A Code routine runs your Python on its schedule, its webhook or its event, with no AI at all. Write it in the editor's code box, the same Python editor the strategy pages use.

* **It talks to OpenAlgo through the OpenAlgo Python SDK.** `openalgo_routine.client()` gives you the SDK's client, already connected, so `client.positionbook()`, `client.quotes(...)`, `client.funds()` and the rest work as in any OpenAlgo script.
* **What it prints is reported to you**, the way an AI routine's answer is: once into the bot's chat and to the channels under **Also send to** (see [Where Results Go](#where-results-go)). In the run's own chat, which **See run** opens, it shows under "What its code printed", never as the bot's own words. The first 4,000 characters are kept.
* **Printing nothing sends nothing.** Quiet runs share one line in the run history. A last printed line of `NOTHING NEW` is quiet too.
* **A webhook's or an event's details** reach the code as `openalgo_routine.call`.
* **It never counts toward the daily limit on AI runs.**

A Code routine that sends your open positions every weekday at 09:20:

```python
import openalgo_routine

client = openalgo_routine.client()
positions = client.positionbook().get("data") or []
open_ones = [row for row in positions if float(row["quantity"]) != 0]
for row in open_ones:
    print(f'{row["symbol"]} {row["quantity"]} @ {row["average_price"]}, P&L {row["pnl"]}')
if not open_ones:
    print("No open positions.")
```

Saving code with a syntax error is refused, with the line number. So is code holding an invisible character that changes the order in which text is shown, so the code you read is the code that runs.

### Check then AI

A Check then AI routine runs on a schedule only. Each time comes, its check runs for free, and the bot wakes, with what the check found, only when the check says so. Choose the check under **The check**: **Run code** or **Watch a page**.

**Run code.** Your Python decides, with its **last printed line**:

* `{"wake": true, "context": "..."}` wakes the bot and hands it the context;
* `{"wake": false}` does not wake it;
* with no such line, printing nothing wakes nobody, and printing anything wakes the bot with what was printed.

A check that wakes the bot only when NIFTY has moved more than 1% from yesterday's close:

```python
import json
import openalgo_routine

client = openalgo_routine.client()
quote = client.quotes(symbol="NIFTY", exchange="NSE_INDEX").get("data") or {}
last, close = quote.get("ltp"), quote.get("prev_close")
if last and close and abs(last - close) / close > 0.01:
    move = (last - close) / close * 100
    print(json.dumps({"wake": True, "context": f"NIFTY is at {last}, {move:+.2f}% from yesterday's close"}))
else:
    print(json.dumps({"wake": False}))
```

Pair it with a schedule such as `every 15m from 9:15 to 15:30 on trading days` and a task such as "Look at what moved NIFTY and tell me whether it matters for my positions." The check wakes the bot on every run while the move lasts, so the daily limit on AI runs still caps it.

**Watch a page.** Give a public page's address. Each run reads the page's words and wakes the bot only when they change, with the lines that changed. **The first read is kept quietly**, as the starting point. Pages on your own network are refused, and changing the address starts again from a quiet first read. A bot asked in a chat can watch only an address you typed yourself.

* **Only woken runs count** toward the daily limit on AI runs; the check itself is free. Once the day's limit is reached, the check is skipped without running.
* **A woken bot never trades on its own.** What woke it is text from a page or a script, so every order it suggests waits for your approval, and **May trade on its own** is not offered for a check.
* A check's code places no orders.

### Limits on Code

Code and checks that run code share these limits:

* **Time:** 60 seconds unless you set another, from 5 to 900, in **Time limit, in seconds**.
* **Memory:** the memory limit set for Python strategies, 1,024 MB unless you changed it. **On macOS there is no hard memory cap**: macOS does not hold the limit OpenAlgo asks for. OpenAlgo still checks the run's memory every half second and stops it once it is past the limit, but memory the code takes between two checks is not held back, so a run can briefly use more.
* **Output:** a run that prints more than 1 MB is stopped as soon as it passes.
* **At most 2 routines run their code at the same time**, across all your bots; the rest wait their turn (see [Background Runs Take Turns](#background-runs-take-turns)). A time that comes while the routine's previous run is still going is skipped.
* **Code length:** at most 20,000 characters.
* **However a run ends**, by itself or stopped at a limit, everything it started is stopped with it.
* **Failures:** a failed run says why in one sentence (the time limit, the output cap, the memory cap, the last line of its error). After three failed runs in a row you get one Inbox item with the last reason.

### Placing Orders from Code

A scheduled Code routine can place orders, only after you have read its code and allowed it.

1. In the editor, turn on **Places orders**.
2. A dialog, "Let this code place orders?", shows the whole code. Read it and press **I read it: it may place orders**.

<figure><img src="../../.gitbook/assets/openalgo-ui-agent-automations-code-orders.png" alt="Let this code place orders? dialog showing the whole code, the checks that still apply, and the button I read it: it may place orders"><figcaption></figcaption></figure>

The rules, none of which the code can change:

* **Only on-time scheduled runs place orders.** Run now, webhook and event runs place none, and neither does a run that starts more than 5 minutes after its time; its result says why.
* **Any change to the code turns Places orders off** until you read and confirm the new code. A bot can draft code for you, but only you can turn Places orders on, on this page. Undo puts the code and its approval back together.
* **Every order meets the same checks as an order from a chat**, read again for each order: the agent's trading switch, the analyzer-only rule, the kill switch, the agent's order limits (allowed symbols, exchanges and products, quantity, value and price limits, funds, the duplicate window, and the switch for cancel-all and close-all), and the bot's **May place orders**. Turning Places orders or the bot's May place orders off stops a running run's next order.
* **Then the usual platform rules apply:** Semi-Auto holds each order in the Action Center for your approval, and the Analyzer keeps them in the Sandbox.
* **At most 10 order calls a run**, each leg of a basket counted as one.
* **The calls it may make:** place an order, a basket order, modify, cancel, cancel all, close position, and cancel a GTT order. Smart, split and options orders and new or changed GTT orders are refused, because the agent's limits cannot check them.
* **Unread prices and funds refuse the order.** A buy is refused when its price or your funds cannot be read. A sell or an exit is refused only when its price cannot be read, so an exit is never held back by an unread balance.
* **A paper bot's code places no orders.**
* **Each order is tagged with the routine** (`OpenAlgo Routine <number>`), and the run's result lists every order call with what became of it (done, queued for approval, failed or refused), even when the run then fails. A routine's own orders never start an event routine.
* **A check never trades on its own**, and a check's code places no orders.

### Code a Bot Writes for You

Ask a bot for a routine that fits code, and it can write the code itself. It saves nothing until you approve it on a card in the chat:

<figure><img src="../../.gitbook/assets/openalgo-ui-agent-routine-code-approval.png" alt="Approval card in a chat: a new code routine with its kind, schedule, time limit and task, that it places no orders, the sentence This code runs on this computer with OpenAlgo's access, and the whole code"><figcaption></figcaption></figure>

* The card shows **the whole code**, exactly as it would be saved, never cut, with its long lines wrapped. It also shows the kind, the schedule, the time limit, the task, that it places no orders, and the sentence **"This code runs on this computer with OpenAlgo's access."**
* New code for an existing routine shows that routine's name, task and kind as they are saved now.
* If anything did not arrive whole (code past 20,000 characters, for example), Approve stays off.
* **Code is approved only in OpenAlgo.** On Telegram or WhatsApp the card offers Deny only and says "Open OpenAlgo to read and approve this code".
* Code from a chat never places orders, and new code from a chat turns Places orders off.

**A bot never turns trading back on by itself.** When you ask a bot to resume a paused routine that places orders without asking you (Code with Places orders on, or an AI routine that trades on its own), it always asks you first, on a card that shows the routine and the orders it places. That card can be approved from Telegram or WhatsApp, because the message shows everything it does. Engines (Claude Code, Codex) cannot write routine code or resume such a routine.

### Before You Approve Code

* **The script runs as your computer user**, with OpenAlgo's access to this computer: it can read what OpenAlgo can read. Approve only code you have read and understood.
* **It never sees your real API key.** Each run gets a key of its own that works only while that run lasts. The script gets none of OpenAlgo's settings and runs in a temporary folder of its own, removed when it ends.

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

* **What counts:** its scheduled runs, its webhook calls and its events. **Run now** and **Test run** are never counted and never held back. A **Code** routine never counts, and a **Check then AI** routine counts only the runs where its check wakes the bot.
* **The day** runs from midnight to midnight IST. A webhook call taken in just before midnight that starts just after counts once, on the new day.
* **Past the limit,** the day's remaining runs are skipped with the reason "Skipped: it reached its limit of 24 AI runs for today." A webhook past the limit answers `429`.
* **You are told once a day.** The first skipped run of the day opens one item in your [Inbox](#the-inbox), which also reaches the channels you ticked for [Needs you](#needs-you-on-telegram-whatsapp-slack-and-discord): "It reached its limit of 24 AI runs for today, so its other runs today are skipped and it runs again tomorrow. Raise the limit on its Automations page if it needs more."
* **When the day's runs cannot be counted,** nothing starts on that tick, and a webhook call or event is skipped ("Skipped: its runs today could not be counted against its daily limit.").

The limit skips the **last** runs of the day, not the first. Count before you save: every 15 minutes from 09:15 to 15:30 comes due 26 times, so with the default limit the 15:15 and 15:30 runs are skipped. Either raise the limit to 26, or choose `every 15m from 9:30 to 15:15`, which comes due exactly 24 times. The preview and the limit warnings show the count for you.

The monthly spend limit in Agent settings, **Behaviour and limits**, still applies to routine runs as it does to any other answer.

## Missed, Late and Skipped Runs

**A routine runs while you are away**, as long as OpenAlgo is running. What happens when a time cannot run as planned:

* **OpenAlgo was stopped.** When it starts again, a routine that came due while it was stopped runs once, late, for the newest time it missed, not once for every time. A routine every minute that missed an hour runs once, not sixty times. A time more than 12 hours late is not run and is recorded as missed: "Missed: OpenAlgo was not running at 09:20 IST on Thu 10 Dec."
* **A late run says so.** A scheduled run's first line reads `[Routine] <name>, the run for 09:20 IST on Thu 10 Dec`, and adds "(started 7 minutes after its time)" when it started more than 2 minutes late.
* **A late run does not trade.** An AI routine that trades on its own and starts more than 5 minutes after its time asks you for each order in that run, and its first message says why. A Code routine's run that starts more than 5 minutes late places no orders, and its result says why.
* **Turning a routine on or moving it never runs a time already passed.** Resume, the switch, Edit, Undo, a change made in a chat and restoring an archived bot all count from the moment you make them. Resuming at 13:00 a routine paused before its 09:20 runs next tomorrow at 09:20, not at once. Editing a 15:00 routine at 11:00 to run at 10:00 also waits for tomorrow's 10:00. This matters most for one that trades on its own. A time missed while OpenAlgo was stopped still runs once, late, as above.
* **The previous run is still answering.** A time that comes while the previous run is still starting, answering or (for code) running is skipped, so two runs of a routine never overlap. Skips for the same reason one after another share one line in Recent runs ("Skipped 12 times in a row"), so a routine every minute does not flood its history.
* **Past the daily limit.** Skipped, as above.
* **Other background runs hold every slot.** The run waits its turn, and its card says "Waiting for a free slot (N ahead)". A run that waits 10 minutes, or until its routine's next time comes, is skipped with "Skipped: it waited too long behind other runs." rather than run late on old prices. This holds for webhook and event runs too. See [Background Runs Take Turns](#background-runs-take-turns).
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
| `202` | Accepted. The run starts as soon as a background slot is free. |
| `200` | The same call already arrived; it runs once. |
| `409` | Skipped (the previous run is still answering), or paused: the routine is paused, or its bot's **Automations on** or **Pause all** holds it (the body says `"status": "paused"`). |
| `429` | Skipped: more than 30 calls and events in the last hour, past the routine's daily limit on AI runs, or too many calls a minute. |
| `404` | Unknown or replaced address. |
| `413` or `400` | The body is too large, or is not UTF-8 text. |

A run that waits 10 minutes for a free slot, because other background runs held them all, is skipped with "Skipped: it waited too long behind other runs."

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

This is how an AI run, and a run a check wakes, behaves. A Code run is described under [Code](#code).

* A run works in a chat of its own, titled with the routine's name and time, which starts with your task. These run chats stay out of the sidebar: **See run**, under the run's report and on the routine's card, opens one. A scheduled run's first line reads `[Routine] <name>, the run for <time IST>`, with how many minutes late it started when it is late; a webhook or event run says what started it.
* When the run ends, its answer is [reported once](#where-results-go) into the bot's chat and to the channels the routine chose.
* The run uses the routine's own switches: **May search the web** and **May offer orders**. Its web searches are built from words you typed (the instructions on the Automations page, or your messages in the chat where you asked for the routine), never from what a webhook or an event sent.
* A run cannot set watches or check-backs, write skills, or make or change routines: the routine runs again on its own schedule or trigger. This holds on API models as on Claude Code and Codex.
* An order a run suggests waits for your approval, exactly as in a chat you started, unless the routine [trades on its own](#trading-on-its-own). It waits in your [Inbox](#the-inbox), where you can approve or reject it, or in the run's chat. The run reports once, after your answer.
* Runs answer on the bot's own model, or on the default model when the bot has none. When no model is the default, they answer on the model you last picked in the Agent chat.

## Trading on Its Own

A scheduled AI routine can place orders without waiting for you, for example "every weekday at 15:15, close my intraday positions". You turn this on yourself, for one routine at a time. (A Code routine has its own switch, [Places orders](#placing-orders-from-code), and a Check then AI routine never trades on its own.)

1. On the bot's **Automations** page, open a scheduled automation's card and press **Edit**.
2. Turn on **May offer orders**, then **May trade on its own**: "Its scheduled runs place, change and cancel orders without asking you, up to 10 a run. A run that starts more than 5 minutes late asks you for each one. Your risk limits still apply."

What it changes, and what it does not:

* **Only its scheduled runs trade on their own.** A run you start with **Run now** still asks you to approve each order ("Run now still asks you to approve each one."), and a webhook or event routine always waits for you.
* **Up to 10 order calls a run.** An eleventh waits for your approval like any order.
* **Only OpenAlgo's own order tools.** A connector action still waits for you.
* **The usual guards still apply.** The agent's trading switch in Agent settings has to be on, your risk limits run on every order, each order is in the audit log under the routine's name, and order alerts reach you as usual. Where the order lands (your broker in live mode, the sandbox in analyzer mode, or the sandbox for a bot that trades on paper) is decided exactly as for any approved order.
* **It never trades late.** A run that starts more than 5 minutes after its time (after a restart or a busy moment) asks you for each order, and its first message says why. Resuming it, editing its time, undoing a change or restoring its bot never runs a time that already passed.
* **A bot cannot switch it back on.** Asking a bot to resume a paused routine that trades on its own always brings a card for you to approve first (see [Code a Bot Writes for You](#code-a-bot-writes-for-you)).
* **Changing the routine from a chat turns it off.** If a chat changes the routine's task or schedule, it stops trading on its own until you turn it back on from the Automations page. No chat and no tool can turn it on.
* It works the same whether the bot runs on an API model, Claude Code or Codex. With Claude Code or Codex, the run's chat says each order was approved by its routine.

## Where Results Go

A run's answer is reported once, as an ordinary message from the bot, with a caption naming the routine and the time in IST, and **See run**, which opens the run's own chat.

| Routine | Reports into |
| --- | --- |
| On a schedule, every 15 minutes or less often | The bot's chat, a chat named after the bot, unless you chose another under **Report to** |
| On a schedule, more often than every 15 minutes | Its own results chat, named "<routine> · Results" |
| From a webhook or on an event | Its own results chat |

A results chat keeps machine traffic out of the chats you work in.

* **A report never interrupts an answer.** While the bot is answering in that chat, the report waits (its run reads "Report waits for its chat to be free") and is written right after. A waiting report survives a restart.
* **Quiet runs stay quiet.** A run whose last line is `NOTHING NEW` posts nothing, sends nothing and notifies nobody, and its run reads "Checked, nothing new". Every run is told this rule, so a bot that finds nothing worth your attention ends that way.
* **A run can ask you.** A run whose last line is `NEEDS INPUT:` followed by a question posts its report with the question, and the question also waits in your [Inbox](#the-inbox). Answer in either place; the bot reads your answer with the report in hand.
* **A run that waits on you reports after your answer.** A run that stops for an approval, or asks you a question with answer buttons, reports once, after you answer.
* **A report is the run's, not the bot's.** When you reply in that chat, the bot reads the newest reports as information from the run, never as words it said itself.
* **Never into the panel on `/trading`.** Choosing a chat opened beside the chart under **Report to** is refused, and a report meant for one goes to the bot's chat instead.
* **Deleted chats.** A waiting report whose chat was deleted goes to the bot's chat.

### Also Send To

Each routine can also send its results to **Telegram**, **WhatsApp**, **Slack** or **Discord**, any of the channels you have set up on the Alerts page (`/alerts`). Turn each on in the editor under **Where results go**. A routine set to send nowhere else keeps its results in its chat.

* **Telegram** sends to the Telegram account linked to your OpenAlgo user on the Telegram page; **WhatsApp** to the paired WhatsApp device, when you are the user who linked it; **Slack** and **Discord** to the channel whose webhook you saved.
* **Figures in cards go as text.** Positions, funds, holdings, quotes, the order book and market depth that a run showed as cards are added to the report as tables, with the time they were read and "Analyzer" when they came from analyzer mode. So are figures the bot typed into a card. A card that reads live prices is not: open **See run** for it.
* **Keys and tokens are masked** before anything leaves OpenAlgo.
* **A failed send is not a failed run.** Its reason shows under the run, such as "Not sent to Slack:" and why, and on the routine's card; it never counts toward the failures that make a routine read **Needs you**.
* **A stopped Telegram or WhatsApp bot sends nothing**, and the run says so: "Telegram bot is stopped, so nothing was sent. Start it on its page in OpenAlgo." One slow channel never delays another.
* **A report that asks you can be answered from your phone.** On Telegram and WhatsApp it ends: "Your next message here in the next 30 minutes answers it, in the chat in OpenAlgo this report is in." That message must reach the routine's own bot. A channel the report did not reach gets a [Needs you](#needs-you-on-telegram-whatsapp-slack-and-discord) ping instead.
* **After the upgrade to 2.0.4.2**, each routine starts with the channels the old **Bot reports** alert group reached.

## Background Runs Take Turns

The runs OpenAlgo starts on its own take turns in one queue: routines (AI, Code and Check then AI), check-backs, fired watches, webhook and event runs, **Run now**, and an engine's safety test after an update. At most these run at once:

| Kind | At once |
| --- | --- |
| AI runs, on API models and engines together | 2 |
| AI runs on one engine (Claude Code, Codex) | 1 |
| Routines running their code (Code, and the check of Check then AI) | 2 |

* **Earliest first, a few seconds apart.** Twenty routines due at 09:20 start a few seconds apart as runs finish, earliest due first, instead of all at once.
* **Your own chats never wait.** Chats you start, on an API model or an engine, keep their own slots and never wait behind routines. The engine safety test never takes one of your engine slots either.
* **You can see the wait.** A routine waiting for a slot shows "Waiting for a free slot (N ahead)" on its card and its row, All bots included, and the count goes down as runs ahead of it start.
* **A run never starts late on old prices.** A run that waits 10 minutes, or until its routine's next time, is skipped with "Skipped: it waited too long behind other runs." A check-back that waits that long ends with "Not started: it waited too long behind other runs." An engine's safety test keeps its place however long it waits.
* **A check runs once.** A Check then AI routine whose check found something while every AI slot was busy keeps what it found and wakes the bot with it when a slot frees, instead of running its check again.
* **A run waiting on your approval keeps its slot.** A Claude Code or Codex run that asks you to approve an order holds its slot until you answer or the request expires after 5 minutes. Its card says "Waiting for your approval in the Inbox", and other routines on that engine wait behind it.
* **Run now** starts at once when a slot is free, ahead of what waits, and says so when none is.
* **Nothing is lost on a restart.** Waiting runs stay due and each runs once after OpenAlgo starts again. The 10 minutes count again from the restart.

The limits are not a setting: they keep the server from starting an unbounded number of runs at once. The admin system report (`/admin/api/system`) counts the background runs running and waiting.

## The Inbox

An **Inbox** row sits at the top of the chat sidebar on `/agent`, with a count. The Inbox holds only what waits on you, so the count means "something needs you now". What a routine, a watch or a check-back found is not there: it goes to the bot's chat (see [Where Results Go](#where-results-go)).

| Label | What waits on you |
| --- | --- |
| **Approve or reject** | An order or another call to approve, a save or a routine's code to confirm, a routine to resume or delete, or a connector action. |
| **Question** | A question a bot asked you, including a routine run that ended with `NEEDS INPUT`. |
| **Sign in** | A sign-in or connection a run waits on. |
| **Could not run** | A routine that could not start or kept failing, once per streak, saying what to fix, and the day's notice that a routine reached its daily limit on AI runs. |
| **Engine off** | An engine its safety test switched off after an update (see [Engines and Their Safety Test](configuration.md#engines-and-their-safety-test)). |
| **Skills** | Once, after the upgrade that turned skills on per bot: whether to turn OpenScript and Flow on for a bot (see [Skills](skills.md#after-an-upgrade)). |

Each item names its bot (or "Engine safety test"), what it is about and when. Answer it right there:

* **An approval** shows the call exactly as the chat shows it, a box for "A note for the bot (optional)", and **Approve** and **Reject**. One with an expiry says "It expires at" the time "if nobody answers."
* **A question** shows its answers as buttons, with room for your own words.
* **A failure or an engine notice** has **Dismiss**, for once you have fixed it, and a link such as **Open the automation**, **Open the engine settings** or **Open the connector's page**.
* **Open the chat** opens the chat the item came from. An item from the panel on `/trading` offers **Open on the Trading page** instead, which opens that chat in the panel.

After each answer the next item opens, or the list when nothing is left: "Nothing waits on you." **All items** goes back to the list.

* **The same checks as the chat.** The Inbox refuses exactly what the chat would refuse.
* **Answered anywhere, gone everywhere.** An item answered in the chat, in the panel on `/trading`, on Telegram or WhatsApp, or settled by a routine leaves the Inbox by itself.
* **Hard to misclick.** An item takes no answer for half a second after it opens, so the click that opened it never approves it, and an answer on its way turns its buttons off.
* **After a restart**, an approval that was waiting when OpenAlgo stopped is closed with "It expired when OpenAlgo restarted, so nothing was done. Ask the bot again." Nothing is done. Questions and failures stay.
* **Browser notifications**, if you allowed them, fire only for Inbox items, while the tab is hidden, and never for an item from a chat you are in.
* **On `/trading`**, the agent panel's Inbox button shows the count and opens the Inbox.

## Needs You on Telegram, WhatsApp, Slack and Discord

An item that waits on you can also reach your phone. On the **Alerts** page (`/alerts`, in the profile menu), **Needs you** is a group of its own: "A bot's order or change waiting on your approval, a question it asked, a routine that could not run, and an engine switched off." Tick it for each channel that should hear it. Before 2.0.4.2 this group was **Bot reports**, and it also carried every result; a channel that had it ticked has **Needs you** ticked now. Results go to the channels each routine chooses under [Also Send To](#also-send-to).

A ping is sent for an item a run nobody was watching opened: a routine, a watch, a check-back or the engine safety test. An item from a chat you are in, on the page or in a chat app, is not sent: you are there.

| Title | Sent for |
| --- | --- |
| **Bot Waits On Your Approval** | an order or a change to approve or confirm |
| **Bot Asks You** | a question |
| **Bot Needs A Sign-In** | a sign-in a run waits on |
| **Routine Could Not Run** | a routine that could not run, or reached its daily limit on AI runs |
| **Engine Safety Test** | an engine its safety test switched off |

A ping names the bot, whether it came from a routine, a watch or a check-back, what it is about and the details, and ends "Open the Inbox in OpenAlgo." It has no live or analyzer mode banner, because it is not an order. It is a message, not a button: to approve, open the Inbox.

## Operational Boundaries

* Routines run only while OpenAlgo is running, and need your OpenAlgo API key, like every agent answer.
* A bot holds at most 20 routines. A routine keeps its newest 200 runs; its card shows the last ten.
* A name is up to 80 characters, the instructions up to 2,000, and a schedule in words up to 200.
* A repeating schedule runs every 1 to 720 minutes, and can stop after up to 1,000 runs.
* Each routine starts at most its daily limit of AI runs: 24 unless you set another, from 1 to 1,440. An AI run costs what a chat answer costs, and the monthly spend limit in Agent settings applies to routine runs as it does to any other answer. Code costs no AI run, and a check only when it wakes the bot.
* Code runs for at most its time limit (60 seconds unless set, 5 to 900), within the Python strategies' memory limit, and stops once it prints 1 MB. Code is at most 20,000 characters.
* Background runs take turns: at most 2 AI runs at once, 1 on each engine, and 2 routines running their code. A run that waits 10 minutes for a slot is skipped. Your own chats never wait behind them.
* Code places orders only from an on-time scheduled run, after you read and confirmed that exact code, through the agent's order checks, at most 10 order calls a run. Code runs on this computer with OpenAlgo's access: approve only code you have read.
* Scheduled times are IST. "Only on trading days" reads NSE's market calendar; when the calendar cannot be read, the day counts as open.
* A time more than 12 hours late is recorded as missed, not run.
* A webhook body is limited to 16 KB, and the bot reads 8,000 characters of it.
* Webhook and event routines take at most 30 calls and events an hour each, and one address at most 10 calls a minute.
* What a webhook or an event sends is treated as outside information. It can inform the task; it cannot replace it, and it cannot approve anything.

## See Also

* [Watches and Check-backs](watches.md) for a bot that comes back to one chat at a time, or when a price or an order gets there.
* [Bots](bots.md) for the panel, the built-in bot and what a bot may do.
* [Chat Apps](chat-apps.md) for asking for a routine from Telegram or WhatsApp, and answering a report's question there.
* [Agent](README.md) for the order safety rules every run follows.
* [Chartink Integration](../chartink-integration.md) and [TradingView](../../trading-platform/tradingview.md) for the alert senders.
