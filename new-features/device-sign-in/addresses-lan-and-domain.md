# Local Network and Domain Addresses

The app uses the one address you give it for everything: the approval link,
the API and the live feed are all built from it. OpenAlgo answers every app
with links made from the address that app used, so a phone that reached your
server at `http://192.168.1.20:5000` is never sent to `127.0.0.1`, which on a
phone is the phone itself.

| Where OpenAlgo runs | Address for the app (web and API) | Live feed |
| --- | --- | --- |
| On your computer, phone on the same Wi-Fi | `http://<computer's LAN address>:5000`, for example `http://192.168.1.20:5000` | `ws://192.168.1.20:8765` |
| On a server with your own domain | `https://yourdomain.com` | `wss://yourdomain.com/ws` |

***

## On your local network

OpenAlgo must listen on the network, not only on the computer itself. The
default `.env` listens only on `127.0.0.1`. Set, then restart OpenAlgo:

```
FLASK_HOST_IP = '0.0.0.0'
WEBSOCKET_HOST = '0.0.0.0'
```

`FLASK_HOST_IP` opens the web and the API to your network (`0.0.0.0`, or the
computer's own LAN address); `WEBSOCKET_HOST` does the same for the live feed.
When the live feed still listens only on `127.0.0.1`, OpenAlgo tells the app
so, and the app can ask you to set `WEBSOCKET_HOST` to `0.0.0.0` and restart.

* **Plain `http` and `ws` are accepted from your local network** (addresses such as `192.168.x.x` and `10.x.x.x`).
* **Use the computer's IP address**, found in its network settings. `localhost` and `127.0.0.1` on a phone mean the phone.
* **Your firewall** must allow ports 5000 and 8765 from your network.
* **Docker on a home computer** usually works with the same `http://<address>:5000` and `ws://<address>:8765`. Every approval then asks you to type the code, which is expected: see [Docker, Reverse Proxies and Tunnels](proxies-docker-and-tunnels.md#docker-without-nginx-in-front).

{% hint style="warning" %}
Over plain `http`, anyone on the same Wi-Fi can read what passes between the
app and OpenAlgo. Use a local-network address only on a network you trust, and
never forward ports 5000 or 8765 on your router to the internet.
{% endhint %}

***

## On your own domain

From the internet, sign-in is accepted over **https only**. A sign-in started
over plain `http` from an internet address is refused with "Use this server's
https address to sign in." From OpenAlgo 2.0.3.8, so is one from a device whose
network OpenAlgo cannot tell (behind a proxy it does not trust): see
[Docker, Reverse Proxies and Tunnels](proxies-docker-and-tunnels.md). The official installers set up https and the
`/ws` route for the live feed, so `https://yourdomain.com` and
`wss://yourdomain.com/ws` work as they are.

**One sign-in works on both addresses.** A device signed in through one address
also works through the other, so a phone signed in at home on
`http://192.168.1.20:5000` keeps working on `https://yourdomain.com` when you
leave the house, and the other way round.

***

## The https cookie trap

When your `HOST_SERVER` in `.env` is an `https` address, OpenAlgo keeps your
**web** sign-in only over `https`. If you open the approval page at
`http://<LAN address>:5000`, the browser cannot stay signed in there, and the
page says so instead of sending you back to the login form again and again:

"This OpenAlgo keeps your sign-in only over https, so this page cannot sign you
in at this address. Open OpenAlgo at its https domain address, and sign the
device in with that address too."

On such an install, give the app your `https` domain address, and approve on
the same address.

***

## The address the approval page shows

The approval page tells you which address the device used. It names it only
when OpenAlgo recognises it: your `HOST_SERVER`, your `WEBSOCKET_URL`, or one of
the computer's own addresses. Otherwise it says "The device used an address
this server does not recognise." That is worth a second look before you
approve.
