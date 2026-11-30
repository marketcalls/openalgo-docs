# Chart Sync for Phone and TV

Chart sync shows the chart setup you made on the OpenAlgo web, on your phone or
TV. The `/trading` charting terminal saves its setup to your own OpenAlgo
server, and an app signed in with **Charts** reads it each time it opens: the
same studies with the same settings, the same chart type and chart settings,
and the same drawings.

It arrived in OpenAlgo 2.0.3.7, together with
[Device Sign-in](device-sign-in/README.md).

{% hint style="info" %}
This is not the **Chart sync** button of a multi-chart layout on `/trading`,
which links the symbol, interval, time range and crosshair across panes. That
button is unchanged. This page is about your chart setup reaching your phone
or TV.
{% endhint %}

***

## What you need

* OpenAlgo 2.0.3.7 or later, with [device sign-in](device-sign-in/turn-on-device-sign-in.md) turned on.
* A phone or TV app signed in with **Charts** ticked on the [approval page](device-sign-in/approve-a-device.md). Charts is ticked for you; untick it and that device reads no chart setup.

There is nothing to turn on for chart sync itself. A device approved before
chart sync existed, or with Charts unticked, signs out and signs in again with
Charts ticked to get it.

***

## How it works

* **The web is the source.** `/trading` saves your setup about two seconds after you change it: a study added or edited, a chart setting, a drawing, a layout change. Panning, zooming, a price update or an alert firing saves nothing.
* **Devices only read.** Each time the app opens it reads the setup again. Anything you changed on the phone in the meantime goes back to what the web has. Nothing a device does is written back to the web.
* **An unchanged setup costs almost nothing.** When nothing changed since the app last opened, OpenAlgo answers with a tiny "not modified" reply.
* **Nothing changes on the web.** Your charts on `/trading` behave exactly as before, and the browser keeps its own copy as it always did. The web saves to the server in the background whether or not a device reads it, and shows nothing about chart sync until a device with Charts is signed in.

The first time `/trading` opens in a browser after the upgrade, it uploads what
that browser already holds, so nothing you set up before is lost.

***

## What reaches the phone or TV

From OpenAlgo 2.0.3.9, **Charts** also lets a device read your OpenAlgo web watchlists, read only: OpenAlgo TV shows them, and on 2.0.3.8 and older it shows a default list. A device cannot create, rename, reorder or delete a list. Untick Charts, or sign the device out on Connected devices, to withhold them. See [Approve a Device](device-sign-in/approve-a-device.md).

| Shared with a device | Stays on the web |
| --- | --- |
| Built-in studies and their settings | **Custom JavaScript indicators** from `strategies/indicators/`: in this release they are not sent to any device. A study that comes from one is left out on the phone |
| OpenScript studies on your charts (the app compiles the source itself) | Alerts: they are evaluated and delivered by the browser that holds them, so a phone would send each one twice |
| Chart type and chart settings | One-click trading, the order product per pane, panel widths and other trading preferences |
| Drawings, per instrument | The web chart's view: its visible range, zoom and pinned price ranges. The phone opens on its own history |
| Interval favourites | The list of named workspaces. The phone gets the workspace on screen in the browser |

**Comparisons and the volume toggle** are saved, but the phone's chart does
not show them. The phone app shows one chart at a time; the layout of a
multi-chart grid is saved too, for the TV app.

**OpenScript strategies** on a phone's chart show what **Run on chart** shows on
the web: plots and backtest fills. Deploying, starting and stopping a strategy
stays on `/trading`; a device never starts, stops or changes a run.

***

## Several browsers

Each browser keeps its own copy, as before. The server holds what the web saved
last: the phone shows the setup of the browser you last changed a chart in,
plus the drawings of every instrument from whichever browser saved them last.
Opening a browser you have not used for a while does not overwrite today's
setup by itself; only a change you make in it is sent.

To make your devices match one browser exactly, open the chart layout menu on
`/trading` in that browser and choose **Send this browser's charts to your
devices**. The entry appears only once a device that reads charts is signed in.

***

## Your keys and tokens never reach a device

OpenAlgo checks every saved setup before a device can read it:

* **Settings named like a key are removed.** A study or indicator setting whose name looks like a key or a password (it contains `token`, `secret`, `password`, `apikey`, `credential` or `webhook`, or is `pin`, `totp`, `otp` and similar) is not sent. The study runs on the phone with that setting's default. The web keeps what you typed.
* **A value holding one of your saved keys or tokens is emptied**: your API key, a broker key, secret or login token, the alert bot token, an alert channel's webhook address, or the `APP_KEY` and `API_KEY_PEPPER` of your `.env`.
* **A file holding one is not sent.** An OpenScript or indicator file that contains one of those values is left out, and the app is told why.
* **If OpenAlgo cannot read your saved keys, chart sync pauses** rather than send anything unchecked: "Chart sync is paused: a saved key or token could not be read. Generate the API key again or log in to the broker again."

Never write your API key, a broker token, a bot token or a webhook address into
a study, an indicator or a script, not even in a comment.

***

## Messages on `/trading`

These appear only while a device that reads charts is signed in. Your chart on
the web is never changed by them.

| Message | Meaning |
| --- | --- |
| "A setting on this chart holds one of your saved keys or tokens. It was not shared with your devices." | A value matched one of your saved credentials and was emptied before saving |
| "Drawings on ... are too many to share with your devices. They stay on this chart." | That instrument's drawings are larger than a device can take, or all your saved drawings together are over the server's limit and nothing older could make room |
| "This chart layout has too many studies to share with your devices." | The layout is over the size limit; the drawings are still shared |
| "Chart setup could not be saved for your devices. This chart is unchanged." | Saving kept failing for two minutes; OpenAlgo keeps retrying |

***

## After an upgrade

`cd upgrade && uv run migrate_all.py` adds the chart sync tables. OpenAlgo
also creates them when it starts, so the migration is optional for chart sync
(it is required for device sign-in). Until the tables exist, saving answers
"Chart setup cannot be saved yet. Restart OpenAlgo to finish its update."

For developers, the device read routes are in the
[Chart Sync device API](../api-documentation/v1/device-sign-in-api/chart-sync.md).
