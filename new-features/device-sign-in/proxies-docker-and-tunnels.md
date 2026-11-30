# Docker, Reverse Proxies and Tunnels

The approval page decides "same network or a different network" from the
device's real address. When OpenAlgo sits behind nginx, Docker, Caddy or a
tunnel, every connection reaches it from that proxy, so OpenAlgo must know
which proxy may tell it the device's real address, and in which header.

Both settings are on **Admin**, **Device sign-in**, under **Advanced**. Like
the other switches there, they are kept in the database and apply as soon as
you choose **Save changes**, with no restart.

| Setting | Default | Meaning |
| --- | --- | --- |
| **Trusted proxies** | `local` | Who may tell OpenAlgo a device's real address. `local` is a proxy on the same machine, which is the official nginx setup. `local,docker_gateway` is for Docker behind the host's nginx. Further IP addresses or CIDR ranges may follow, separated by commas. `none` trusts nobody. Anything else is refused when you save |
| **Client IP header** | `X-Real-IP` | The one header that proxy sets with the device's address. The official nginx sets `X-Real-IP`. Use `X-Forwarded-For` for a tunnel or proxy that appends to it instead (OpenAlgo's ngrok tunnel, cloudflared, Caddy). Use `CF-Connecting-IP` or `True-Client-IP` only when every request reaches your nginx through that CDN |

These settings are used only by device sign-in. They are separate from
`TRUST_PROXY_HEADERS` in `.env`, which the IP ban and traffic logs use.

**If you get this wrong, it fails safe.** When OpenAlgo cannot be sure of a
device's address, it treats the request as coming from a different network: the
approval page hides the code and asks you to type it. You are never told "your
local network" for a request from the internet.

***

## Which setting for your install

| Your install | Trusted proxies | Client IP header |
| --- | --- | --- |
| Ubuntu installer with nginx (`install.sh`, `install-multi.sh`) | `local` (default) | `X-Real-IP` (default) |
| Docker installer behind the host's nginx (`install-docker.sh`, `install-docker-multi-custom-ssl.sh`) | `local,docker_gateway` | `X-Real-IP` (default) |
| OpenAlgo's own ngrok tunnel (`NGROK_ALLOW`) or cloudflared on the same machine | `local` (default) | `X-Forwarded-For` |
| Caddy or another reverse proxy on the same machine that does not set `X-Real-IP` | `local` (default) | `X-Forwarded-For` |
| A tunnel in front of your nginx | `local` (default) | `X-Forwarded-For` |
| A proxy on another machine | `local,` followed by that proxy's IP address or range | The header that proxy sets |
| Running on your own computer with no proxy | `local` (default) | `X-Real-IP` (default) |

***

## Docker behind the host's nginx

The OpenAlgo Docker installers publish the container on the host's
`127.0.0.1` behind the host's nginx. Inside the container, every connection
then arrives from the Docker gateway, whoever the device is. Until you set
**Trusted proxies** to `local,docker_gateway`, OpenAlgo cannot tell your
network from the internet: every approval counts as coming from a different
network (type the code), and from OpenAlgo 2.0.3.8 a device must sign in and
renew its sign-in at the `https` address, since plain `http` is allowed only
from a network OpenAlgo knows is yours.

When OpenAlgo runs in a container that does not trust its gateway, the
**Advanced** section says so: "OpenAlgo runs in a container, and every
connection arrives from its gateway ..., which is not trusted ...". It offers
the right value with one button, **Use local,docker_gateway**. Choose it, then
**Save changes**. OpenAlgo also writes a warning naming the setting to its log
when device sign-in is turned on.

## Docker without nginx in front

A plain `docker compose up` on a home computer publishes OpenAlgo directly on
the computer's network, with no nginx in front. Leave **Trusted proxies** at
`local` there. Every approval asks you to type the code your device shows,
which is the safe behaviour: nothing in front of the container can name the
device's real address. Trust `docker_gateway` only when the host's nginx is
the only way in.

## ngrok, cloudflared and Caddy

OpenAlgo's own ngrok tunnel and cloudflared reach OpenAlgo from the same
machine and name the device in `X-Forwarded-For`, not `X-Real-IP`. Set
**Client IP header** to `X-Forwarded-For`, then **Save changes**.

Until you do, OpenAlgo cannot tell where a request through the tunnel comes
from: every approval through it counts as coming from a different network
(type the code), every device using the tunnel shares one set of sign-in
limits, and OpenAlgo logs a warning naming the setting. The same applies to
Caddy or another reverse proxy on the same machine that does not set
`X-Real-IP`, and to a tunnel in front of your nginx.

{% hint style="info" %}
A tunnel may not carry the live feed. The [Mobile App](../../trading-platform/mobile-app.md#where-your-server-runs)
page lists which setups stream prices and which refresh them every few seconds
instead.
{% endhint %}
