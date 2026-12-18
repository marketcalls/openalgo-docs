# What the Agent Can Do

The agent is not a chat window bolted onto OpenAlgo. It reaches the same service layer the rest of the platform uses, through a fixed set of tools that fetch their own data. The model decides which tool to call and what to ask it for; it does not supply prices, strikes, expiries or candles. A contract it cannot resolve against the instrument master is refused rather than guessed.

There are 24 toolkits holding 74 tools. Which of them a turn is offered is decided before the model sees anything, by the surface it runs on, by three switches (trading, web search and connectors) and by the bot the chat belongs to. A withheld tool is absent from the request entirely, so it cannot be called and cannot be talked into being called.

| Surface | Tools offered with trading, web search and connectors on | With trading off |
| --- | --- | --- |
| `/agent`, the full page | 64 | 57 |
| `/trading`, the chart panel | the page's tools, plus ten chart tools | the same, without the order tools |

The chart panel is offered every toolkit the page is, so a question asked beside the chart gets the whole agent, plus ten chart tools the page does not have. A [bot](bots.md) can narrow the list further, and a connector whose tools need your approval adds one more tool, `request_mcp_action`.

An API model is shown a core set of these tools in full and can open the rest on demand, which keeps each request small. Engines (Claude Code and Codex) get the same toolkits through a bridge: Claude Code is sent the tools most questions call first in full, the options tools among them on the chat page and the tools that read and mark the chart on the panel, and looks the rest up by name. A first call made before a model has read a tool's details shows as a grey step, "Loaded the tool's details": nothing ran, and the model calls again (see [Options Questions and a Tool's First Call](configuration.md#options-questions-and-a-tools-first-call)).

## Market Data and Instruments

Symbol resolution comes first, because every other tool treats a symbol and exchange pair as an exact contract identity. `search_symbols` turns a name or a fragment into listed OpenAlgo symbols. `get_symbol` confirms one contract and returns the lot size, tick size and freeze quantity. `get_expiry_dates` lists the live expiries for an underlying, and it is the only sanctioned source for the date segment of a derivative symbol. A lookup that finds nothing comes back with near matches rather than "not found", so the model corrects itself instead of telling you your instrument does not exist.

For raw numbers there is `get_quote`, `get_quotes` (up to 50 instruments in one call), `get_depth` and `get_intervals`. An index is quoted on an index exchange, so a request for NIFTY on NSE is checked against the symbol database and moved to `NSE_INDEX` when that is what actually resolves. The correction is data driven and only ever moves towards an index exchange.

**A bare underlying reads its near month.** On MCX, NFO, BFO and CDS, a name that is an underlying rather than a contract, as in "quote of CRUDEOIL" or "depth of NIFTY" on NFO, is read as its nearest unexpired future, and the card and the answer say so: "CRUDEOIL, near month: CRUDEOIL19DEC26FUT". It is never taken for a spot price. A full contract symbol is read as given, and NIFTY on `NSE_INDEX` stays the index. The instrument card and the indicator tools read a bare name the same way. On its expiry day the contract is still the near month, marked "(expires today)", until its session closes (15:30 for index derivatives, the evening close on MCX); after the close the next contract is read. The day is India's, whatever the computer's time zone. When the instruments of that exchange are not downloaded yet, the answer says "Master contracts not ready" and how to load them, instead of calling the name unknown.

The answer to "what is RELIANCE at" is `show_instrument`, which draws a full instrument card: the last traded price and the move against the previous close, the day's open, high, low and volume, an intraday price and volume chart, the 52 week range with how far below the high it sits, the top of the order book on both sides, and your own quantity, average price and unrealised profit or loss when you hold it. Every figure is a service call. The card carries no fundamentals, because your broker supplies none: there is no price/earnings ratio, market capitalisation, earnings per share or dividend yield tile, and an absent tile is treated as more honest than a placeholder. With web search on, the agent can read such figures from a web page and says which page they came from.

Buy and Sell buttons sit at the foot of the card on a tradable instrument, while trading is on. They write an order request into the message box and place nothing: the card itself says nothing is ordered until you send it and approve it. They are absent on an index card, which is quote only, and absent wherever trading is off.

## Charts and History

`get_history` computes its summary over every row the service returned and then returns a bounded tail of at most 200 candles, saying how many older ones it dropped. Handing a month of minute bars to a model would spend the whole context answering a question about the last few.

`plot_price_chart` draws a price chart in the conversation using `openalgo-charts` 2.7.5, the same engine `/trading` renders with. The tool fetches the candles itself, so the chart cannot show a bar the platform did not return, and the series never passes through the model's context: you get the chart and the answer gets one line of summary. Both tools can read the broker (`api`) or the local Historify store (`db`).

## Options Analytics

`get_option_chain` returns a window of five strikes each side of ATM by default, up to 100, and asking for every listed strike has to be spelled out. With Greeks requested it inverts implied volatility and prices delta, gamma, theta and vega in one Black-76 pass off a forward derived from the ATM call and put by put-call parity, not off spot, because Indian index futures carry a premium and pricing a chain off the spot last trade biases every delta. `get_option_symbol`, `get_option_greeks` and `get_synthetic_future` cover single contracts and the synthetic.

The agent uses Plotly for the OI, gamma-exposure and volatility-surface visualizations. Combined premium uses the platform chart engine, so studies can run on its primary series:

* `plot_open_interest`, call and put open interest by strike with the put-call ratio. Default 15 strikes each side, maximum 100.
* `plot_gamma_exposure`, net gamma exposure by strike. It prices the Greeks of every listed strike around ATM, so it is slow and is worth asking for only when it is the question.
* `plot_volatility_surface`, a 3D implied volatility surface. At most eight expiries, eight strikes each side by default, 25 at most.
* `plot_combined_premium`, several option legs summed over time.

The combined premium is two different series behind one tool. Name no legs and you get the rolling ATM straddle, where the strike is recomputed from the underlying close on every candle. Name contracts and you get those exact contracts with the strikes held constant, which becomes a directional position as spot moves away. The card says which one it drew. The series is built from closes and drawn as a line on purpose: a combined high is not the sum of the legs' highs, because the legs move against each other and adding them invents a peak that never traded.

`plot_payoff` draws the payoff diagram of an option structure at expiry, from at most eight legs you name, or from your own open positions when you ask for those by name (a bot needs its account tools for that). A call with neither is refused rather than guessed. It uses the same payoff maths and the same chart as `/strategybuilder`. The card reports maximum profit, maximum loss, the breakevens, and a scenario table at expiry and at T+0. An unbounded loss is rendered as the words "Unlimited loss", because a number there would be a lie about the risk. Cash equity is not on the curve, and the card says so when you hold shares in the same underlying, since a covered call charted without its shares looks like a naked short call.

## Technical Indicators, and the Two Catalogues

This is the part most worth reading twice, because two different indicator libraries are in play and their names only partly overlap.

**The chart draws.** `/trading` renders indicators from `openalgo-charts` 2.7.5, a JavaScript catalogue of **113** built-in indicators. The generated catalogue in the platform repository is the source of truth.

**The agent computes.** The indicator tools calculate values with `openalgo.ta` from the pinned `openalgo` 2.4.1 SDK, a Rust-backed Python library of **128** indicators: 20 trend, 19 oscillators, 18 TA-Lib extras, 17 volume, 16 volatility, 13 utility, 9 momentum, 9 statistical, 7 hybrid.

**The two catalogues overlap only partly.** AlphaTrend and HalfTrend can be drawn on the chart and never tabulated. `adxr` and `beta` can be tabulated and never drawn. A name missing from one list says nothing about the other, and the agent is told to consult the right catalogue before concluding an indicator is unavailable.

The two catalogues also name some shared ideas differently, so the overlap of ids understates the overlap of concepts. Bollinger Bands is `bbands` in the Python library and `bollinger` on the chart, and Connors RSI is `crsi` in one and `connors-rsi` in the other. If a name is rejected, ask for the other catalogue's spelling before assuming the indicator is missing.

Five tools cover the computing side. `list_indicators` and `describe_indicator` search the catalogue by intent as well as by name, so "bollinger", "trend strength" and "money flow" find `bbands`, `adx` and `mfi`. `compute_indicator` runs one indicator over real candles it fetches itself. `compute_indicators_batch` runs up to eight on one shared candle fetch, so the values line up bar for bar and the broker sees one history request instead of eight. `scan_symbols` screens up to fifteen instruments for a single condition.

Warm-up is padded automatically, which is why asking for the last ten values of `beta` returns numbers rather than ten nulls: it needs 253 bars before its first finite value, `lrslope` needs 101, `crsi` 100 and `adxr` 41. At most 120 values come back per output.

The scan condition grammar is a fixed parser, not an expression evaluator. It accepts a comparison of one output against a number, such as `rsi < 30` or `adx > 25`, or a cross between two outputs of the same indicator, such as `crossover(macd_line, signal_line)`. There is no arithmetic, no `and`, no `or`, and no function other than `crossover`, `crossunder` and `cross`.

## The Chart Surface

Ten tools exist only on the `/trading` panel. The panel reports the chart's symbol, exchange, interval, viewport, indicators and your own drawings with every message, read fresh at send time rather than captured when the panel opened, so no tool here takes a symbol, an exchange, an interval or a date.

* `read_chart` reports what is on screen, including your drawings with their anchors and the exact indicator settings. It fetches nothing.
* `analyse_chart` reports trend, structure and momentum from one candle fetch: the swing sequence, the slope of the fitted rails, the period range, and RSI, MACD, ADX and ATR from the same bars. 60 to 1500 candles, 300 by default.
* `find_patterns` searches for both kinds and marks every hit on the chart. Candlestick: doji, marubozu, spinning top, hammer, inverted hammer, hanging man, shooting star, bullish and bearish engulfing, harami, tweezer top and bottom, piercing line, dark cloud cover, morning and evening star, three white soldiers, three black crows, inside and outside bars. Chart: double top and bottom, head and shoulders and its inverse, ascending, descending and symmetrical triangles, and ranges.
* `draw_levels`, `draw_trendline` and `draw_zone` put support and resistance, rails and demand, supply or consolidation zones on the canvas.
* `list_chart_indicators`, `add_chart_indicator` and `remove_chart_indicator` manage the chart's own indicators.
* `clear_drawings` removes the agent's markup.

Provenance is stricter here than anywhere else in the product, because a level drawn on a chart reads as a fact about the market. No tool accepts a price. Every number reaching the canvas is computed from candles the server fetched. A caption is the one string the model does put on the canvas, so every digit is stripped out of it, along with every character outside letters, spaces and a little punctuation, and what is left is capped at 48 characters. A label can therefore name a zone and cannot state a level.

Everything drawn goes into one of four named groups: `levels`, `trendline`, `zone` and `patterns`. A draw replaces its group rather than stacking a second set on the first, and a clear removes only shapes under the agent's own id prefix. Your own drawings are never touched.

The panel runs the built-in bot on the bot's own model, or on the default model while it has none, engines included, within the bot's tools, connectors, skills and switches. Its model menu, beside its composer, is the Agent page's, with engines and the same Thinking row. Engines read the chart and draw on it as an API model does, with every drawing command checked on the server first. What the chart shows reaches every model as data, never as an instruction. On a vision-capable model the composer can attach a screenshot of the chart. [Agent by Example](examples.md) covers opening the panel and the starter chips above its composer.

If you have written your own chart indicators, they load in the browser at runtime from `strategies/indicators/` and cannot appear in `list_chart_indicators`. `add_chart_indicator` passes an unrecognised id through anyway and the chart accepts or ignores it, so a name absent from the list is worth trying.

## Live Streaming

`stream_quotes` opens a live card for a list of instruments in `LTP`, `Quote` (the default) or `Depth` mode. At most 12 instruments, or 4 in Depth mode, and anything past the cap is dropped rather than refused. `stream_combo` opens a card showing one derived value recomputed on every tick of its legs: a straddle by default, or a strangle, call or put spread, call or put ratio, the synthetic future, or the basis. Expiry can be `current_week`, `next_week`, `current_month`, `next_month` or an exact date, and the result names the date and strike it actually resolved.

Neither tool streams anything itself. Both resolve the instruments against the instrument master, seed a snapshot so the card renders complete on first paint, and hand the subscription to the market data manager the browser already runs. A symbol that does not resolve is named back and left off the card, because a subscription that never ticks looks exactly like a dead feed. Each row shows where its value came from and how old the last tick is, and the card carries the trading session so it can say the market is closed rather than showing a still price as though it were live.

The legs of a combo are pinned when they are resolved. If spot later moves to a different strike, the card says so rather than quietly relabelling itself as a different straddle while you are watching it.

Every instrument on a card is a live subscription held for as long as the message is on screen, and a conversation accumulates messages. That is what the caps are for.

## Cards on Real Data

Ask for a summary card, a table, a small chart or a list with sections you can open, and the bot draws a card in the chat. The bot lays the card out; OpenAlgo supplies the numbers.

* **Cards read real data.** A card reads its figures from OpenAlgo itself: quotes, candles, option chains and Greeks, combined premium, OI by strike, positions, holdings, the order and trade books, funds, symbol search, and a connector's read-only tools set to Allow. The bot does not type the numbers.
* **Your account right after an order.** Positions, holdings, funds, the order and trade books, and a payoff on your open positions read the account again after any order, from the agent, the trading pages, the API or a broker fill. A card asked for straight after an order shows that order. Quotes and other market cards are unaffected by orders.
* **Pickers that redraw.** A card can carry a timeframe or candle-size picker. Picking a value reads again and redraws the card, with no new answer from the bot, and your pick is still there after a reload. A chart period of 1D or 5D reads the last 1 or 5 trading sessions, so 1D on a weekend shows Friday.
* **Live figures.** LTP, quote fields and depth on a card tick off the market data feed every second. A card follows at most 25 instruments, and a chat at most 50; a card off screen stops reading until you scroll back to it.
* **Market cards inside a card** take symbols, never prices: candles, a payoff (of legs or of your open positions), live quotes, depth, a live table and a live combined premium.
* **Where the numbers came from.** Every card ends with a Sources line naming the reads behind its figures. Figures the bot wrote into the card itself are labelled "Numbers typed by the assistant". A read that failed says so on the Sources line (refused, switched off for this bot, no data, rate limited) instead of a guessed number; after a passing failure the card keeps its last good figures, marked stale. A card that cannot be drawn says "This view could not be drawn. Ask again to redraw it."
* **Cards from a web search.** When the bot searched the web or opened a page in the same turn, it can draw what it found as a card, a shareholding donut or a market cap comparison for example. Figures from a page are cited with that page; figures you gave the bot, or that it worked out, are labelled "Numbers typed by the assistant". A price, a candle and anything worked out from them, traded volume, open interest, Greeks and your own account figures are always read from data, never typed. The figures are labelled "From the web" with the sites, and the pages are listed by site, title and full address. A card never loads a page or its icon; a page opens in a new tab only when you click it. A card can cite only pages the bot's web search returned or opened in that turn, never a local or private address.
* **Numbers the Indian way.** Figures are grouped in lakhs and crores (12,34,567.80), in rupees, and compact amounts are written in lakh and crore. A price drawn as a line or an area is green when the last price is at or above its reference (the previous session's close on an intraday chart) and red below.
* **Buttons only fill your box.** A card's button can put a question in the box you type in, or fill an order request there, such as "Buy 65 units of NIFTY30DEC2624000CE on NFO at market." Nothing is sent or placed until you send it, and every order still waits for your approval.
* **The bot's switches apply.** A bot with its account tools off shows no positions in its cards, and a connector tool set to Ask first or Blocked is never read by a card.
* **Themes.** Cards follow the light or dark theme, switch the moment you toggle it, and are dark in Analyzer mode.

### Data Tools Draw Their Own Card

Ask for a quote, several quotes, the depth, your funds, positions, holdings or orders, and the answer shows a card of them (once per answer for the same read) instead of the numbers retyped as a table:

* a quote card, with the change, the day's range, open, high, low and close, bid and ask, volume and OI;
* a watchlist for several quotes, with change chips, day range bars and a trend line of the last traded session;
* a depth ladder, with bids and asks, the spread and the imbalance;
* funds, positions, holdings and the order book, with totals.

The quote, watchlist and depth cards have a **Go live** button, which swaps in the live card for the same instrument and exchange. A price history is drawn as a chart. This works on MCX contracts such as CRUDEOIL, GOLDM, SILVERM and NATURALGAS too, and a bare underlying reads its [near month](#market-data-and-instruments).

A table in an answer right-aligns its figures, colours a change column green or red by sign, lists the pages the answer linked as its sources, and has **Copy** and **CSV** buttons. On a narrow screen its rows stack into labelled blocks instead of scrolling sideways.

### At Most Four Charts an Answer

An answer draws at most four charts. A scan that reads many symbols draws four, and the answer says the rest are left out. The cap is the same on Claude Code and Codex as on API models, and a reload shows the same four.

## Account and Books

Seven read-only tools answer "what do I have and what did I do": funds, positions, holdings, the order book, the trade book, one open position, and one order's status. They are offered on every surface. None of them mutates anything, so none pauses for approval.

Every result carries a mode of `live` or `analyze`, read at call time from the same platform toggle the services themselves consult, so a sandbox balance is never reported as a live one. An empty book is an answer rather than a failure: if you hold nothing, you are told you hold nothing.

## Research on the Web

`web_search` returns titles, URLs and snippets. `web_research` returns a synthesised answer with the citations behind it. `web_fetch` reads one page as text, tables included, and accepts only an address you wrote in your message, one a `web_search` in the same turn returned, or a screener.in company page whose symbol is a word of your message; a private or local address is refused. They are separate tools so that one third-party summary cannot enter the conversation wearing the authority of primary sources. Which provider answers each of them, the keys they need and the per-turn and daily budgets are set on [Agent Configuration](configuration.md).

Web search is **on** by default and is switched off per conversation from the plus menu in the composer. Off is not a preference: the three tools are not built into the request at all, and the line under the composer says web search is off for this conversation.

The query the model asked for never reaches a provider. The outgoing query is constructed so that every token in it is provably a substring of your own message for that turn; when nothing survives, your message is sent verbatim; when there is no operator message to build from, the search is refused. Results come back labelled as third-party content, lower trust than platform data, and the answer cites real links.

### Where Company Figures Come From

{% hint style="warning" %}
**Not merged yet.** The list below, from BSE onwards, and the rules under it come with the chart fixes planned for 2.0.4.3. Today the bot reads your [preferred sources](configuration.md#web-search) in order (screener.in, scanx.trade and tickertape.in by default), opens a screener.in company page directly from its NSE symbol, searches the open web only when none of them has the page and says so, and names the page and the date each figure came from. This note goes when the fixes merge.
{% endhint %}

For a company's figures (market cap, P/E, results, shareholding, ratios), every model reads the same list of sources, in the same order, whether it is an API model or an engine with its own web tools (Claude Code, Codex, OpenCode, Antigravity):

1. **screener.in**, the company's page (`screener.in/company/<NSE symbol>/`), read directly with no search first.
2. **BSE**, its quote page or the filings (PDFs). BSE comes before NSE because NSE's pages rarely answer a request that does not come from a browser.
3. **NSE**, its quote page or the filings.
4. **The company's investor pages** or annual report, for reported results.
5. **Aggregators**: Trendlyne, Tickertape, Moneycontrol and Value Research. Your other preferred sources (scanx.trade by default) come first among them.

The rules that go with the list:

* **Dated figures only.** The bot moves to the next source when a page cannot be read, does not have the company or the figure, shows no date, or holds a price-based figure (market cap, P/E) that is not today's. It says in one line which source it used and why.
* **When sources disagree.** If two sources differ by more than 2% on market cap, or at all on a reported result, the bot says they differ and gives the exchange's figure.
* **Never from news.** News, blogs, LinkedIn and Wikipedia are never the source of a figure.
* **Search only for a page it cannot name.** The bot opens the page it knows first and searches only when it has to.
* **Comparisons are drawn.** A figure compared across three or more companies or periods is drawn as a chart beside its table, even unasked, with the pages it came from on the Sources line.

screener.in leads the list only while it is in **Preferred sources for company figures** on [Agent Configuration](configuration.md#web-search). Take it out and the list starts at BSE.

## Generated Code

The agent writes OpenAlgo Python in the conversation, in a code block you can copy in one press. Three tools put generated work on disk:

* `save_python_strategy` writes into `strategies/scripts/`, the directory `/python` reads. It **writes a file and stops**: it never starts a strategy, never schedules one and never registers one for automatic start, because a hosted strategy runs as a subprocess with your decrypted API key. Starting it stays a separate, explicit action on `/python`. The source is refused, with the problem named so the model can correct itself, if it does not parse, if it hardcodes a credential, or if it does not read `OPENALGO_API_KEY` and `HOST_SERVER` from the environment (and `WEBSOCKET_URL` too, when it streams). `list_python_strategies` reports what is already there so a generated file does not collide with one you have.
* `save_flow` validates workflow JSON against the same validator the `/flow` import endpoint uses, and imports a valid one as an **inactive** workflow. An invalid workflow is never saved, and the toolkit can neither activate nor execute one. `validate_flow` checks without saving.
* `save_openscript` saves an OpenScript study or strategy to `strategies/openscript/`, and pauses for your approval first. `list_openscripts` lists what is there.

All three are offered on the chat page and in the chart panel.

## Orders, and the Approval Pause

Trading is **off by default**. Read this section before switching it on.

Seven order tools exist: `place_order`, `place_smart_order`, `modify_order`, `cancel_order`, `cancel_all_orders`, `close_position` and `close_all_positions`. They are offered on the chat page, on the chart panel and in [chat apps](chat-apps.md) while trading is on, and to the voice agent only when its own order switch is on too. A [bot](bots.md) reaches them only when its own **May place orders** switch is on: off for a bot you make until you turn it on, on for the built-in bot until you turn it off.

Every one of them is a human-in-the-loop tool. The run **pauses** on the call and shows a panel reading "This turn is waiting for your approval.", naming the tool and listing its exact arguments. Nothing is sent until you press Approve. Reject ends the call. The pause is enforced by construction rather than by prompt wording: the toolkit refuses to build at all if a tool it registers is not on the confirmation list.

Approval is not the last gate. After you approve, a risk guard runs inside the tool body, before the broker is touched. It reads no prompt, so nothing said in the conversation, in a symbol name or in an earlier tool result can change its verdict. Its checks run in a fixed order: the kill switch, whether trading is enabled, analyzer mode if you have required it, the symbol, the exchange, the product, the quantity, the session order cap, a duplicate-order window, the notional and limit-price deviation, and affordability against available funds. A refusal comes back as the tool's result, so the model reports the reason instead of retrying a rejection as though it were a transient fault.

The shipped limits are 20 orders a session, 10,000 units an order, INR 500,000 of notional an order, 5 percent maximum limit-price deviation, a 10 second duplicate window, and 100 percent funds utilisation. Account-wide destructive operations are **off**, which is why `cancel_all_orders` and `close_all_positions` refuse outright until you turn them on: the refusal is the intended answer, and the agent is told to offer to cancel the specific orders instead.

Where an approved order lands is decided by your settings, never by the model:

* In **live mode** it goes to your real broker with real money. The config page states exactly that, in a red alert, whenever trading is on and the instance is live.
* In **analyzer mode** it goes to the sandbox instead, and the panel says so.
* A bot with **Trade on paper** on sends its orders, and its account reads, to the sandbox whatever the platform's mode.

The kill switch at the head of that check order has two forms, and the second one needs no browser. Besides the stored setting, the guard refuses every order while a **kill-switch file** exists, `agent_kill_switch` in the repository root by default. Create it from a shell and the agent stops trading on the next call; delete it and trading resumes. Nothing else is affected, so reading, charting and analysis carry on.

Orders the agent places carry the strategy name `OpenAlgo Agent`, so they are identifiable in the order book alongside anything else you run. Every mutating call writes two rows to an append-only audit table in the instance's own database, one before the service is called and one after, plus a row for each approve or reject. Two rows rather than one, because an attempt with no matching result is how a call that hung becomes visible. Deleting the conversation does not delete them: they are a trade record and they outlive the conversation the trade was typed into.

**The chart panel follows the same switch.** With trading on, an order you ask for in the panel stops on the same approval card as on the chat page, and the panel's empty state says "Orders you ask for wait for your approval here before they are placed." With trading off it says "Trading is off in the agent settings, so it places no orders.", and the order tools are not built into its requests at all.

## Beyond a Single Answer

A chat on `/agent`, and the panel on `/trading`, have more tools than the market and the account:

* **A question card.** `ask_trader` puts up to six questions to you as a card, each with likely answers as buttons and room for your own words. Your answer is your next message. Claude Code and Codex ask with the same card: the engine ends its turn on the question, and your answer arrives as your next message in the same session.
* **A switch card.** When a switch of yours keeps off what you asked for, `show_setting` draws a card that names the switch and where it is, with a button to that settings page. It changes nothing itself; see [Trading](configuration.md#trading).
* **Skills.** `get_skill_instructions` and `get_skill_reference` read a skill the bot has on, such as OpenScript or Flow. For a skill that is off, `show_skill_setting` draws the switch card with a button to the bot's Skills page; it never turns a skill on. A bot with no skill on is offered neither reading tool. See [Skills](skills.md).
* **Memory and skills.** `memory_update` keeps a fact you ask the bot to remember, `memory_search` searches its past chats and its memory, `skill_manage` keeps a how-to for a kind of task, and `profile_update` changes the bot's name or one-line description when you ask. See [Bots](bots.md).
* **Coming back later.** `check_back`, `watch_price` and `watch_order` bring the bot back to the chat at a time, at a price or when an order ends. See [Watches and Check-backs](watches.md).
* **Routines.** `routine_manage` makes, changes, pauses and resumes the bot's routines when you ask, with the schedule in words or as a cron line and, if you ask, a daily limit on AI runs. It lists every bot's routines and can pause or resume any of them; only a routine's own bot makes or changes it. `routine_delete` deletes one only after you approve a card showing the routine and its bot. `routine_code` writes a Code routine or a check for you and saves nothing until you approve the whole code in OpenAlgo, and `routine_resume` asks you before it resumes a routine that places orders on its own. Webhook routines, trading on its own and a Code routine's Places orders are set on the Automations page only. See [Routines and Automations](routines.md).
* **Connectors.** `list_mcp_tools` and `call_mcp_tool` read from an [MCP connector](connectors.md) such as the bundled NSE data, and `request_mcp_action` asks your approval before a call to a tool you have not trusted.

## What an Answer Is Allowed to Do

The model is treated as untrusted input, because everything it reads is. Tool output, a symbol name, a broker's rejection text and a web result can all carry somebody else's instructions, and the same conversation that read them writes the answer you are looking at.

So an answer is rendered and never interpreted. Raw HTML in an answer is dropped rather than parsed into elements: a `<script>` or an `<iframe>` the model emits renders as nothing at all, and there is no allowlist to get subtly wrong because nothing is being parsed. Markdown images are blocked outright, not filtered: an image URL is an exfiltration channel, because a model steered by injected content can put a value into a URL and the browser fetches it without anyone clicking anything. Tool arguments and tool results in the turn's timeline are rendered as text for the same reason.

The provenance rules elsewhere on this page belong to the same posture. A chart caption is stripped of every digit, a search query is built only from words in your own message, and no drawing tool accepts a price.

## Operational Boundaries

* Trading is off by default, so a fresh install reaches no order tool at all. Once it is on, what stands between a sentence and a broker is the approval pause, the risk guard and the limits above.
* The agent never decides live versus sandbox. The platform's own analyzer toggle does, or a bot's **Trade on paper** switch. Switch to analyzer mode first if you want approved orders to reach the sandbox. See [API Analyzer](../api-analyzer.md).
* Your broker supplies no fundamentals, so no card shows a price/earnings ratio, market capitalisation, earnings per share or dividend yield. A figure the agent reads from a web page is third-party content, and it names the page.
* Every figure comes from your broker session, so history depth, available intervals, depth levels and entitlements are the broker's, not the agent's. A displayed quote is not a guarantee of execution price.
* Generated work never runs itself. A saved Python strategy is started by you in [Python Strategy Hosting](../python-strategy-hosting.md); an imported workflow arrives inactive and is activated by you in [Flow](../flow-visual-strategy-builder.md).
* The drawing catalogue (113) and the computing catalogue (128) share only 36 ids, and some shared ideas are spelled differently in each. Check the right catalogue, and try the other spelling, before concluding an indicator is missing.
* `vi` and `ulcerindex` return all-NaN on the pinned SDK build and are refused with that reason rather than answering with a column of nulls.
* Caps that shape an answer: 200 history candles returned, 50 instruments a multi-quote, 8 indicators a batch, 15 symbols a scan, 12 live instruments (4 in Depth), 8 payoff legs, 8 surface expiries, 100 option strikes, 4 charts an answer.
* **A single run may make 25 tool calls and then stops.** A question that would need more is answered from what it had rather than looping, so a request that fans out over many instruments is better asked as two questions than as one.
* Two kinds of tool leave the machine: web search and connectors. The NSE connectors are on by default and call NSE's servers. To guarantee nothing leaves, turn off web search and **Let the agent use connectors**. Results from both are third-party content and are labelled as lower trust than platform data.
* The risk limits are agent settings held in the instance's own database. Agent settings carries the master trading switch, the model registry, the ChatGPT plan, the provider catalogue, connectors and the web search providers; the numeric limits have no panel of their own yet.
* The audit trail is a database table. A bot's **Journal** tab shows each day's orders and other changes from it, with your approvals and rejections; for anything older or wider, read the table with SQL.
* An answer is a model's reading of real data. It is not advice, and it is not a substitute for checking the order you are about to approve.

## See Also

* [Agent](README.md) for the overview and the three surfaces.
* [Voice Agent](voice.md) for Vega, the microphone on `/agent`.
* [Agent by Example](examples.md) for prompts that reach the tools above, and what the answers look like.
* [Agent Configuration](configuration.md) for the trading switch, the model registry and the web search providers.
* [Chart Trading Terminal](../trading-terminal.md) for the chart the panel docks to.
* [Analytics and Options Tools](../../analytics-and-options-tools.md) for the standalone versions of the option analytics above.
* [Symbol Format](../../symbol-format.md) for the symbol and exchange vocabulary every tool takes.
