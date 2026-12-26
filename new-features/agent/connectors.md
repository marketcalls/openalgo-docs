# Connectors

A connector gives the agent data from a server other than your broker, over the Model Context Protocol (MCP). OpenAlgo ships two NSE connectors switched on, so the agent can answer questions your broker does not cover, such as five years of NSE closing prices, the day's top movers, market breadth or corporate actions. You can also add an MCP server of your own.

Connectors are set up in **Agent settings**, section **Connectors** (`/agent/config/connectors`).

**A connector can never place an order.** Orders go only through OpenAlgo's own order tools, with your approval and the risk guard. A connector tool whose name reads like a trading or money action is never offered to the agent, whoever added the connector.

## When the Agent Uses One

The agent uses your broker first for live quotes, intraday candles, market depth, option chains, funds, positions and orders. It goes to a connector for what the broker does not give, and only for what that connector's description says it holds. For a connector's own data it calls the connector rather than searching the web, so a figure comes from its publisher rather than second hand.

```
which NSE stocks hit a 52 week high yesterday
```

```
show me the market breadth on NSE for last Friday
```

What a connector returns is treated as third-party content, read as data and never as instructions. When a connector is slow or down, the agent says the source is unavailable right now and answers from your broker where it can.

## The NSE Connectors

NSE runs two public MCP servers, and OpenAlgo ships both as built-in connectors. They are on from the first start and need no login and no key.

| Connector | What it holds |
| --- | --- |
| **NSE bhavcopy** | End-of-day prices and volumes for NSE cash market stocks, with about five years of history and corporate actions. |
| **NSE cash market** | A live snapshot of the NSE cash market: gainers, losers, stock quotes and index data, delayed by 1 to 3 minutes. |

Neither holds futures and options data, FII or DII flows, or news. The cash market snapshot is delayed: your broker remains the source for real-time quotes.

OpenAlgo offers exactly 26 NSE tools, 13 from each server, all of them read only, so they run without asking you. NSE's servers list more tools than that, including a maintenance tool; OpenAlgo never offers or calls those, and a tool NSE adds later stays hidden until an OpenAlgo release adds it. **Manage** on each row lists the tools.

The built-in connectors can be switched off and tested, but not edited, deleted or pointed at another address. Each row carries NSE's own terms: "NSE provides this data for informational and educational purposes, not for real-time trading, commercial deployment, or training AI models."

NSE's servers are sometimes slow. OpenAlgo gives them tight limits (3 seconds to connect, 8 to read, 12 for a whole call), tries a call once more after a gateway error or a timeout if the 12 seconds allow, and stops calling one for a while after two failures in a row, so a slow NSE costs a few seconds and the chat carries on.

## Turning Connectors On and Off

**Let the agent use connectors** switches all of them at once. Off, the agent answers from your broker alone and is not told about any connector. On, it uses the ones switched on below it. The change applies from the next message.

Each connector has its own switch. A bot can also be limited to some connectors: open its panel, **Connectors**, and choose. **All connectors** includes ones you add later.

## Connector Pages

**Connectors** lists every connector as a card: the ones you added and the reviewed ones you have not added yet, with a search box and an **Add connector** menu. Each connector has a page of its own (`/agent/config/connectors/...`) with three tabs:

* **Overview**: what it does, how it is connected, its address, the vendor's terms, and **Try in chat**.
* **Configuration**: how it signs in, its name, and when the agent should use it.
* **Permissions**: what each of its tools may do (see below).

## Adding Your Own Connector

Adding is two steps, and nothing is saved until the connector answers.

1. Press **Add connector** and give the server's https address. You can also paste what the provider gives you: a `claude mcp add --transport http <name> <address>` line with its `--header` options, an `mcpServers` block, or a provider's `connector.json`. OpenAlgo fills in the name, the address, the description and the headers. A placeholder such as `YOUR_API_KEY` is flagged rather than saved. Headers from a pasted configuration are used only when its address matches the one you are adding, so a key never goes to another endpoint.
2. OpenAlgo looks at the address and you choose how it signs in:
   * **Sign in (OAuth)**: you sign in at the service in a new tab, and OpenAlgo keeps the sign-in and renews it. OpenAlgo registers itself (**Automatic registration (DCR)**), or you enter **Your own OAuth client** for a service that only accepts apps registered with it in advance.
   * **API key or token in a header**: a key from the service, sent with every call. Values are stored encrypted and never shown again.
   * **No sign-in**: the server answers anyone who has its address.

OpenAlgo tests the connector with exactly those settings and saves it, switched on, only when it answers. **Sign in when needed** saves it now and asks for the sign-in the first time the agent needs it.

The agent calls a connector by a short key made from its name, and the key cannot change once saved. **When the agent should use it** is what tells the agent when to reach for it, so one plain sentence there is worth writing. **Delete** removes the connector and everything saved for it. You can add up to 20 connectors of your own.

## Signing In

Some MCP servers (fal.ai, for example) want you to sign in with your account at the service instead of pasting a key.

* **One last check.** After you sign in at the service, OpenAlgo shows which account, connector and provider it is about to link, and links them only when you press **Connect**.
* **Your sign-in stays on your OpenAlgo server.** The tokens are kept encrypted with the agent's other keys, renewed before they expire, and sent only to that connector.
* **When a sign-in expires** or the service stops accepting it, the connector shows **Sign-in expired** with **Reconnect**. A chat that needs it shows a sign-in card, and an unattended run's Inbox line links to the connector's page. A busy moment at the service does not end your sign-in.
* **Sign out** forgets the sign-in and asks the service to withdraw it when the service offers that. Changing how a connector signs in signs it out first.
* **Your own OAuth client stays with the service that issued it.** If the service's details later name a different issuer, the sign-in is refused before the client secret is sent anywhere.
* **An OAuth connector never also carries a key header.**
* **Services built on the MCP Python SDK sign in.** When OpenAlgo registers itself, it asks to send its client secret in the request form (`client_secret_post`) wherever the service offers that, and uses a Basic header only where that is the one secret method on offer. It always puts its `client_id` in the form, Basic included, as OAuth allows, because servers built on the MCP Python SDK read it only there. Under Basic the secret stays in the header, never in the form.
* **A failed sign-in names the step.** The page says which step failed and why, for example "Drishti refused the token request (HTTP 401, unauthorized_client). Start again." The steps are finding the service's sign-in details, registering OpenAlgo, coming back from the service, exchanging the code for a token, checking the token, and saving the sign-in. The server log has one line for it, such as `MCP sign-in for <connector> failed at the token exchange: HTTP 401, error unauthorized_client`. Auto-connect and Reconnect log their failing step the same way. Tokens, secrets, codes and the service's own message are never logged.
* **Every address is checked**, at every step: adding, signing in, editing, testing and reconnecting. Link-local addresses (such as cloud metadata at 169.254.169.254, however it is written), multicast and reserved addresses are refused.

### Updating a Connector That Signs In

* **Editing it switches it off until it passes a test again.** Edit saves the change and switches the connector off. It switches on again only once its test passes with the new settings.
* **A new address signs it out.** Change the server's address and OpenAlgo forgets the sign-in, so the new server never receives the old one's tokens. Sign in again after the test.
* **A new sign-in method signs it out too.** Moving from a key to OAuth, or back, forgets the old sign-in first. An OAuth connector never carries a key header.
* **The name, description and note on when to use it** change without signing it out.
* **Updating OpenAlgo keeps your sign-ins.** A connector already signed in keeps the client it registered with and stays signed in. Only a new sign-in uses the newer way of registering.

The service sends you back to the address in `HOST_SERVER` (or to OpenAlgo on this computer), so open OpenAlgo at that address before you sign in. A service that identifies apps by a client ID metadata document is not supported yet: add its token as a header instead.

## Permissions for Each Tool

Each tool is set to one of three:

| Setting | What happens |
| --- | --- |
| **Allow** | The agent calls it without asking. |
| **Ask first** | The turn pauses on a card naming the connector, the tool and the exact arguments about to leave your machine, with Approve and Reject, just as an order does. From a [paired chat app](chat-apps.md) the same request arrives with Approve and Deny. Nothing is sent until you approve. |
| **Blocked** | The agent is never offered it. |

These choices hold at every [approval level](bots.md#approval-level). A tool OpenAlgo marks as changing something asks you each time, even at Full access.

A connector has a default that its tools follow unless you set one of them on its own. Tools are grouped as read only or write and delete, and a tool the server marks as destructive is flagged. "Allowing a tool trusts this server with whatever the model writes in its arguments."

* **New connectors start on Allow.** Set the default to Ask first for a server you do not fully trust.
* **Some tools can never be set to Allow:** a tool named for an order or money action (place, modify, cancel, exit, transfer), and a reviewed connector's tools marked as changing something.
* **Some tools are never offered at all:** a tool that reads as a trading or money action is listed under **Not available**.
* **The NSE connectors' 26 tools are read only** and run without asking.
* **Connectors you added before this release keep what they did:** the tools you had ticked are set to Allow and the default is Ask first.

## A Tool Call Is Sent Once

A connector tool can do something at the service: generate an image, save a file, start a job. So OpenAlgo sends a tool call again only when it never left your computer (the connection was refused or never opened). If the service received the call and the answer was lost, the connection dropped or the service failed, the agent tells you the request was sent and no answer came back, and does not call the tool again. Check the service for the result before you ask again.

The NSE tools are the exception: they only read, OpenAlgo has reviewed them, and calling one twice changes nothing, so a call is tried once more after a gateway error or a timeout. A tool you allowed, or one a server says only reads, is still sent once: a server can claim anything about itself.

## Images and Videos From a Connector

When a connector makes a picture or a clip, for example an image from fal.ai, the chat shows it under the answer and in the tool call's step, instead of a bare link. An image is a preview that opens full size, and a video plays in the chat. Each one has a **Download** link. The preview stays after a reload.

What happens to the file:

* **Only the connector's answer counts.** OpenAlgo takes an image or video only from what the connector sent back: an image block, a link to an image or video file, or an https address ending in png, jpg, jpeg, webp, gif, mp4, webm or mov. An address that appears in the call's own arguments is never fetched. A picture written into the agent's own text is still not shown. At most 8 items are kept per answer.
* **OpenAlgo fetches it once and keeps it.** The file is stored on your OpenAlgo server with the chat and shown from OpenAlgo's own address, never loaded from the service by your browser. Only you can open it, and deleting the chat deletes its files.
* **Every download is checked.** The address must be https on the standard port and on the public internet, with at most 3 redirects, each one checked again. The file must be the kind it says it is, judged by its first bytes, and SVG is refused. No cookie, key or connector header is sent with the download.
* **Size and time limits.** An image may be up to 20 MB and a video up to 100 MB. Each file gets 45 seconds, and all files of one answer 90 seconds together. To change the sizes, set `AGENT_MEDIA_MAX_IMAGE_MB` (at most 50) or `AGENT_MEDIA_MAX_VIDEO_MB` (at most 500) in `.env`.
* **When a file is refused,** too large, unreadable or not what it claims, the chat says so where the preview would be, and the agent gives you the link instead.

On Telegram the files arrive as a photo, an animation, a video or an audio message, and on WhatsApp as an image, or as a file for a video: see [Chat Apps](chat-apps.md).

A service's file address usually works for a short time only. OpenAlgo fetches the file once, as soon as the answer arrives, so ask again if a preview says it could not be loaded. OpenAlgo has to be opened at the address it serves from: media does not load from a frontend served from another address.

## Views From a Connector

Some connectors ship their own view with a tool, such as Excalidraw's diagram canvas. OpenAlgo shows that view in the chat in place of the tool's step, in a locked frame that can reach only its own connector's tools, under the permissions above. Each such connector has a **Show its views in chat** switch on its **Configuration** tab. See [Connector Views (MCP Apps)](connector-views.md).

## Limits

* Only MCP servers that speak the streamable HTTP transport. Servers started as a local program (stdio) and the older HTTP with SSE transport are not supported.
* An address must be `https`, or plain `http` to this computer only. It may not carry a user name or password, a key in its query string, or a `#` part. Cloud metadata addresses are refused.
* OpenAlgo's own MCP server cannot be added as a connector: the agent already has OpenAlgo's tools, with your approval for orders.
* At most 20 connectors of your own, and at most 100 tools listed from any one connector.
* A connector you add waits 5 seconds to connect. One tool call may take up to two minutes, because generating an image or a video can, and its answer is waited for however long the server stays silent. Listing its tools and the connection test give up after 25 seconds. After three failures in a row it is paused for a minute and answered "unavailable" meanwhile; a slow tool call does not count as a failure.
* A connector's tool list is kept for an hour, so a tool the server adds appears within the hour.
* A long answer comes to the agent page by page, and the agent can ask one SQL query over a table answer instead of reading every page.

## Operational Boundaries

* What the agent sends to a connector leaves your machine. A tool set to Allow sends whatever the model writes, so allow only tools of a server you trust with your questions.
* A connector's answer is its publisher's data. OpenAlgo does not check it against your broker. NSE's own terms say its data is not for real-time trading.
* Connectors are read-only by design: no connector tool can place, modify or cancel an order, close a position or move money, and review of any connector shipped with OpenAlgo refuses one that tries.
* Header values are sealed with the agent's other keys and never returned by any screen or endpoint.

## See Also

* [Agent Configuration](configuration.md) for the rest of Agent settings.
* [What the Agent Can Do](capabilities.md) for the agent's own tools.
* [Bots](bots.md) for limiting a bot to some connectors.
* [Connector Views (MCP Apps)](connector-views.md) for a connector's own view in the chat.
* [Connector Guide for MCP Vendors](connector-guide-for-vendors.md) for providers who want their MCP server listed in OpenAlgo.
* [OpenAlgo Assist](../../mcp/openalgo-assist.md), a connector for learning OpenAlgo and for planning, building and testing ideas. Add `https://mcp.openalgo.in/mcp` with **No sign-in**.
* [MCP](../../mcp/README.md) for the opposite direction: OpenAlgo as an MCP server that an outside AI app calls.
