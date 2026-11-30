# Turn On Device Sign-in

Device sign-in is **off** on a new install and after an upgrade to 2.0.3.7.
Until you turn it on, an app that tries to sign in is told that device sign-in
is turned off on this server.

All of its switches are on one page: open **Admin** and choose the
**Device sign-in** tile, or go to `/admin/device-sign-in`.

They are kept in OpenAlgo's database, never in `.env`, and a change applies at
once, on the web and on the live feed. Nothing needs a restart.

***

## Turn it on

1. Sign in to the OpenAlgo web and open **Admin**, **Device sign-in**.
2. Turn on **Device sign-in**.
3. Leave **Allow devices to trade** as you want it (below).
4. Choose **Save changes**. The page says "Saved. It applies now; nothing needs a restart."

The status line at the top of the card then reads "On. The OpenAlgo mobile and
TV apps can sign in with a code.", followed by how many of your devices are
signed in now.

A switch you move is not applied until you choose **Save changes**; the page
shows **Unsaved changes** until then, and **Discard** puts the saved values back.

***

## The switches

| Switch | New install and after an upgrade | What it does |
| --- | --- | --- |
| **Device sign-in** | Off | On lets the apps sign in with a code. Off stops new sign-ins, makes the API and the live feed refuse device sign-ins, and closes every device's live feed at once |
| **Allow devices to trade** | On | On: a device may be given **Trading**, which you still tick for each device when you approve it. Off: devices can read market data, your account and your charts only. Trading is not offered on the approval page, and no device can place an order, even one approved with Trading earlier |

**Turning device sign-in off signs nobody out.** Devices already signed in
stop working while it is off and work again when you turn it back on, as long
as they have not lapsed in the meantime (see
[how long a device stays signed in](connected-devices.md#how-long-a-device-stays-signed-in)).
While it is off, **Connected devices** still lists your devices, and **Sign
out** and **Sign out all devices** still work.

Under **Advanced** are two settings for installs behind Docker, a reverse
proxy or a tunnel: **Trusted proxies** and **Client IP header**. Their defaults
suit the official Ubuntu installers. See
[Docker, Reverse Proxies and Tunnels](proxies-docker-and-tunnels.md).

***

## The status line

| Badge | Status line | What to do |
| --- | --- | --- |
| **On** | On. The OpenAlgo mobile and TV apps can sign in with a code. | Nothing |
| **Off** | Off. No device can sign in, and signed-in devices are refused on the API and the live feed until you turn it back on. Nothing is signed out. | Turn it on when you want to use the apps |
| **Not ready** | Not ready: `API_KEY_PEPPER` in `.env` is shorter than 32 characters, which device sign-in needs. | Every official installer generates a long enough pepper. Do not change the pepper of an install that already has users: see [Upgrade](../../getting-started/upgrade.md) |
| **Not ready** | Not ready: its signing key or tables could not be prepared. | The OpenAlgo log has the details. Fix the cause, then turn device sign-in on again on this page |

OpenAlgo refuses to turn device sign-in on while it is not ready.

***

## Good to know

* **It is independent of Remote MCP.** You can use device sign-in with Remote MCP off, and the two have separate switches. They share one signing key, which matters only for the emergency option on [Connected Devices](connected-devices.md).
* **Every change is recorded.** Each save is written to the device sign-in audit log, `log/device_auth.jsonl`, and from OpenAlgo 2.0.3.8 shows on **Admin**, **Diagnostics**.
* **Nothing in `.env`.** If your `.env` still has `DEVICE_AUTH_ENABLED`, `DEVICE_AUTH_WRITE_ENABLED`, `DEVICE_AUTH_TRUSTED_PROXIES` or `DEVICE_AUTH_CLIENT_IP_HEADER` lines from a pre-release build, OpenAlgo ignores them and copies nothing from them. You may delete them.
* **After upgrading an existing install**, run `cd upgrade && uv run migrate_all.py` as for every release. It adds the device sign-in tables, among them the one that keeps this page's settings; OpenAlgo also creates them when it starts. Device sign-in stays off until you turn it on here.

Next: [Approve a Device and Its Permissions](approve-a-device.md).
