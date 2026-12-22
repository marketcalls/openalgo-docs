# RMoney (XTS)

{% hint style="info" %}
Use [Broker Configuration and Login](../broker-configuration.md) to save these credentials in OpenAlgo and connect the broker. The `.env` examples below remain supported; `.env` keys for the selected broker take precedence over database-saved keys.
{% endhint %}

### RMoney - (Raghunandan Capital Pvt Ltd) Broker Integration

RMoney is a Gandhinagar(Gujarat)-based deep discount broker that provides API access via the XTS (Symphony Fintech) platform. This guide will help you integrate RMoney with OpenAlgo.

#### **Step 1: Create API Applications**

&#x20;Login to [https://xts.rmoneyindia.co.in/dashboard#!/login](https://xts.rmoneyindia.co.in/dashboard#!/login)

<figure><img src="../../.gitbook/assets/Rmoney9.png" alt=""><figcaption></figcaption></figure>

Once logged in:

1. Go to `My App` > `Create New Application`
2. Create two separate apps:

* **Interactive Order API**
* **Market Data API**

<figure><img src="../../.gitbook/assets/Rmoney4 (1).png" alt=""><figcaption></figcaption></figure>

**Details to Fill:**

* **App Name**: OpenAlgo
* **App Description**: OpenAlgo
* **Redirect URL**: leave it empty. OpenAlgo logs in with your saved keys and does not use a redirect.
* **Company Name**: OpenAlgo (or your own)
* Choose the correct **API Package** depending on the app (Order or Market Data).

<figure><img src="../../.gitbook/assets/Rmoney7.png" alt=""><figcaption></figcaption></figure>

#### Step 2: Save Your Keys

OpenAlgo needs all four keys from your developer dashboard: the key and secret of the Interactive Order app, and the key and secret of the Market Data app. Save them on the broker page (Interactive App Key, Interactive Secret Key, Market Data App Key, Market Data Secret Key), or put them in `.env`:

```
# Broker Configuration
BROKER_API_KEY = 'YOUR_INTERACTIVE_ORDER_API_KEY'
BROKER_API_SECRET = 'YOUR_INTERACTIVE_ORDER_API_SECRET'

BROKER_API_KEY_MARKET = 'YOUR_MARKET_DATA_API_KEY'
BROKER_API_SECRET_MARKET = 'YOUR_MARKET_DATA_API_SECRET'
```

{% hint style="warning" %}
**Upgrading from 2.0.4.2 or earlier:** RMoney used to log in through the XTS redirect and did not need the Interactive secret. From 2.0.4.3 the login uses the Interactive secret, so save it (or set `BROKER_API_SECRET`) before you log in. `REDIRECT_URL` is no longer used for RMoney and can stay as it is.
{% endhint %}

#### **Step 3: Start OpenAlgo and Log In**

Once your keys are saved and your apps are Active, start OpenAlgo and choose **Login with RMoney**. OpenAlgo signs you in with one click using the saved keys; there is no RMoney login page to visit.

The orders and the live feed share one market-data session, and order updates stream from RMoney's Interactive socket, so fills and rejections show without waiting for the next poll.

Ensure you have installed dependencies and set up the broker configuration properly. OpenAlgo will now be able to place orders and fetch market data through RMoney's XTS API.

This completes the integration process for RMoney broker with OpenAlgo.

Integrating OpenAlgo with RMoney’s XTS API empowers traders and developers to automate and streamline their trading workflows with precision and speed. Users can build robust trading systems capable of reacting to market conditions in real time. Always ensure secure handling of API credentials, implement proper error handling, and monitor your integration to maintain reliability and compliance.

### Save the Keys in OpenAlgo

1. Open **Broker Configuration** (`/broker/config`) from the Select Broker page or from **Profile > Broker**.
2. Choose **RMoney** in the **Broker** list.
3. Enter **Interactive App Key**, **Interactive Secret Key**, **Market Data App Key** (optional) and **Market Data Secret Key** (optional).
4. Choose **Save**, go back to **Select Broker** and choose **Login with RMoney**.

<figure><img src="../../.gitbook/assets/openalgo-ui-broker-config-rmoney.png" alt="Broker Configuration page with RMoney selected, showing the Interactive App Key, Interactive Secret Key, Market Data App Key and Market Data Secret Key fields and the Save button"><figcaption></figcaption></figure>

The screenshot is from a local installation with no keys saved yet.

### Supported Exchanges

OpenAlgo reads this plugin's exchange list from `broker/rmoney/plugin.json` and serves it to the app, so symbol search, the Strategy Builder and the tools pages only offer what the plugin actually handles.

* **Tradable:** `NSE`, `BSE`, `NFO`, `BFO`
* **Index feeds:** `NSE_INDEX`, `BSE_INDEX`
