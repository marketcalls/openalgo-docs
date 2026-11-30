# Troubleshooting Device Sign-in

| What you see | What to do |
| --- | --- |
| The app says device sign-in is turned off | Turn it on in **Admin**, **Device sign-in**, and choose **Save changes**. No restart is needed. See [Turn On Device Sign-in](turn-on-device-sign-in.md) |
| The app says this server has no device sign-in | The server runs an OpenAlgo older than 2.0.3.7. [Upgrade](../../getting-started/upgrade.md) it |
| **Admin**, **Device sign-in** says **Not ready** | It names the cause: an `API_KEY_PEPPER` shorter than 32 characters, or a signing key or tables that could not be prepared (the OpenAlgo log has the details). Fix it, then turn device sign-in on again |
| The approval page says it cannot sign you in at this address | You opened it over `http` on an install whose `HOST_SERVER` is `https`. Open OpenAlgo at its https domain address, and sign the device in with that address too. See [the https cookie trap](addresses-lan-and-domain.md#the-https-cookie-trap) |
| "This code has expired or was already used." | Codes last 10 minutes and work once. Start the sign-in again on the device |
| **Approve** is disabled: "Create your API key on the API Key page first." | Create the API key on the **API Key** page, then approve |
| "Device approvals are locked for 15 minutes after five wrong passwords." | Wait 15 minutes, then confirm your password again |
| Every approval asks you to type the code, even at home | In **Admin**, **Device sign-in**, **Advanced**: on Docker behind the host's nginx, set **Trusted proxies** to `local,docker_gateway`; through ngrok or cloudflared, set **Client IP header** to `X-Forwarded-For`; behind another proxy, add its address to **Trusted proxies**. See [Docker, Reverse Proxies and Tunnels](proxies-docker-and-tunnels.md). On Docker with nothing in front, typing the code is expected |
| From the internet: "Use this server's https address to sign in." | Give the app your `https` domain address, not a plain `http` one |
| "This server cannot tell which network this device connects from, so it needs its https address. An admin can set Trusted proxies in Admin, Device sign-in." (2.0.3.8 and later) | OpenAlgo cannot see the device's real address, so it treats it like the internet. On Docker behind the host's nginx, set **Trusted proxies** to `local,docker_gateway` (the page offers it with one button); behind ngrok or cloudflared, set **Client IP header** to `X-Forwarded-For`; or give the app your `https` address. See [Docker, Reverse Proxies and Tunnels](proxies-docker-and-tunnels.md). The device is not signed out |
| Trading is missing on the approval page | The admin turned off **Allow devices to trade**, or the app did not ask for Trading |
| The device signed in but cannot place orders | It was approved without **Trading**, or **Allow devices to trade** is off. Sign it out on **Connected devices** and sign it in again with Trading ticked |
| The device shows no chart setup | It was approved without **Charts**, or before chart sync existed. Sign it out and sign it in again with Charts ticked. See [Chart Sync for Phone and TV](../chart-sync.md) |
| The live feed does not connect on your local network | Set `WEBSOCKET_HOST = '0.0.0.0'` in `.env`, restart OpenAlgo, and check that your firewall allows port 8765 |
| After 03:00 the app shows its broker message | Log in to your broker on the OpenAlgo web, as every morning. The device stays signed in and needs no new approval |
| The device was signed out by itself | **Connected devices**, **Signed out in the last 30 days**, gives the reason: password changed, used from two places, lapsed (30 days unused) or Trading period ended (90 days). Sign it in again from the app |

Still stuck? **Admin**, **Diagnostics** shows each approval, sign-out and
settings change (from OpenAlgo 2.0.3.8; in 2.0.3.7 they reached only the log
files), and the device sign-in audit log is `log/device_auth.jsonl`
in your OpenAlgo folder. Neither ever contains a code, a token or your API key.
