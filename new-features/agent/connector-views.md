# Connector Views (MCP Apps)

Some connectors ship their own view with a tool: a small page that shows what the tool made. The public Excalidraw connector is one. Its Draw Diagram tool comes with an Excalidraw canvas, so when the bot draws a diagram you see the canvas itself in the reply, not a description of it. OpenAlgo shows such a view right in the chat, the same way claude.ai does, following the MCP Apps standard.

Nothing needs setting up. Add a connector whose tools have views (see [Connectors](connectors.md)) and ask for something it makes:

```
draw a basic architecture diagram of an order flow, from signal to fill
```

<figure><img src="../../.gitbook/assets/openalgo-ui-agent-connector-view.png" alt="A bot reply in the agent chat: a line reading Used Excalidraw: Read me above an Excalidraw card, whose header holds the connector's name, a full screen button and a report flag, and below it the diagram the bot drew"><figcaption></figcaption></figure>

## Where Views Show

* **In bot chats on `/agent` and in the Assistant panel on `/trading`.** The same card shows in both.
* **Not in chat apps.** Replies on Telegram and WhatsApp, and routine results sent as text to Telegram, WhatsApp, Slack or Discord, never show a view. In those places the bot is told the view is not shown, so it does not claim a diagram appeared.
* **When a connector's views are switched off.** The tool still runs and the bot answers in words (see [Switching Views Off](#switching-views-off)).

## What You See

* **The view takes the place of the tool's step** in the reply. The connector's earlier steps stay one line above it, for example "Used Excalidraw: Read me". Click the line to see them.
* **The card's header** shows the connector's icon and name, and two buttons on the right:
  * **Full screen** opens the view over the page. Escape or the same button brings it back.
  * **Report this view** (the flag) opens **About this view**: which tool drew it, where it **Loads from** and **Connects to**, and any host OpenAlgo **Refused**. **Copy the view's details** copies them for the connector's maker, and **Switch off views from** the connector switches its views off there and then.
* **The view follows OpenAlgo's light and dark themes** where the connector supports it. In analyzer mode it shows as dark.
* **One card for one drawing.** Some connectors draw in steps: Excalidraw, for example, sends a diagram in parts and carries on from a checkpoint. The chat shows one card, the final drawing, and the earlier steps go on the "Used Excalidraw" line above it, where you can still open them. While the bot is still drawing, the chat shows a line such as "Drawing in Excalidraw, step 2" and no card yet. The card appears when the bot writes again, uses another tool, or finishes. Two separate diagrams in one reply still show two cards. Chats saved before 2.0.4.3 that showed two or three cards for one diagram now show one.
* **It comes back when you reload the chat.** OpenAlgo keeps the view's page and the call's data with the chat, and deleting the chat deletes them.

## Used in This Session

The list icon in the chat header, and in the `/trading` panel's header, opens **Used in this session**: the connectors, skills and web search this chat has used. The icon appears once the chat has used one of them.

<figure><img src="../../.gitbook/assets/openalgo-ui-agent-used-in-session.png" alt="The Used in this session popover open from the chat header, listing Excalidraw under Connectors, above the Excalidraw card in the reply"><figcaption></figcaption></figure>

## Switching Views Off

Open **Agent settings**, **Connectors**, the connector, then the **Configuration** tab: **Show its views in chat**. It is on by default and appears for connectors whose tools have views. With it off, the tool still runs and the bot answers in words, and views this connector drew earlier stop showing too.

<figure><img src="../../.gitbook/assets/openalgo-ui-agent-connector-views-switch.png" alt="The Excalidraw connector's Configuration tab in Agent settings, with the Show its views in chat switch turned on below the sign-in choices"><figcaption></figcaption></figure>

## When a View Asks for Something

A view can ask OpenAlgo to do a few things for it. Each goes through the same rules as the bot's own calls.

* **Calling its connector's tools.** A view can call only its own connector's tools, under that connector's [Allow, Ask first and Blocked](connectors.md#permissions-for-each-tool) settings:
  * **Allow** runs the call without asking.
  * **Ask first** opens a dialog in the card that names the connector and the tool and shows the exact arguments about to be sent, with **Allow once** or **Decline**. Nothing is sent until you allow it, and it runs once. One call is asked at a time: another call from the view while the dialog is open is refused. An approval left open for more than 10 minutes no longer works, and the view can ask again.
  * **Blocked** is never run.

  A call you allow or decline is written to the audit trail like the bot's own approved actions, marked as coming from the view.
* **Opening a link.** After you have clicked in the view, it can ask to open a link. The card asks you first, **Open this link?** with the full address, and opens it in a new tab only when you press **Open link**.
* **Sending a message.** After you have clicked in the view, it can send the chat a message, such as a question about the diagram. The message shows as "From Excalidraw: ..." rather than as your own words. If the bot is still answering, it waits and is sent once that chat is open and idle, never into another chat. One message from a view waits at a time; another is refused.
* **Going full screen.** A view can ask for full screen only after you have clicked in it.

## What a View Can and Cannot Reach

* **A view runs in a locked frame with no origin of its own.** It cannot read OpenAlgo's cookies, pages or API, your account, or your other chats.
* **It loads only from the hosts its connector declared.** OpenAlgo's own address is never one of them: not by name, by port or by wildcard, and on this computer not under any of its names (`localhost`, `127.0.0.1` or `[::1]`).
* **It can never reach OpenAlgo's trading or account tools.** No view can place, modify or cancel an order, close a position or move money.
* **It cannot open popups or leave its page.** A view that tries is closed, and the card says so.
* **A connector on this computer** (a plain `http` address to this computer): its view may also load from and connect to the ports on this computer it declares, never OpenAlgo's own.
* **If the connector's address changes,** views it drew earlier stop reaching it.
* **A tool that only a view may call is never offered to the bot.**

## Limits

* At most 8 views in one reply. Past that, the bot is told the reply already shows 8. Each step of a drawing made in steps counts toward the 8.
* One call to a connector may send up to 200,000 characters, enough for a diagram of about a thousand Excalidraw elements in one call. A call past that is refused with its size and the limit, and the bot is told to send the work in parts. An approval card still shows a call exactly as it will be sent.
* At most 50 view pages and 400 views' data kept in one chat.
* A view's page may be up to 1.5 MB, and the data of one call up to 900 KB. A view that is too large is not shown, and the bot is told so.
* A view may declare at most 64 hosts in each list.

## For Connector Makers

OpenAlgo follows the MCP Apps extension (`io.modelcontextprotocol/ui`, version `2026-01-26`) and says so in `initialize`.

* A tool names its view in `_meta.ui.resourceUri` (a `ui://` address). The older flat `_meta["ui/resourceUri"]` is read too.
* The view is the `resources/read` answer for that address, with mime type `text/html;profile=mcp-app`, as text or a base64 blob. Its `_meta.ui.csp` declares `resourceDomains` and `connectDomains`. Hosts must be `https` or `wss` with a dot in the name; paths, quotes and a bare `*` are refused.
* `_meta.ui.visibility` decides who may call a tool: `model`, `app` or both.
* A view may send `tools/call`, `tools/list`, `resources/read` and `resources/list` for its own connector, plus `ui/open-link`, `ui/message`, `ui/request-display-mode`, size changes and `ui/notifications/request-teardown`.

See [Connector Guide for MCP Vendors](connector-guide-for-vendors.md) for getting a connector listed in OpenAlgo.

## Upgrading

Nothing to do. One column is added to the connectors table on start, connectors you already have show their views, and existing chats work as before.

## See Also

* [Connectors](connectors.md) for adding a connector and its per-tool permissions.
* [Bots](bots.md) for limiting a bot to some connectors.
* [Chat Apps](chat-apps.md) for what Telegram and WhatsApp replies carry instead.
