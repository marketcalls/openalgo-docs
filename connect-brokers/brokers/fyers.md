# Fyers

{% hint style="info" %}
Use [Broker Configuration and Login](../broker-configuration.md) to save these credentials in OpenAlgo and connect the broker. The `.env` examples below remain supported; `.env` keys for the selected broker take precedence over database-saved keys.
{% endhint %}

Fyers is a cutting-edge technology-driven brokerage firm that offers a comprehensive trading and investment platform. Renowned for their user-friendly applications and robust trading tools, Fyers aims to provide traders with an efficient and streamlined trading experience. They cater to a wide spectrum of users from casual investors to active day traders with services designed to accommodate various trading styles and strategies.



{% embed url="https://www.youtube.com/watch?v=lintXPX5LzE" %}

For developers and algo traders interested in leveraging the Fyers API, the integration process typically includes the following steps:

<figure><img src="../../.gitbook/assets/Fyers App Details.png" alt=""><figcaption></figcaption></figure>

1. **Navigate to the Fyers MyAPI Dashboard**: Access the [MyAPI Dashboard](https://myapi.fyers.in/dashboard). This dashboard is the central hub for all API-related activities.
2. **Create an Application**: Within the dashboard, there's an option to 'Create App'. This is the initial step in registering a new application that will interact with the Fyers platform through the API.
3. **Fill in Application Details**: You'll be prompted to provide essential details about your application such as the App Name and Redirect URL. The Redirect URL is critical as it's used for securely redirecting users after they have authenticated with Fyers.
4. **Optional App Description and Logo**: Although optional, adding a description and a logo for your app is recommended as it provides users with additional information about your application's purpose and branding.
5. **Save Changes**: Once all the information is provided, save the changes to register the application with Fyers.
6. **Copy the App Credentials**: After saving your app, you'll receive an APP ID (apikey) and a Secret ID (apisecret). These credentials are essential for authenticating API requests and should be stored securely.
7. **Utilize in .env File**: The obtained credentials, along with the Redirect URL, are typically used in a .env file for environment variables which your application can use to interact with the API.

<figure><img src="../../.gitbook/assets/Fyers App Credentials.png" alt=""><figcaption></figcaption></figure>

Here is a sample of how the details would appear in a .env file for reference:

```bash
BROKER_API_KEY = 'your_api_key_here'
BROKER_API_SECRET = 'your_api_secret_here'
REDIRECT_URL = 'http://127.0.0.1:5000/fyers/callback'
```

Integrating with Fyers API marks the beginning of a new realm of possibilities for automated and algorithmic trading strategies, offering traders and developers a sophisticated platform to tap into market opportunities with agility and precision. To maximize the potential of the Fyers API, it's crucial to adhere to best practices for API integration. This includes being vigilant about handling rate limits, ensuring the secure management of API keys, and implementing comprehensive error handling and logging mechanisms. By doing so, one can ensure a reliable and effective trading experience that leverages the full capabilities of Fyers' advanced trading infrastructure.

<br>

### API Plan

Fyers sets its API limits by plan. Choose yours under **API plan** on [Broker Configuration](../broker-configuration.md): **Standard** or **Prime**. Choose Prime only if your Fyers account has a FYERS Prime API subscription. The choice applies at once and does not sign you out.

OpenAlgo paces Fyers requests to stay within the chosen plan's limits, per second and over a rolling minute. Market data has its own budget, so a burst of quotes never queues an order behind it.

| Requests | Standard | Prime |
| --- | --- | --- |
| Market data (quotes, depth, history, option chain) | 5 a second, 50 a minute, 5,000 a day | 10 a second, 500 a minute, 500,000 a day |
| Orders and account | 10 a second, 200 a minute, 100,000 a day | 10 a second, 500 a minute, 500,000 a day |

Until you choose a plan, requests are paced for Standard. Pacing a Prime account as Standard is only slower, while pacing a Standard account as Prime can get it blocked: Fyers blocks an account for the rest of the day once it goes over the per-minute limit more than three times.

**Streaming symbols.** Fyers caps how many symbols one user may stream on its market data feed, across all connections together: **100 on Standard** and **5,000 on Prime**. OpenAlgo checks the cap when a symbol is subscribed. A symbol over the cap is refused with an error that names the plan and the counts, instead of being acknowledged and never streaming, for example:

> Fyers Standard plan streams at most 100 symbols per user, all connections together. 100 are in use, so NSE:SBIN was not subscribed. Unsubscribe other symbols or choose Prime on Broker Configuration if your Fyers API subscription is Prime.

Symbols already streaming are never dropped to make room, a change of plan included. Fyers has no unsubscribe message on this feed, so a symbol you unsubscribe keeps counting until the feed reconnects, and the refusal says how many are held that way. The streaming limits live in `broker/fyers/fyers_ws_limits.toml`; restart OpenAlgo after editing it. A missing or invalid file stops the Fyers feed with an error that names the file.

**50-level market depth.** Fyers streams 50 levels for NSE and NFO symbols: **1 symbol on Standard**, and on Prime 5 per connection, **15 in all**. A symbol past the limit gets 5 levels. Ask for it with `:50` after the symbol, such as `TCS:50`, or open `/websocket/test/50` on your OpenAlgo server. See [Depth levels](../../api-documentation/v1/websockets.md#depth-levels-5-20-30-50-and-200).

**Long daily history of futures.** Fyers sends open interest only with candles from about January 2024. After 2.0.4.4, a daily chart that goes back further loads in full, with an open interest of zero on the older candles. Before that, such a request failed and the chart stayed empty.

### Save the Keys in OpenAlgo

1. Open **Broker Configuration** (`/broker/config`) from the Select Broker page or from **Profile > Broker**.
2. Choose **Fyers** in the **Broker** list.
3. Enter **App ID** and **App Secret**.
4. Register the **Redirect URL** shown on the page in your Fyers app, exactly as it appears.
5. Choose your **API plan** (Standard or Prime). It is saved at once and does not sign you out.
6. Choose **Save**, go back to **Select Broker** and choose **Login with Fyers**.

<figure><img src="../../.gitbook/assets/openalgo-ui-broker-config-fyers.png" alt="Broker Configuration page with Fyers selected, showing the App ID, App Secret, Redirect URL and API plan fields and the Save button"><figcaption></figcaption></figure>

The screenshot is from a local installation with no keys saved yet. Your Redirect URL follows the address of your own OpenAlgo server.

### Supported Exchanges

OpenAlgo reads this plugin's exchange list from `broker/fyers/plugin.json` and serves it to the app, so symbol search, the Strategy Builder and the tools pages only offer what the plugin actually handles.

* **Tradable:** `NSE`, `BSE`, `NFO`, `BFO`, `CDS`, `MCX`
* **Index feeds:** `NSE_INDEX`, `BSE_INDEX`
