# Watches and Check-backs

A bot can come back to a chat on its own, as a new turn, without you asking again. Three ways, each set by asking in the chat:

| You say | The bot sets | It comes back |
| --- | --- | --- |
| "tell me when NIFTY crosses 24,450" | a **price watch** | when the price gets there |
| "when my limit buy fills, place the stop" | an **order watch** | when the order completes, is rejected or is cancelled |
| "check NIFTY at 2:30", "see if my order filled in 20 minutes" | a **check-back** | at that time |

When it comes back, the chat shows a quiet line saying why, and the bot looks and answers as it would to a question. An open chat follows the answer live. If you were away, the answer waits in the chat. It can also go to your phone (see [Also Send To](#also-send-to)). It leaves nothing in your [Inbox](routines.md#the-inbox) unless it needs you, such as an order to approve.

**None of them trades on its own.** An order the bot suggests when it comes back waits for your approval like any other, in the chat and in your Inbox.

These work in chats on `/agent`, in the agent panel on `/trading`, and in chats from [Telegram or WhatsApp](chat-apps.md). The voice agent does not set them, and a [routine's](routines.md) run does not either: the routine runs again on its schedule.

## Price Watches

```
tell me when NIFTY crosses 24,450
```

The bot sets a watch for the price going above or below a level. A watch is met at the level itself or past it. The bot refuses a level the price has already reached, and an instrument that is not listed.

**Plain code checks the price every 15 seconds, with no model running**, so a watch costs nothing until it is met. When the price gets there, the bot comes back to the chat, looks, and tells you. A watch fires once.

You see what it watches above the box you type in: the bot's name, the instrument and level, the last price seen, your note, and a **Stop** button. A watch lasts a week unless you ask for longer, up to 30 days. One that ends unmet stays in the strip with "never got to" the level, until you dismiss it.

The prices come from your broker, through your OpenAlgo API key. A price the broker did not return, or a read that failed, leaves the watch watching for the next check.

## Order Watches

```
when my limit buy fills, place the stop
```

The bot watches an order from today's order book and comes back to the chat when the order completes, is rejected or is cancelled. **Your broker's own order update brings it back, so nothing polls.** When it comes back it says what happened: how many filled at what average price, or why the order was rejected.

* It refuses an order id that is not in today's book, and an order that has already completed, been rejected or been cancelled, saying which.
* **It tells you when it cannot.** A broker that sends OpenAlgo no order updates would never bring the bot back, so the bot says so and sets a check-back instead, if you want one. Orders in the sandbox always work, because the sandbox sends its own updates.
* An order watch lasts a day unless you ask for longer, up to 30 days.
* If OpenAlgo was not running when the order ended, the bot comes back when OpenAlgo starts, after reading the order once.
* An order the bot then wants to place, such as the stop, goes through the same approval as one you asked for in the chat.

The strip above the box shows each order watch with its order id and symbol, and **Stop**.

## Check-backs

```
check NIFTY at 2:30
```

```
see if my order filled in 20 minutes
```

At that time the bot comes back to the same chat as a new turn and looks. A time is IST, from a minute to 30 days ahead.

Each waiting check-back sits above the box you type in, with when and what for ("comes back at"), and a **Cancel**. When it comes back, the chat shows a quiet line saying so.

**It runs while you are away**, as long as OpenAlgo is running. If the chat is still answering at that moment, it tries again 15 seconds later. If the turn is refused for another reason, such as a missing API key or the monthly spend limit, it tries again every minute for an hour, showing why, and then gives up with the reason. A check-back the app missed by more than 12 hours is not run late: the strip says "Did not come back at" that time, with a **Dismiss**.

A check-back, and a watch that fired, take turns with routines and other runs OpenAlgo starts on its own (see [Background Runs Take Turns](routines.md#background-runs-take-turns)). One that waits 10 minutes for a free slot ends with "Not started: it waited too long behind other runs."

## Also Send To

Besides the chat, a watch's or a check-back's answer can go to Telegram, WhatsApp, Slack or Discord, among the channels you have set up on the Alerts page.

* **A watch** sends its answer to the chat apps you talk to its bot from, unless you change it.
* **A check-back** sends nowhere else unless you choose.
* **Set from Telegram or WhatsApp**, either one answers back there too.

To change where one goes, press **Also send to** (the paper plane) on its line above the box you type in and tick the channels under "Also send the answer to", or ask the bot. With no channel set up, the menu says "No alert channel is set up. Set one up on the Alerts page." Keys and tokens are masked before anything leaves OpenAlgo.

## Pausing One

The [Automations page](routines.md#watches-and-check-backs) lists the watches and check-backs your bots' chats wait on, under **Watches and check-backs**, each with **Open chat**, a switch, and **Stop** or **Cancel**.

* **A price watch switched off is not checked.** It keeps its end time: "Paused: not checked. Still ends at" that time.
* **An order watch switched off** reads its order once when you turn it back on, so an order that ended meanwhile still brings the bot back.
* **A check-back switched off does not start**, even once due, and waits until you turn it back on.

A bot's **Automations on** switch and **Pause all**, on the same page, hold all of its price watches and check-backs at once, and each keeps its own switch. A check-back that came due meanwhile starts once they are back on, and an order watch still notes its order's end meanwhile and brings the bot back then (see [Automations On, and Pause All](routines.md#automations-on-and-pause-all)).

## What a Return Turn May Do

A watch or a check-back keeps the switches of the turn that set it: whether web search and orders were allowed in that chat at the time. Its web searches are built from the last message you typed in the chat, never from the bot's own words. Orders still need trading switched on (in Agent settings, and for the bot), and every order waits for your approval.

## Limits

| | Per chat | Per bot | Across your bots |
| --- | --- | --- | --- |
| Check-backs waiting | 10 | 50 | |
| Watches (price and order) | 10 | 50 | 100 |

* Check-backs: a minute to 30 days ahead.
* Price watches: 1 to 30 days, 7 when you do not say.
* Order watches: 1 to 30 days, 1 when you do not say.
* The clock that runs all three checks every 15 seconds.

## Operational Boundaries

* Everything here runs only while OpenAlgo is running.
* A price watch reads your broker's quotes. With no broker session, it waits rather than firing.
* An order watch needs your broker's order updates to reach OpenAlgo, or an order in the sandbox. A live order is not read while the platform is in analyzer mode; its watch waits for the order's update or the next start.
* A watch or check-back is a reminder to look, not permission to act. The bot is told so, and the approval pause applies to anything it proposes.
* Deleting the chat or the bot removes its watches and check-backs.

## See Also

* [Routines and Automations](routines.md) for tasks on a schedule, from a webhook or on an event, the Automations page where watches and check-backs are paused, where results go, and the Inbox.
* [Bots](bots.md) for the bot that owns each chat.
* [Chat Apps](chat-apps.md) for setting a watch from Telegram or WhatsApp.
* [Agent](README.md) for the order safety rules.
