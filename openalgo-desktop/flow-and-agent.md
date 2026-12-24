# Flow and the Agent

OpenAlgo Desktop includes Flow, from 1.0.5, and the Agent, from 1.0.4. Both run
inside the app and need no Python.

**Flow** is a drag-and-drop canvas for trading automations: a trigger (a
schedule, a webhook alert, a price alert or an order update) starts a workflow
that reads data, checks conditions and places orders or sends alerts. **The
Agent** is a chat that reads your account and the market, draws charts, and
places an order only after you approve it.

## Build a workflow

1. Open **Automate**, **Flow Editor** and choose **New Workflow**.
2. Drag nodes onto the canvas, or choose them in the list at the left. There are 63 node types in six tabs: **Trigger**, **Action**, **Data**, **Stream**, **Logic** and **Util**. A workflow has exactly one trigger.
3. Connect the nodes from top to bottom, and set each one in the panel at the right.
4. Choose **Save**.
5. **Switch to analyzer mode** with the mode switch at the right of the editor's bar, then choose **Run Now**. The **Execution Log** under the canvas shows what each node read, sent and got back. Check the sandbox orders and positions.
6. When it does what you want, choose **Activate**. The trigger then starts the workflow by itself.

### Run Now can place real orders

**Run Now** runs the workflow once, now, in the mode OpenAlgo is in. It is not a
backtest.

| Mode | What Run Now does |
| --- | --- |
| Analyzer mode | Runs at once. Orders go to the sandbox |
| Live (from 1.0.15) | Asks first: "The workflow runs once, now, and can place real orders with your broker." Choose **Run in Live mode** or **Cancel** |
| Live, before 1.0.15 | Runs at once, with real orders and no question |

* **An active workflow does not ask.** A schedule, a price, an order update or a webhook starts it with real orders when OpenAlgo is in Live mode.
* **A run follows the mode at each step.** If you switch to Live while a run waits, the orders after the wait are real.

### Schedules

Every time is India time (IST), whatever time zone your computer uses.

**Check Start and End before you activate.** On a new **Schedule** node, **Only
during market hours** is on, from 09:15 to 15:15, with the NSE calendar. A run at
15:20 is skipped, and so is every evening run on MCX. For MCX or crypto choose
the exchange in **Calendar** and set **Start** and **End** yourself. With **Only
during market hours** off, the schedule also runs at night, on weekends and on
holidays.

Schedules run only while OpenAlgo Desktop is open and you are signed in. A run
that falls due while the app is closed or the computer sleeps is skipped, unless
the app is back within a minute. Missed runs never run in a burst. In Live mode a
node that needs your broker fails when no broker is logged in, and nothing below
it runs.

### Webhooks for a workflow

On the **Flow Editor** page open the three dots at the end of the workflow's row
and choose **Webhook**. Turn on **Enable Webhook**, choose the **Authentication
Method** (**Secret in Payload** for TradingView, **Secret in URL** for Chartink)
and copy the **Webhook URL**. Every workflow's webhook needs its secret. Alerts
from the internet also need a public address: see
[Webhooks and the Built-in ngrok Tunnel](webhooks-and-ngrok-tunnel.md).

## Move a workflow from OpenAlgo web

1. In the web's editor, open the three dots menu and choose **Export Workflow**. The file never contains your webhook address, secret or API key.
2. In the desktop open **Automate**, **Flow Editor**, choose **Import**, then **Upload File** or paste the JSON.
3. The workflow arrives inactive, named `<name> (imported)`, with its own new webhook address and secret and the webhook switched off.
4. Check symbols, exchange, product, quantities and variables, and run it in analyzer mode.
5. If alerts start it, open **Webhook** for the workflow, turn on **Enable Webhook**, and put the new address and secret into the service that sends the alerts.
6. Choose **Activate**.

Some things behave differently from OpenAlgo web:

| | OpenAlgo web | OpenAlgo Desktop |
| --- | --- | --- |
| Times | The server's clock | India time (IST) on any computer |
| **Daily** schedule with days ticked | Runs every day | Runs on the ticked days |
| **Once** schedule | At midnight of the date | At the date and the time you set |
| Webhook without a secret | Runs on the address alone | Every webhook has and needs a secret |
| Close Positions for one symbol, in Live | Closes every position | Closes that position only |

## Ask the Agent

1. Open **System**, **Admin**, **Agent Config** and add a model: with an API key from a provider such as OpenAI, Anthropic or Gemini, with a ChatGPT Plus or Pro plan, or a local model through Ollama. Test it. A provider may charge you for its use.
2. Open **Terminals**, **Agent** and ask.

The Agent reads quotes, option chains, Greeks and your books, and in analyzer
mode your sandbox account. It draws charts and builds Flow workflows, which are
saved inactive, so you can review them before you choose **Activate**.

The **Assistant**, the last button on the right rail of **Terminals**,
**Trading**, is the Agent's chat about the chart in front of you. It reads the
chart and marks it up.

### Orders from the Agent

The Agent can propose orders only when **Allow the agent to place, modify and
cancel orders** is on in **System**, **Admin**, **Agent Config**. It is off
until you turn it on, and it applies to the Agent page and to the **Assistant**
beside the chart.

* **Every order stops for your approval.** A card states the order, and nothing is sent until you choose **Approve**. The risk limits and the kill switch in **Agent Config** are checked again after that.
* **In Live mode an order you approve is real.** In analyzer mode it goes to the sandbox, and in Semi-Auto it waits in **Books**, **Action Center**.

## Keep the app running

Flow, strategies and stop/target tracking depend on the app remaining open and
the computer staying awake. Closing the app does not cancel orders already
held by your broker. Reconcile orders and positions after an interruption.

The Python Strategy Host and the pandas Portfolio Backtester, SIP Backtester
and Portfolio Analyzer are web-only features. An external Python script can
still use the desktop API through the OpenAlgo Python SDK.
