# CoinDCX

OpenAlgo's `coindcx` plugin connects OpenAlgo to CoinDCX, an Indian crypto exchange. Its `plugin.json` declares broker type `crypto`, exchange `CRYPTO`, and leverage configuration support. The adapter maps CoinDCX spot, futures and options data into OpenAlgo's normalized interfaces, so the same API calls, charts and tools you use for other brokers work here.

Product availability, fees, API-key requirements and account eligibility are controlled by CoinDCX and can change. OpenAlgo does not provide legal or tax classification; verify current CoinDCX documentation and the rules that apply to your location before trading.

### How CoinDCX differs from a securities broker

CoinDCX behaves differently from the Indian securities brokers in these ways:

* **One exchange code.** Spot pairs, perpetual futures and options all sit on the single OpenAlgo exchange `CRYPTO`. There is no NSE/BSE/NFO split.
* **Fractional quantities.** Quantities are in coin units, not shares or whole lots. A `BTCUSDFUT` lot is `0.001` BTC, so quantity `0.001` is one lot and `0.002` is two. A BTC option lot is `0.01`.
* **Three kinds of instrument.**

| Type              | Example symbol                | Notes                                    |
| ----------------- | ----------------------------- | ---------------------------------------- |
| Spot              | `BTCINR`, `TRXINR`, `BTCUSDT` | Traded against INR or USDT               |
| Perpetual futures | `BTCUSDFUT`, `TRXUSDFUT`      | USDT margined, with leverage             |
| Options           | `BTC19DEC2644500CE`           | Prices, chain and tools only (see below) |

* **Options are read-only.** CoinDCX has no API for option orders. OpenAlgo shows option quotes, depth, candles, the option chain and the option tools, but an option order is refused with a clear message. Place option orders in the CoinDCX app or website.
* **Trading around the clock.** The market is open 24 hours a day, 7 days a week, so there is no session open or close.

### Order types and leverage

| Market  | Order types                     |
| ------- | ------------------------------- |
| Spot    | `MARKET`, `LIMIT`               |
| Futures | `MARKET`, `LIMIT`, `SL`, `SL-M` |

* Spot does not support stop orders (`SL`, `SL-M`). OpenAlgo refuses them with a plain message instead of sending them.
* Use product `NRML` or `MIS` for futures.
* Futures are USDT margined. Move USDT into your CoinDCX **futures wallet** before trading. An INR balance in the futures wallet cannot back a USDT contract, and an order with no USDT there returns `Insufficient funds`.
* **Leverage** is taken in this order: the `leverage` field in the order request, then the leverage you set on the OpenAlgo leverage configuration page, then the `COINDCX_DEFAULT_LEVERAGE` environment variable. If none is set, no leverage is sent.
* Modify supports a price change on `LIMIT` orders. Cancel, cancel all, close all positions and smart order are supported.

Example, a futures limit order for one BTC lot:

```json
{
  "apikey": "<your OpenAlgo API key>",
  "strategy": "Crypto Strategy",
  "exchange": "CRYPTO",
  "symbol": "BTCUSDFUT",
  "action": "BUY",
  "product": "NRML",
  "pricetype": "LIMIT",
  "quantity": "0.001",
  "price": "41000",
  "trigger_price": "0",
  "disclosed_quantity": "0"
}
```

### Instruments in the master contract

The master contract is downloaded from CoinDCX after login and holds spot pairs, perpetual futures, and call and put options. Futures symbols end in `FUT`. Option symbols follow the pattern `BTC19DEC2644500CE` (underlying, expiry, strike, `CE` or `PE`). Options expire at 08:00 UTC and exist only from listing to expiry.

### Funds

The Dashboard shows one balance in INR. It adds your spot INR and spot USDT to your futures wallet (INR and USDT), valuing USDT at the live USDT/INR price. Other coins you hold, such as TRX, are not counted.

### API Key Registration

#### Step 1: Log in to CoinDCX

Go to [coindcx.com](https://coindcx.com) and log in. Complete KYC if you have not already.

<figure><img src="../../.gitbook/assets/coindex7.png" alt=""><figcaption></figcaption></figure>

#### Step 2: Open the API Dashboard

Click your profile, then choose **Profile** and **API Dashboard** from the left menu.

<figure><img src="../../.gitbook/assets/coindcv8.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/coindcx9.png" alt=""><figcaption></figcaption></figure>

#### Step 3: Create a new API key

Click **Create API Key** and fill in the form:

* **Label:** a name for the key (2 to 64 characters).
* **Bind IP address:** CoinDCX binds the key to an IP address. Enter the public IP of the machine that runs OpenAlgo. Calls from any other IP are rejected. To allowlist more than one IP, contact CoinDCX support.

Click **Send OTP**, enter the code, and confirm. Enable the trading permissions the key needs.

<figure><img src="../../.gitbook/assets/coindcx10.png" alt=""><figcaption></figcaption></figure>

#### Step 4: Save the API key and secret

CoinDCX shows the secret once. Copy the API key and the secret and keep them private. Never share them or post them in screenshots. In OpenAlgo, open **Broker Configuration**, choose CoinDCX, and save the key and the secret, then log in with CoinDCX.

```
BROKER_API_KEY = 'your_api_key_here'
BROKER_API_SECRET = 'your_api_secret_here'
REDIRECT_URL = 'http://127.0.0.1:5000/coindcx/callback'
```

If a key is ever exposed, delete it in the CoinDCX API Dashboard and create a new one.

### Save the Keys in OpenAlgo

1. Open **Broker Configuration** (`/broker/config`) from the Select Broker page or from **Profile > Broker**.
2. Choose **CoinDCX** in the **Broker** list.
3. Enter **API Key** and **API Secret**.
4. Choose **Save**, go back to **Select Broker** and choose **Login with CoinDCX**.

<figure><img src="../../.gitbook/assets/openalgo-ui-broker-config-coindcx.png" alt="Broker Configuration page with CoinDCX selected, showing the API Key and API Secret fields and the Save button"><figcaption></figcaption></figure>

The screenshot is from a local installation with no keys saved yet.

### Rate limits

CoinDCX limits API calls, so OpenAlgo paces its own requests to stay under them. Avoid running many chart or option-tool pages at once, because heavy bursts can get your IP blocked for a while.

### Settings for a 24/7 market

* Set no session timings. Orders and streaming run at any hour.
* Charts use the `CRYPTO` exchange and show candles around the clock.
* Because the market never closes, do not rely on an end-of-day square-off. Close positions yourself or from your strategy.
