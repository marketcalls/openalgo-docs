# Connected Devices

**Connected devices** lists every phone and TV signed in to your OpenAlgo with
a code, and lets you sign any of them out at once. Open it from the profile
menu (top right), **Connected devices**, or go to `/devices`. It opens before a
broker login too, so you can sign a device out at any time of day.

***

## What each device shows

* its name in quotes, as the device called itself, and the app (OpenAlgo Mobile or OpenAlgo TV);
* **May use:** the permissions you gave it (Market data, Account, Trading, Charts);
* **New** for a day after you approved it;
* when and from where it was approved, and from where it asked: "Approved on ... from .... Requested from ....";
* when, from where and how it was last used: through the API, the live feed or a sign-in refresh, or "Not used yet.";
* "Signs out on <date> if unused.";
* for a device with Trading: "Trading ends on <date>; approve it again after that."

Banners at the top tell you when device sign-in is turned off, when trading
from devices is turned off, and when your account has no API key yet, each
with a link to fix it.

Devices signed out in the last 30 days are listed underneath, under **Signed
out in the last 30 days**, greyed out, with the reason: by you, password
changed, used from two places, lapsed, or Trading period ended.

***

## Sign a device out

* **Sign out** next to a device ends it at once, after you confirm. The API refuses it on its next request and its live feed closes within a second. The device can sign in again with a new code.
* **Sign out all devices** does the same for every device: "Every device stops working at once, including its live feed. Each can sign in again with a new code."

**Also replace the signing key** is an emergency option in the **Sign out all
devices** dialog, for when you think a device's sign-in was stolen. Every access
token stops at once, including those of Remote MCP clients, which sign in again
by themselves. Use it only when you need it.

**If you lose your phone**, sign it out here. You do not need to change your
API key, and your other tools keep working.

***

## How long a device stays signed in

* **A device used at least once in 30 days stays signed in.** After 30 days without use it lapses and must be approved again.
* **Trading lasts 90 days.** A device given Trading must be approved again 90 days after its approval, even if it is used every day. Devices without Trading have no such limit.
* **The daily 03:00 logout never signs a device out.** At 03:00 your broker session ends as usual, and the device stays signed in to OpenAlgo. Until you log in to your broker again on the OpenAlgo web, the app's requests are answered exactly as an API-key tool's are (the broker is logged out), and its live feed reconnects and waits. After your broker login it works again, with no new approval.

| Signs every device out | Does not sign devices out |
| --- | --- |
| A password change or reset, on the web or with `upgrade/reset_admin_password.py` | Logging out of OpenAlgo or of your broker |
| **Sign out all devices** | The daily 03:00 logout |
| Rotating `API_KEY_PEPPER` with `upgrade/rotate_pepper.py` | Regenerating your API key |
| | The Remote MCP kill switch |
| | Turning device sign-in off on Admin (devices stop working while it is off, and work again when it is back on) |

A single device is also signed out by **Sign out** here, by its own sign-out in
the app, after 30 days unused, at the end of its Trading period, and when its
sign-in is used from two places at once (a copied sign-in).

***

## Regenerating your API key

Regenerating your key on the **API Key** page does **not** sign devices out:
their next request simply uses the new key on the server. The confirmation
lists the devices that can trade and offers **Also sign out all devices** if
you want both at once.

***

## Changing what a device may do

Permissions are fixed when you approve a device. To add one, such as Trading
or Charts, sign the device out here and sign it in again from the app with that
box ticked on the [approval page](approve-a-device.md).
