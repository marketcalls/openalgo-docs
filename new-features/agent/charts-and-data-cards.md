# Charts and Data Cards

{% hint style="warning" %}
**Not merged yet.** Most of this page describes the chart fixes planned for 2.0.4.3, which are still being tested: the OpenUI dashboard library's card, colours and table, lakh and crore on chart axes, rupees and IST on every card, small multiples and the dashed period in progress. Today a tool's figures are drawn as the chart their shape calls for, with a Table side, as [Cards on Real Data](capabilities.md#cards-on-real-data) describes. This note goes when the fixes merge.
{% endhint %}

Ask "which of my positions made the most today", "who holds RELIANCE" or "compare the market cap of TCS, Infosys and Wipro", and the answer carries a chart or a card. This page explains what you see, which form a set of figures takes, and how the numbers are written.

There are two kinds of drawing, and both look the same:

* **A data card** draws the figures a tool read this turn: your positions, a quote, an option chain, a connector's rows. OpenAlgo picks the form from the shape of the figures and builds it from the stored result, so the bot never types a number into it.
* **A view the bot lays out** draws figures from a web page, from you, or from the bot's own working, such as a shareholding donut from screener.in. Figures from a page are cited with that page, and anything else is labelled "Numbers typed by the assistant". See [Cards on Real Data](capabilities.md#cards-on-real-data).

The market cards (live quote, depth, payoff, straddle, candles and the option chain) are OpenAlgo's own and are unchanged.

## The Look

Charts and cards are drawn by the OpenUI dashboard library, the same way OpenUI itself draws them.

* **One card with one title.** The card's head carries the title and a line naming the kind of view (Ranking, Parts of a whole, Over time, Headline) and, for a view over time, the period it spans, such as "Over time · 2026-12-01 to 2026-12-10".
* **Chart and Table.** Every chart has a **Table** side with the stored rows. Click a column to sort it; long results page 10 rows at a time.
* **A headline figure** (available cash, a total) is a large number. **A reading in its range** (LTP between the day's low and high) is that number over its low and high.
* **The library's colours.** Series take the library's eight colours (purple, green, yellow, pink, blue, orange, sienna, cyan), with grey for Other, in light and dark. So a shareholding donut reads Promoters, FIIs, DIIs and Public in purple, green, yellow and pink. Only the card's background, border and text follow OpenAlgo's light, dark and Analyzer themes.
* **Under the card** a thin line names the source ("Snapshot. Source: Data: r1-kqd") and any notes: indexed to 100, rows the read left out, a period still in progress.
* **When something goes wrong.** While the chart loads you see a shimmering outline. A chart the library cannot draw shows "This card couldn't be drawn" with the rows one toggle away. If the chart part of the page cannot load at all (a tab left open across an upgrade, for example), the card shows the stored rows as a plain table instead of an error screen.

## Numbers the Indian Way

* **Lakh and crore.** Axis ticks read 85,000, 1.2L and 45Cr, never 85K or 45M, and round up into the next unit (9,99,999 reads 10L). Values read 12,34,567.50.
* **Rupees for your broker's figures.** Money from a broker read (funds, positions, holdings, orders, trades, quotes, depth, history, the option chain and Greeks, scans, indicators and backtests) carries the rupee sign: ₹12,34,567.50. A connector's money carries the currency the connector states, or none when it states none. Crypto figures carry none.
* **Indian time.** Dates are shown in IST, whatever time zone your browser is set to: "Dec 16, 9:15 AM" reads the same in a browser set to UTC or Los Angeles. A month reads "Nov 2025" and a day "Dec 8".
* **A missing figure stays missing.** An illiquid strike with no open interest shows no bar, not a zero bar, and a line breaks where a figure is missing.

## Which Form for Which Data

| The figures | The form |
| --- | --- |
| Who leads by one figure (top gainers, biggest positions) | A ranking: every row, sorted by the library, with the arrow to flip the order. "Top 5" keeps the top 5. |
| One figure across categories, where the order matters more than who leads (PE by sector) | Plain bars in the order read |
| Up and down moves | Bars either side of zero, in green and red |
| Parts of a whole (shareholding, holdings by sector) | A donut, or one segmented bar on the toggle. Up to 8 parts in the order given, the rest as a grey Other. A part at zero or below is named under the chart, and shares that do not add up to 100 say what they add up to. |
| Parts over time | Stacked bars. Shares over time stack to 100 percent. |
| Volume or turnover over time | An area |
| Counts per period (trades a day) | Bars |
| Prices and levels over time (close, open interest) | A line, one instrument in its own units |
| Two to five instruments over time | Lines indexed to 100 at their first shared date, which the card names |
| More than 8 series of one measure (sector indices) | Small multiples (see below) |
| Before and after, or low and high | A dumbbell |
| A value within its range | A headline number over its low and high |
| Two to four instruments side by side | A table, one row per instrument |
| One headline figure | A large number |
| Anything else | A table, with one line saying why it is not a chart |

Rows that each name a different thing (an order id, a symbol, a company) are entries, never points on a line, so an order book or a results calendar stays a table whatever its times. A read that left rows out is shown as a table that says what it left out, and is never ranked or totalled.

### Small Multiples

More than 8 series of one measure over time, such as the closes of ten sector indices, are drawn as small multiples: one small chart for each series, each with its latest value, in a grid of up to 24. One crowded chart of ten lines would be hard to read.

### A Period Still in Progress

The last point of a chart over time is drawn dashed while its period is still running, with a line under the card saying so:

* the last bar of an intraday chart while it is still forming;
* today's bar while the session is open;
* this week's or this month's bar until its last session closes.

The session hours come from OpenAlgo's market calendar for the instrument's exchange, so they follow the timings set on the admin page: MCX to 23:55 in winter, the currency segment to 17:00, special sessions such as Muhurat trading, and holidays. Before the market opens nothing is in progress, and a week or month whose last weekday is a holiday ends at the close of the day before. Small multiples carry no dashed period.

## Where They Show

* On the chat page, in the Assistant panel on `/trading`, and on screen during a voice answer.
* Telegram and WhatsApp get the card's table as text, once. A routine's report and a check-back's answer carry each card's table in Markdown after their text.
* An answer shows at most 4 data cards, beside at most 4 charts.

## Upgrade from 2.0.4.2

Saved chats keep their cards and show them in the new look. Nothing is migrated, and no setting changes.

## See Also

* [What the Agent Can Do](capabilities.md) for the tools behind the figures, and where company figures come from on the web.
* [Connector Views (MCP Apps)](connector-views.md) for a connector's own drawings, such as an Excalidraw diagram.
