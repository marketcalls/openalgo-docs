# Chat Apps: Telegram and WhatsApp

Your bots can answer you from Telegram and from WhatsApp. Ask a question from your phone, get the answer in the same chat, and approve or deny an order the bot proposes without opening OpenAlgo. Each message becomes an ordinary chat of that bot, so you can open it later on `/agent` and carry on where you left off.

Both apps are set up in **Agent settings**, section **Chat apps** (`/agent/config/chat-apps`). Only the account you pair reaches your bots, and on WhatsApp only your chat with yourself; messages from anyone else are ignored.

## What You Can Ask

Anything you would type on `/agent`: a quote, your positions, an option chain, a question about the market, a request to watch a price or to set a routine. The bot uses the same tools, the same limits and the same approval for orders as it does on the page.

What comes back is text. Charts, cards and live quote cards the bot draws stay in OpenAlgo, and the reply says so in one line: "This answer also has a chart or view, which shows in OpenAlgo's chat." Open the chat on `/agent` to see them. An image or a video a [connector](connectors.md#images-and-videos-from-a-connector) made is sent after the answer, up to 4 per answer, each with a short caption. Telegram gets a photo (or a file above 10 MB), an animation, a video or an audio message. WhatsApp gets an image, and a video as a file, because WhatsApp's link cannot send a playable video. When the bot asks you a question with suggested answers, the options arrive numbered, and you answer in your own words.

While a bot is still answering in that chat, another message waits for its turn instead of being turned away: "Your bot is still answering. It reads this next. Send /stop to stop it and read this now." Once the answer ends, the bot answers it in the app, as that app's turn, so orders stay off unless the app's **Trade from** switch lets it trade. Messages sent close together while it answers are read together. A message from a chat app is never taken into an answer running on the page.

A reply to a routine report's question sent while that chat is busy is still turned away, with "Your bot is still answering. Wait for its answer, or send /stop to stop it.", and the question stays open for your next message.

When you ask for something one of your switches keeps off, such as an order while trading from the app is off, the reply names the switch and where it is in one line with the page's link, for example `Placing orders from this chat app is off. Turn on "Trade from Telegram, or Trade from WhatsApp" in Agent settings, Chat apps:` followed by the address. The bot never turns a switch on itself.

## Results, Questions and Alerts on Your Phone

* **A routine's results** reach Telegram or WhatsApp when the routine has them ticked under **Also send to** (see [Where Results Go](routines.md#where-results-go)).
* **A watch** sends its answer to the chat apps you talk to its bot from, and a check-back or watch you set from Telegram or WhatsApp answers there too (see [Watches and Check-backs](watches.md#also-send-to)).
* **A routine report that asks you something** ends: "Your next message here in the next 30 minutes answers it, in the chat in OpenAlgo this report is in." Your next message there, in a chat with that routine's bot, is the answer, and the bot carries on in the report's chat in OpenAlgo.
* **What waits on you**, such as a routine's order to approve, can ping the app when you tick **Needs you** for it on the Alerts page (see [Needs You on Telegram, WhatsApp, Slack and Discord](routines.md#needs-you-on-telegram-whatsapp-slack-and-discord)).
* **An answer from the app clears the Inbox.** Approving, denying or answering here leaves the matching item in the Inbox settled.
* **An approval is kept before it is shown.** The Approve and Deny buttons reach the app only once the approval is saved in OpenAlgo and its Inbox item is open, so the first tap always finds it.
* **Stop on the Telegram page silences the agent.** Pressing **Stop** for the Telegram bot in OpenAlgo ends every send from the agent at once: an answer, a picture or an approval card that is still running sends nothing more.

## Which Model Answers

* A bot that has its own model answers on it.
* Otherwise the message is answered on the default model you set in Agent settings.
* When no model is the default, the message is answered on the model you last picked in the Agent chat.

A chat keeps the model it first answered on, so picking another model later moves only new chats.

## Telegram

### Before You Start

OpenAlgo's own Telegram bot has to be running. Set it up on the [Telegram](../../trading-platform/telegram.md) page (`/telegram`). Until it runs, Chat apps says "Start OpenAlgo's Telegram bot on the Telegram page first: the code is sent to it."

### Pairing Your Account

1. Open **Agent settings**, **Chat apps**, and press **Pair** on the Telegram row.
2. Press **Make a code**. A one-time code of twelve characters appears, in three groups of four.
3. In Telegram, open a **private chat** with OpenAlgo's bot and send `/pair` followed by the code, for example `/pair ABCD-EFGH-JKMN`. **Copy the command** copies the whole line for you.
4. The bot replies that the account is paired. From now on, what you write in that chat goes to your bot.

Your OpenAlgo API key is never typed in Telegram: the code is the only thing you send. The code works once and expires after ten minutes. Making a new code replaces the one before it. Dashes, spaces and capital letters do not matter when you type it.

A code sent in a group is refused with "Pair in a private chat with this bot, not in a group." Five wrong codes within five minutes lock that Telegram account out of pairing for five minutes.

One Telegram account pairs with one OpenAlgo user, and each user has one Telegram pairing. Pairing again replaces the earlier pairing.

### Talking to Your Bot

Write a message. Telegram shows the bot as typing while it works, and the answer arrives in the chat, split into several messages when it is long.

| Command | What it does |
| --- | --- |
| `/bots` | One button per bot, the built-in bot first. The bot you press answers your next message, in a new chat. Archived bots are not listed. |
| `/new` | Your next message starts a new chat with the same bot. |
| `/stop` | Stops the answer that is running. |
| `/usage` | This week's [usage report](configuration.md#usage): tokens and spend, by who started the work and by bot. |
| `/unpair` | Ends the pairing. The account no longer reaches your bots. **Manage**, then **Unpair**, on the Telegram row does the same from OpenAlgo. |

Your first message after pairing goes to the built-in bot, in a new chat titled from your words.

### Approving From Telegram

When your bot needs your approval, for an order or for a connector call, Telegram shows what approving does, with **Approve** and **Deny** buttons:

```
Your bot asks to:
Buy 1 RELIANCE on NSE at market (MIS).

Approve it?
```

* **Approve** answers "Approved. Your bot goes on." and the bot continues. **Deny** answers "Denied. Your bot is told."
* You can answer on the chat page or in the [Inbox](routines.md#the-inbox) in OpenAlgo instead. Whichever answer comes first counts, and the other is refused.
* A call that lacks an argument it needs offers **Deny** only, and so does one too long to show in full in Telegram. Approve those in OpenAlgo, where you can read every argument.
* A button is good for one press. The waiting call is held in memory for up to a day, so after OpenAlgo restarts, answer it in the chat in OpenAlgo.

## WhatsApp

### Before You Start

OpenAlgo's WhatsApp bot is a device linked to your own WhatsApp account, set up on the [WhatsApp](../../trading-platform/whatsapp.md) page (`/whatsapp`). Only the OpenAlgo user who linked it can turn it on for the Agent. Another user sees "WhatsApp is linked to OpenAlgo by another user. Only the user who linked it can turn it on."

### Turning It On

1. Link WhatsApp on the WhatsApp page, if you have not already.
2. Open **Agent settings**, **Chat apps**, and press **Turn on** on the WhatsApp row, then **Turn on WhatsApp**.

There is no code to send. To stop, press **Manage** on the WhatsApp row, then **Turn off**.

### Talking to Your Bot

Open your chat with yourself in WhatsApp (Message yourself) and write. Every message you send yourself goes to your bot, and its answer comes back to that chat. Your chats with anyone else never reach your bots, and messages in groups are ignored.

WhatsApp shows no typing indicator for a linked device, so the answer itself is the only sign the bot is working. A long answer arrives as several messages.

| Command | What it does |
| --- | --- |
| `/bots` | Lists your bots, numbered, the built-in bot first. |
| `/bot 2` | Talk to bot number 2 from the list. Your next message starts a new chat with it. |
| `/new` | Your next message starts a new chat with the same bot. |
| `/stop` | Stops the answer that is running. |
| `/usage` | This week's [usage report](configuration.md#usage). |

Any other slash command is left to OpenAlgo's WhatsApp bot, as before. If WhatsApp is linked but not turned on for the Agent, your notes to yourself are left alone, and only an Agent command answers, saying how to turn it on.

### Approving From WhatsApp

A linked device cannot show buttons, so you type the answer. The request ends with "Reply approve or deny." Reply `approve` or `deny` as the next message. The word answers the latest request offered; with no request waiting, it goes to your bot as an ordinary message.

A request that cannot be approved from WhatsApp (it lacks an argument, or part of it did not arrive) ends with "Reply deny." instead. Answer it in the chat in OpenAlgo.

## Pausing a Chat App

Each app's row under Chat apps has an **Answer in Telegram** or **Answer in WhatsApp** switch, under **Manage**. It is on once you pair or turn the app on. Turn it off to pause your bots in that app without unpairing: "Paused: messages from Telegram start nothing, and each gets one reply saying so. Turn on to answer again."

While it is off:

* **A message there starts nothing.** It gets one line, such as "OpenAlgo is paused here. Turn it back on in OpenAlgo, Agent settings, Chat apps.", with the name of the bot it would have reached.
* **A message that was waiting** for the bot's answer when you switched it off runs in OpenAlgo and is answered there, not in the app.
* **An approval answered there does nothing.** Approve or Deny in Telegram, or approve or deny typed in WhatsApp, answers no call, and Telegram keeps its buttons, so they work again once the switch is back on. The reply says where the request waits, such as "Telegram is off for OpenAlgo, so this request waits in OpenAlgo:" followed by a link to the request's chat, or to the Inbox once the request is no longer held there.
* **A routine's report still arrives there**, when the routine sends to that app, but a question in it is not offered there: it waits in your Inbox, and no reply in the app answers it.

## Trading From a Chat App

Trading from a chat app is **off** until you switch it on, separately for each app: **Trade from Telegram** and **Trade from WhatsApp**, on the app's row under Chat apps.

A bot proposes an order from a chat app only when all three are on:

* **Let the agent place orders**, under Agent settings, **Trading**;
* the app's own **Trade from** switch;
* the bot's own **May place orders** switch in its panel, which starts off for a bot you made and on for the built-in bot.

Even then, every order still waits for your Approve, in the chat app or on the page, and the risk guard still runs after you approve. Where an approved order lands (your broker in live mode, the sandbox in analyzer mode, or the sandbox for a bot that trades on paper) is decided exactly as it is on the page. See [Agent](README.md#order-safety).

## Operational Boundaries

* OpenAlgo has to be running, and so does its Telegram bot or WhatsApp bot. Telegram messages sent while OpenAlgo's Telegram bot is stopped are dropped when it starts, not answered late.
* Answers are plain text. Cards, charts and live quotes are on `/agent` only.
* Telegram splits an answer into messages of up to 4,000 characters, WhatsApp into messages of up to 3,500.
* Only private chats count: Telegram groups and WhatsApp groups never reach a bot.
* Up to 10 messages can wait in one chat while its answer runs, counting those sent from the page.
* Pairing codes are held in memory as a hash only, for ten minutes. Restarting OpenAlgo voids a code that was not used.
* If another OpenAlgo user links WhatsApp, your Agent pairing stops answering, and an answer still running when WhatsApp is linked again is not sent. Turn WhatsApp on again in Chat apps once it is linked to you.
* A chat app reaches your bots with your account's full reach. Keep the phone locked and the Trade from switch off unless you mean to trade from it.

## See Also

* [Agent](README.md) for the overview and the order safety rules.
* [Bots](bots.md) for what a bot is and how to pick one.
* [Routines](routines.md) for tasks a bot does on its own, their results sent to Telegram, WhatsApp, Slack and Discord, and the Needs you alerts.
* [Agent Configuration](configuration.md) for the rest of Agent settings.
* [Telegram](../../trading-platform/telegram.md) and [WhatsApp](../../trading-platform/whatsapp.md) for setting up OpenAlgo's own bots.
