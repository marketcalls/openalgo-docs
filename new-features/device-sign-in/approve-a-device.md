# Approve a Device and Its Permissions

Every phone or TV is signed in by you, on the OpenAlgo web, on a page called
`/device`. This page explains what that page shows, what each permission
allows, and the two checks that protect you: a recent password and, from a
different network, typing the code.

**Only approve a sign-in you started yourself, just now. Never approve a code
someone sent you.**

***

## 1. Start the sign-in on the device

In the app, enter your OpenAlgo address and start the sign-in. The app shows a
code such as `BDKF-QRTW` and a QR code. The code lasts **10 minutes** and works
once.

* **On a phone**, open the approval link from the app. It opens your browser at `/device` with the code filled in.
* **On a TV**, scan the QR code with your phone, or open the address the TV shows in any browser.

The device and the browser you approve from do not have to be the same
machine.

## 2. Sign in to OpenAlgo if the page asks

If the browser is not signed in to OpenAlgo, the page takes you to the login
form and brings you back to the approval page afterwards. It asks for your
password, and your authenticator code only if you turned it on for login.

**No broker login is needed.** A device is linked to your OpenAlgo account,
not to today's broker session.

## 3. Check the request

The page is titled **Sign in a device?** and tells you:

* which app asked and what the device calls itself, for example "This request says it is OpenAlgo Mobile, and the device calls itself 'Pixel 8'." The name in quotes is the device's own words, not something OpenAlgo checked;
* how long ago it asked and from which address, and whether that is the same network as this browser;
* the address the device used to reach OpenAlgo, or "The device used an address this server does not recognise."

What happens next depends on the network.

**Same network as this browser.** The code is shown in large type under
**Code shown on your device**. Check that your device shows the same code.

**A different network.** The page does not show the code. It warns you in red:
"This request came from a different network than this browser (...). If you did
not start it yourself on a device in front of you, press Deny." Under **Type the
code your device shows**, type the code from the device's own screen. A link
someone sent you is then a dead end, because you do not have the code in front
of you. **Three wrong codes deny the request**, and the device must start again.

**What counts as the same network.** Two addresses on private networks (your
home Wi-Fi, an office network) count as the same network, so a phone and a TV
at home approved from your laptop at home keep the one-tap flow. Over the
internet, the same network means the same internet connection. Anything else,
or an address OpenAlgo cannot be sure of, is a different network. If every
approval asks for the code even at home, see
[Docker, Reverse Proxies and Tunnels](proxies-docker-and-tunnels.md).

## 4. Tick what the device may do

Under **What this device may do** there is one box for each permission the app
asked for.

| Permission | What the device may do | Ticked for you? |
| --- | --- | --- |
| **Market data** | Quotes, depth, history, option chains and Greeks, symbol search, expiries, holidays and timings, research tools, and the live market feed | Yes |
| **Account** | Orders, trades, positions, holdings, funds, margin, analyzer status, strategy runs, and live order updates | Yes |
| **Trading** | Place, modify and cancel orders, close positions, GTT orders, and start, stop and close strategies | **No, never** |
| **Charts** | Read your chart layouts, indicators and their settings, drawings, OpenScript studies and, from OpenAlgo 2.0.3.9, your web watchlists, each time the app opens. Custom JavaScript indicators stay on the web | Yes |

* **Trading is never ticked for you.** Tick it only if this device should place orders. The TV app does not ask for it by default.
* **Trading is not offered at all** when the admin has turned off **Allow devices to trade** on [Admin, Device sign-in](turn-on-device-sign-in.md).
* **Untick Charts** and the device reads no chart setup and, from 2.0.3.9, none of your watchlists. See [Chart Sync for Phone and TV](../chart-sync.md).
* **Devices approved before 2.0.3.9 keep Charts**, so from 2.0.3.9 they can also read your watchlists (read only: a device cannot create, rename, reorder or delete a list). OpenAlgo TV shows them; OpenAlgo Mobile 0.2.0 does not read them. To withhold them from a device, sign it out on [Connected Devices](connected-devices.md) and approve it again with Charts unticked.
* **At least one permission must stay ticked** ("Tick at least one permission.").
* **Nothing a device does can switch analyzer mode on or off.** That switch changes every tool on your server at once, so devices are never allowed to use it, whatever they were given.

## 5. The password check

Approving needs a password check within the **last 10 minutes**. Logging in
counts, so a sign-in you start right after logging in approves at once.
Otherwise the page shows **Confirm your password to approve** before
**Approve** is enabled. It asks exactly what the login form asks: your
password, plus the **Authenticator code** only if you turned it on for login.

Five wrong passwords in 15 minutes lock device approvals for 15 minutes:
"Device approvals are locked for 15 minutes after five wrong passwords. Try
again later."

## 6. Approve or Deny

* **Approve**: the page says "Done. Go back to your device; it signs in within a few seconds." with a link to [Connected Devices](connected-devices.md).
* **Deny**: the request ends, and the device is told it was refused.

The approval is recorded in the device sign-in audit log and, from OpenAlgo
2.0.3.8, shows on **Admin**, **Diagnostics**. On **Connected devices** the new device carries a
**New** label for a day, with the address it asked from and the address you
approved from.

***

## Changing a device's permissions later

A device keeps the permissions you approved. To give it more (for example
**Trading** or **Charts** for a device approved without it), sign it out on
**Connected devices** and sign it in again from the app with the box ticked. A
device approved before chart sync existed signs in again to get **Charts**.

## Messages on the approval page

| Message | Meaning |
| --- | --- |
| "This code has expired or was already used. Start the sign-in again on your device." | Codes last 10 minutes and work once |
| "Create your API key on the API Key page first. Your devices use it on the server and never see it." | **Approve** stays disabled until your account has an API key |
| "This OpenAlgo keeps your sign-in only over https, so this page cannot sign you in at this address. ..." | You opened the page over `http` on an install whose address is `https`. Open OpenAlgo at its https domain, and sign the device in with that address too: see [Local Network and Domain Addresses](addresses-lan-and-domain.md#the-https-cookie-trap) |
| "Device approvals are locked for 15 minutes after five wrong passwords. Try again later." | Wait 15 minutes |
