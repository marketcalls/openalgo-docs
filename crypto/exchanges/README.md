---
description: Delta Exchange and CoinDCX
---

# Exchanges

OpenAlgo ships two crypto integrations:

* [Delta Exchange](delta-exchange.md), the `deltaexchange` plugin, covering crypto derivatives (perpetuals, futures and options) plus spot.
* [CoinDCX](coindcx.md), the `coindcx` plugin, from 2.0.4.3: spot and USDT margined perpetual futures orders, option market data, and funds in rupees. Option orders are not available, because CoinDCX has no API for them.

They are the plugins OpenAlgo classifies as `crypto` rather than `IN_stock`, and the only ones whose instruments sit on the `CRYPTO` exchange. That classification changes real behaviour: spot orders accept fractional quantities, positions carry a configurable leverage, and the daily session expiry is switched off because the market never closes. The [Delta Exchange](delta-exchange.md) and [CoinDCX](coindcx.md) pages cover API key creation and the settings that differ from a securities broker.

Every other broker in OpenAlgo trades Indian securities and is documented under [Connect Brokers](../../connect-brokers/brokers/README.md).

