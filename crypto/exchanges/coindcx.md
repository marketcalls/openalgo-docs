# CoinDCX

OpenAlgo's `coindcx` plugin connects to CoinDCX for crypto spot and USDT margined perpetual futures, plus option market data. Its `plugin.json` declares broker type `crypto`, exchange `CRYPTO`, and leverage configuration support. CoinDCX arrives with OpenAlgo 2.0.4.3.

Product availability, fees, API access and account eligibility are controlled by CoinDCX and can change. OpenAlgo does not provide legal or tax classification; check CoinDCX's current documentation and the rules that apply to you before trading.

### What works and what does not

| Works | Does not |
| --- | --- |
| Spot orders: market and limit | Option orders: CoinDCX has no API to place them, so OpenAlgo refuses an option order and asks you to place it in the CoinDCX app or website |
| Perpetual futures orders: market, limit, stop limit and stop market | Stop orders on spot: spot takes market and limit only |
| Modify, cancel, cancel all, close all, smart orders, positions, order book and trade book | Option candles with volume: option candles are mark prices and carry no volume |
| Quotes, depth, multiquotes and history for spot, futures and options | Every spot history interval straight from CoinDCX: spot serves only 1 minute, 15 minute, 1 hour and daily candles, so the other intervals are built from those |
| Live streaming for spot, futures and options | |
| The option chain, expiry and Greeks tools on CoinDCX underlyings | |
| Funds in rupees | |

### How CoinDCX differs from a securities broker

* **One exchange code.** Every CoinDCX instrument sits on the OpenAlgo exchange `CRYPTO`. The plugin records the broker exchange as `COINDCX`.
* **Quantities in coins.** Quantities are in units of the coin, such as `0.001` BTC, and can be fractional. The lot size stored for each instrument is CoinDCX's quantity step, or its minimum quantity when that is larger.
* **No CNC/MIS/NRML.** CoinDCX has no equity-style product types. The product you pass is forwarded untouched; positions read back as `CNC` for spot and `NRML` for futures.
* **24/7 markets.** A crypto broker's session does not end at the daily logout, and its master contract refreshes on the UTC day (see [Settings for a 24/7 market](#settings-for-a-24-7-market)).

### Symbol format

| Instrument | OpenAlgo symbol | Instrument type |
| --- | --- | --- |
| BTC/INR spot | `BTCINR` | `SPOT` |
| BTC/USDT spot | `BTCUSDT` | `SPOT` |
| BTC perpetual (USDT margin) | `BTCUSDFUT` | `PERPFUT` |
| BTC call, 17 Dec 2026, strike 44250 | `BTC17DEC2644250CE` | `CE` |
| BTC put, 17 Dec 2026, strike 44250 | `BTC17DEC2644250PE` | `PE` |

* **Spot** keeps CoinDCX's market name, such as `BTCINR` or `ETHUSDT`.
* **Perpetuals** are named `{base}USDFUT`, such as `BTCUSDFUT` or `ETHUSDFUT`. The contract is margined in USDT; the `USD` in the name is the platform's naming, the same one Delta Exchange uses, so the option chain, expiry and Greeks tools find an underlying's perpetual by it.
* **Options** use the Indian option format, `[Underlying][Expiry][Strike][CE/PE]`. CoinDCX lists options on BTC, ETH, SOL and XAUT, settled in USDT and expiring at 13:30 IST. They are market data only.

Only active markets are downloaded into the master contract.

### Order types and leverage

| OpenAlgo price type | Spot | Perpetual futures |
| --- | --- | --- |
| `MARKET` | market order | market order |
| `LIMIT` | limit order | limit order |
| `SL` | refused | stop limit, with the trigger price |
| `SL-M` | refused | stop market, with the trigger price |

A futures limit or stop limit order is good till cancelled, or immediate or cancel when you send validity `IOC`.

Leverage for a futures order is taken in this order: the `leverage` field on the order, then the common leverage saved in OpenAlgo's leverage settings, then `COINDCX_DEFAULT_LEVERAGE` in `.env` if you set it. Leverage must be a whole number.

### Funds

Funds are shown in rupees, like the Indian brokers and Delta Exchange. OpenAlgo adds up the INR and USDT balances of your spot and futures wallets, and values the USDT at CoinDCX's live USDT/INR rate. Spot coins other than INR and USDT are not valued. Unrealised P&L comes from your open futures positions at the live price; CoinDCX reports no realised P&L, so that figure stays at 0.

The strategy builder and Telegram show amounts with `$` for crypto brokers, CoinDCX included.

### History

| Kind | Intervals from CoinDCX | Built by OpenAlgo |
| --- | --- | --- |
| Spot | 1m, 15m, 1h, D | 2m, 3m, 5m, 10m and 20m from 1m; 30m from 15m; 2h, 3h and 4h from 1h |
| Perpetual futures | 1m, 5m, 15m, 30m, 1h, 4h, D | the rest from those |
| Options (mark prices, no volume) | 1m, 5m, 1h, D | the rest from those |

Spot history at 1 minute, and the intervals built from it (2m to 20m), reaches back about 41 days: CoinDCX serves 1,000 candles a call and OpenAlgo reads at most 60 pages, so a longer request is cut to the newest 60 pages.

### Rate limits

OpenAlgo paces its calls to CoinDCX to stay inside CoinDCX's published limits, with orders and reads sharing one budget. If CoinDCX answers with HTTP 429, OpenAlgo pauses calls to that host for a while, longer with each repeat, and refuses calls made during the pause at once with a message, instead of retrying into the block.

### API key and secret

CoinDCX has no browser login and no daily token. OpenAlgo signs every request with your API key and secret.

#### Step 1: Create an API key on CoinDCX

Sign in to CoinDCX and open **Settings > API Dashboard**. Create an API key and copy both the **API Key** and the **API Secret**; the secret is shown only once. If you bind the key to an IP address, use the address of the machine OpenAlgo runs on.

#### Step 2: Add the key to OpenAlgo

Either save the key and secret under **Broker Keys** in OpenAlgo, or put them in `.env`:

```
BROKER_API_KEY = 'your_api_key_here'
BROKER_API_SECRET = 'your_api_secret_here'
REDIRECT_URL = 'http://127.0.0.1:5000/coindcx/callback'
```

`coindcx` must be in `VALID_BROKERS` in `.env`. A new install lists it already. An install from before 2.0.4.3 keeps its own list, so add `coindcx` to it:

```
VALID_BROKERS = '...,coindcx,...'
```

#### Step 3: Log in

Click **Login with CoinDCX** on the broker page. OpenAlgo signs a request with the saved key and secret and checks it against CoinDCX. If CoinDCX rejects it, OpenAlgo says so: check the key, the secret and any IP binding on the key.

### Settings for a 24/7 market

OpenAlgo treats CoinDCX as a crypto broker on its own: once you log in to it, the session is not ended by the daily logout, and the master contract cache follows the UTC day. You can still set the two crypto settings in `.env`, as for Delta Exchange:

```
# Crypto markets run 24/7, so skip the daily session logout
DISABLE_SESSION_EXPIRY = 'true'

# Master contract cache boundary, in UTC rather than IST
CRYPTO_MASTER_CONTRACT_CUTOFF_TIME = '00:00'
```

`CRYPTO_MASTER_CONTRACT_CUTOFF_TIME` defaults to `00:00` UTC: the first login of each UTC day fetches a fresh instrument list and later logins that day reuse it.

Protect your API key and secret, handle refused orders and API errors in your strategy, and start with small quantities. You remain responsible for the legal, tax and account rules that apply to your trading.
