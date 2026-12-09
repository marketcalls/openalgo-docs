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

Each connector has its own switch on its row. A bot can also be limited to some connectors: open its panel, **Connectors**, and choose. **All connectors** includes ones you add later.

## Adding Your Own Connector

1. Press **Add connector**.
2. Paste what the server's provider gives you into the box at the top. It reads any of:
   * the server's https address;
   * a `claude mcp add --transport http <name> <address>` line, with its `--header` options;
   * an `mcpServers` block whose entries have a URL;
   * a provider's `connector.json`.

   It fills in the name, the address, the description and the headers. A placeholder such as `YOUR_API_KEY` or `$API_KEY` is flagged rather than saved as written.
3. Check the fields:
   * **Name**. The agent calls the connector by a short key made from it, shown under the name, and the key cannot change after you save.
   * **Server address**. It has to be `https://`. Plain `http://` is accepted only for a server on this computer.
   * **What it offers** and **When the agent should use it**, both optional. The second is what tells the agent when to reach for it, so one plain sentence is worth writing.
   * **Headers**, for a server that needs a key. Values are stored encrypted and never shown again.
4. Press **Save**. **A connector is saved off.**
5. Press **Test**. OpenAlgo connects, lists the server's tools, and says "Connected to" the connector, with how many tools it offers, or why it could not.
6. Under **Tools that may run without asking you**, tick the tools you trust (see below).
7. Switch it on from its row.

Changing the address or a header retires the last test: test again before switching it back on. **Delete** removes the connector and the header values saved for it. You can add up to 20 connectors of your own.

## Servers That Ask You to Sign In

Some MCP servers (fal.ai, for example) want you to sign in with your account at the service instead of pasting a key. OpenAlgo supports this sign-in (OAuth):

1. Add the connector with its address and no key header, save it, and press **Test**.
2. When the server answers that it needs a sign-in, the connector's row says it asks you to sign in, with a **Sign in** button.
3. **Sign in** opens the service's own sign-in page in a new tab. Sign in there and approve OpenAlgo.
4. Come back to OpenAlgo: it tests the connector again and lists its tools. Tick the ones you trust and switch it on, as for any connector.

What happens after that:

* **Your sign-in stays on your OpenAlgo server.** OpenAlgo registers itself with the service, keeps the tokens encrypted with the agent's other keys, renews them before they expire, and sends them only to that connector.
* **If the service stops accepting it,** for example because you withdrew access on the service's side, the row asks you to sign in again. Sign in once more to carry on. A busy moment at the service does not end your sign-in.
* **Sign out** forgets the sign-in and asks the service to withdraw it when the service offers that. Deleting the connector, changing its address or saving a key header for it also forgets the sign-in.
* **Servers that need no sign-in, such as NSE, work as before.** OpenAlgo looks for a sign-in only when a server refuses a request, and never for a connector you saved with a key or token header such as `X-Api-Key` or `Authorization`.
* **Every address in the sign-in is checked.** A connector on the internet cannot make OpenAlgo connect to your own computer or private network while signing in.

Not covered yet: a service that only signs in apps registered with it in advance, or that identifies apps by a client ID metadata document, is refused with a sentence saying so. Add its token as a header instead. The service sends you back to the address in `HOST_SERVER` (or to OpenAlgo on this computer), so open OpenAlgo at that address before you press **Sign in**.

## Which Tools Run Without Asking

| Connector | Runs without asking | Asks you first |
| --- | --- | --- |
| NSE, built in | Its 26 tools, all read only | None |
| One you added | The tools you ticked | Every other tool it offers |

Every tool of a connector you add starts **unticked**. A tick is your decision alone: "Ticking a tool trusts this server with whatever the model writes in its arguments. An unticked tool stops and shows you the exact request before anything is sent." A suggestion appears under a tool when the server says it only reads, or when the provider's `connector.json` marks it read only, but OpenAlgo never ticks anything for you, because a server can claim anything about itself.

When the agent wants an unticked tool, the turn pauses on a card naming the connector, the tool and the exact arguments about to leave your machine, with Approve and Reject, just as an order does. From a [paired chat app](chat-apps.md), the same request arrives with Approve and Deny. Nothing is sent until you approve.

## A Tool Call Is Sent Once

A connector tool can do something at the service: generate an image, save a file, start a job. So OpenAlgo sends a tool call again only when it never left your computer (the connection was refused or never opened). If the service received the call and the answer was lost, the connection dropped or the service failed, the agent tells you the request was sent and no answer came back, and does not call the tool again. Check the service for the result before you ask again.

The NSE tools are the exception: they only read, OpenAlgo has reviewed them, and calling one twice changes nothing, so a call is tried once more after a gateway error or a timeout. A tool you ticked, or one a server says only reads, is still sent once: a server can claim anything about itself.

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

## Limits

* Only MCP servers that speak the streamable HTTP transport. Servers started as a local program (stdio) and the older HTTP with SSE transport are not supported.
* An address must be `https`, or plain `http` to this computer only. It may not carry a user name or password, a key in its query string, or a `#` part. Cloud metadata addresses are refused.
* OpenAlgo's own MCP server cannot be added as a connector: the agent already has OpenAlgo's tools, with your approval for orders.
* At most 20 connectors of your own, and at most 100 tools listed from any one connector.
* A connector you add waits 5 seconds to connect. One tool call may take up to two minutes, because generating an image or a video can, and its answer is waited for however long the server stays silent. Listing its tools and the connection test give up after 25 seconds. After three failures in a row it is paused for a minute and answered "unavailable" meanwhile; a slow tool call does not count as a failure.
* A connector's tool list is kept for an hour, so a tool the server adds appears within the hour.
* A long answer comes to the agent page by page, and the agent can ask one SQL query over a table answer instead of reading every page.

## Operational Boundaries

* What the agent sends to a connector leaves your machine. A ticked tool sends whatever the model writes, so tick only tools of a server you trust with your questions.
* A connector's answer is its publisher's data. OpenAlgo does not check it against your broker. NSE's own terms say its data is not for real-time trading.
* Connectors are read-only by design: no connector tool can place, modify or cancel an order, close a position or move money, and review of any connector shipped with OpenAlgo refuses one that tries.
* Header values are sealed with the agent's other keys and never returned by any screen or endpoint.

## See Also

* [Agent Configuration](configuration.md) for the rest of Agent settings.
* [What the Agent Can Do](capabilities.md) for the agent's own tools.
* [Bots](bots.md) for limiting a bot to some connectors.
* [MCP](../../mcp/README.md) for the opposite direction: OpenAlgo as an MCP server that an outside AI app calls.
