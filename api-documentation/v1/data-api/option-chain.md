# OptionChain

Get the complete option chain for a given underlying and expiry, including quotes for all strikes.

## Endpoint URL

```http
Local Host   :  POST http://127.0.0.1:5000/api/v1/optionchain
Ngrok Domain :  POST https://<your-ngrok-domain>.ngrok-free.app/api/v1/optionchain
Custom Domain:  POST https://<your-custom-domain>/api/v1/optionchain
```

## Sample API Request

```json
{
  "apikey": "<your_app_apikey>",
  "underlying": "NIFTY",
  "exchange": "NSE_INDEX",
  "expiry_date": "30DEC25",
  "strike_count": 10
}
```

## Sample cURL Request

```bash
curl -X POST http://127.0.0.1:5000/api/v1/optionchain \
  -H 'Content-Type: application/json' \
  -d '{
  "apikey": "<your_app_apikey>",
  "underlying": "NIFTY",
  "exchange": "NSE_INDEX",
  "expiry_date": "30DEC25",
  "strike_count": 10
}'
```

## Sample API Response

```json
{
  "status": "success",
  "underlying": "NIFTY",
  "underlying_symbol": "NIFTY",
  "underlying_exchange": "NSE_INDEX",
  "underlying_ltp": 26215.55,
  "underlying_prev_close": 26150.3,
  "expiry_date": "30DEC25",
  "expiry_ts": 1767087000,
  "server_ts": 1766115900,
  "atm_strike": 26200.0,
  "quotes_included": true,
  "greeks_included": false,
  "forward_price": null,
  "forward_source": null,
  "chain": [
    {
      "strike": 26100.0,
      "ce": {
        "symbol": "NIFTY30DEC2526100CE",
        "label": "ITM2",
        "ltp": 490,
        "bid": 490,
        "ask": 491,
        "bid_qty": 375,
        "ask_qty": 150,
        "open": 540,
        "high": 571,
        "low": 444.75,
        "prev_close": 496.8,
        "volume": 1195800,
        "oi": 0,
        "lotsize": 65,
        "tick_size": 0.05
      },
      "pe": {
        "symbol": "NIFTY30DEC2526100PE",
        "label": "OTM2",
        "ltp": 193,
        "bid": 191.2,
        "ask": 193,
        "open": 204.1,
        "high": 229.95,
        "low": 175.6,
        "prev_close": 215.95,
        "volume": 1832700,
        "oi": 0,
        "lotsize": 65,
        "tick_size": 0.05
      }
    },
    {
      "strike": 26200.0,
      "ce": {
        "symbol": "NIFTY30DEC2526200CE",
        "label": "ATM",
        "ltp": 427,
        "bid": 425.05,
        "ask": 427,
        "open": 449.95,
        "high": 503.5,
        "low": 384,
        "prev_close": 433.2,
        "volume": 2994000,
        "oi": 0,
        "lotsize": 65,
        "tick_size": 0.05
      },
      "pe": {
        "symbol": "NIFTY30DEC2526200PE",
        "label": "ATM",
        "ltp": 227.4,
        "bid": 227.35,
        "ask": 228.5,
        "open": 251.9,
        "high": 269.15,
        "low": 205.95,
        "prev_close": 251.9,
        "volume": 3745350,
        "oi": 0,
        "lotsize": 65,
        "tick_size": 0.05
      }
    },
    {
      "strike": 26300.0,
      "ce": {
        "symbol": "NIFTY30DEC2526300CE",
        "label": "OTM2",
        "ltp": 367.55,
        "bid": 364,
        "ask": 367.55,
        "open": 378,
        "high": 437.4,
        "low": 327.25,
        "prev_close": 371.45,
        "volume": 2416350,
        "oi": 0,
        "lotsize": 65,
        "tick_size": 0.05
      },
      "pe": {
        "symbol": "NIFTY30DEC2526300PE",
        "label": "ITM2",
        "ltp": 266,
        "bid": 264.2,
        "ask": 266.5,
        "open": 263.1,
        "high": 311.55,
        "low": 240,
        "prev_close": 289.85,
        "volume": 2891100,
        "oi": 0,
        "lotsize": 65,
        "tick_size": 0.05
      }
    }
  ]
}
```

## Request Body

| Parameter | Description | Mandatory/Optional | Default Value |
|-----------|-------------|-------------------|---------------|
| apikey | Your OpenAlgo API key | Mandatory | - |
| underlying | Underlying symbol (NIFTY, BANKNIFTY, SENSEX) | Mandatory | - |
| exchange | Underlying exchange. Any value in the shared `VALID_EXCHANGES` list | Mandatory | - |
| expiry_date | Expiry date in DDMMMYY format | Mandatory | - |
| strike_count | Number of strikes above and below ATM, 1 to 100, or `null` | Optional | All strikes |
| with_greeks | When `true`, attaches `implied_volatility`, `delta`, `gamma`, `theta`, and `vega` to every CE and PE leg, computed from the quotes already fetched | Optional | `false` |
| interest_rate | Annualized risk-free rate as a percentage, 0 to 100. Used only when `with_greeks` is `true` | Optional | `0` |

These seven fields are the complete `OptionChainSchema`. Any other field returns HTTP 400.

Broker adapters may use an optimized option-chain call; otherwise the service resolves contracts locally and retrieves quotes through the normalized market-data layer.

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| status | string | "success" or "error" |
| underlying | string | Underlying base symbol |
| underlying_symbol | string | The exact symbol whose quote was used as the reference price |
| underlying_exchange | string | The exchange that reference quote came from |
| underlying_ltp | number | Current underlying price |
| underlying_prev_close | number | Underlying previous close |
| expiry_date | string | Expiry date in DDMMMYY format |
| expiry_ts | number | Exact expiry instant as a Unix epoch value in seconds, or `null` if it could not be derived |
| server_ts | number | Server time as a Unix epoch value in seconds, so a client can correct for its own clock skew before computing time to expiry |
| atm_strike | number | At-the-money strike price |
| quotes_included | boolean | Whether live quotes were attached to the legs |
| greeks_included | boolean | Whether Greeks were attached, that is `with_greeks` was true and quotes were available |
| forward_price | number \| null | Forward price used for the Greeks, or `null` when Greeks were not computed |
| forward_source | string \| null | Where `forward_price` came from: `atm_pair` (the ATM call and put, which agree with the underlying or with most of the strikes around them), `atm_pair_unconfirmed` (the ATM call and put, away from the underlying with too few priced strikes around them to confirm or outvote them), `strikes_around_atm` (most of the strikes around the ATM pair agree with one another and not with it, or it has no price, and their median is used) or `underlying` (the ATM call or put has no price and the strikes around them give no forward the underlying LTP supports, so the underlying LTP is used). `null` when Greeks were not requested |
| chain | array | Array of strike data |

### Chain Array Fields

| Field | Type | Description |
|-------|------|-------------|
| strike | number | Strike price |
| ce | object | Call option data, or `null` when no CE contract exists at that strike |
| pe | object | Put option data, or `null` when no PE contract exists at that strike |

### Option Data Fields

| Field | Type | Description |
|-------|------|-------------|
| symbol | string | Option symbol |
| label | string | ATM, ITM1, ITM2..., OTM1, OTM2... |
| ltp | number | Last traded price |
| bid | number | Best bid price |
| ask | number | Best ask price |
| bid_qty | number | Quantity at the best bid |
| ask_qty | number | Quantity at the best ask |
| open | number | Day's open |
| high | number | Day's high |
| low | number | Day's low |
| prev_close | number | Previous close |
| volume | number | Trading volume |
| oi | number | Open interest |
| lotsize | number | Lot size |
| tick_size | number | Tick size |
| implied_volatility | number \| null | Only when `with_greeks` is true; null on a leg whose IV is not reported (see `greeks_note`) |
| delta | number | Only when `with_greeks` is true |
| gamma | number | Only when `with_greeks` is true |
| theta | number | Only when `with_greeks` is true |
| vega | number | Only when `with_greeks` is true |
| greeks_note | string | On a leg whose IV is not reported: its price needs more than 500 percent volatility with under a day to expiry (a last trade from earlier), or no volatility gives it. `implied_volatility` is then null and the Greeks are those of a leg worth its intrinsic value: delta 1 or -1 in the money, 0 out of it, gamma, theta and vega 0 |

There is no `rho` on chain legs. Use [Option Greeks](./optiongreeks.md) for a single contract when you need it.

## Greeks

Greeks are priced with the Black-76 model, which is the correct model for options on futures and forwards and therefore for Indian F&O. They are computed from the quotes the request has already fetched, so `with_greeks` adds **no extra broker calls**: the whole ladder is solved in a single vectorized pass.

- **Priced off the forward, not spot.** The forward comes from the ATM call and put via put-call parity (`forward = strike + call - put`). When the ATM legs are unpriced, two or more of the pairs around the ATM strike that agree with one another within 2%, and are most of those priced, give their median instead, provided it sits no more than 2% below the underlying LTP or 2% plus carry above it: an untraded ATM leg marks a thin chain, where the strikes around it may all hold an old price. Failing that the underlying LTP is used. Indian index futures trade at a premium to spot, so pricing against spot would bias every delta.
- **The ATM pair is checked before it is used, and replaced only on evidence that it is wrong.** A forward no more than 2% below the underlying LTP, or 2% plus 10% a year of carry for the time left to expiry above it, is used as it is. Interest only lifts a forward, so no carry is allowed below the underlying. One further away is a far expiry's carry, an MCX month quoted beside another month's future, or a stale or wrong price in the pair, so the priced pairs of the two strikes either side are asked. When most of the priced pairs in that window, the ATM pair counted, agree with one another within 2% and not with the ATM pair, their median is the forward. Anything short of that, a lone ATM pair or a tie included, leaves the ATM pair as the forward: too little to judge it by is never a reason to replace it. `forward_source` says which of these happened.
- **What the check does not catch.** A wrong ATM price that moves the forward by less than the allowance (2% below the underlying, 2% plus carry above it) is used as before. Two days from expiry 2% of the underlying is more than twice an index's ATM straddle, so a stale ATM leg inside it still moves every Greek. An ATM pair with too few priced strikes around it is used unconfirmed, and the check reads last traded prices, so strikes that all last traded before a large move can outvote a fresh ATM pair the underlying does not vouch for.
- **Units match `/api/v1/optiongreeks`.** Vega is per 1% change in volatility and theta is per calendar day, so no conversion is needed.
- **Time to expiry** is the real time left to the exchange cut-off: 15:30 IST for NFO and BFO, 12:30 for CDS, the close of that day's session in the market calendar for MCX and NCO, 17:30 for CRYPTO (21:30 for XAUT). `expiry_ts` exposes that instant so a client can compute its own time to expiry without re-deriving the policy. For NFO and BFO the cut-off is when the settlement price of an expiring contract is fixed, for index and stock options alike; a stock option trades on to 15:45 on its expiry day with no time value left.
- **From the cut-off to the close of that day's session** the legs carry no `implied_volatility`, zero `gamma`, `theta` and `vega`, and a `delta` of 1 (call) or -1 (put) for an in-the-money leg that is settled by delivery (a stock option) and 0 for every other leg. In or out of the money is judged against `forward_price`, because the exchange's settlement price is not available to the server. After the session has closed the chain has expired and its legs carry no Greeks. See [OptionGreeks](optiongreeks.md).
- **Legs with no time value**, priced at or below intrinsic, return `implied_volatility: 0` with a delta of `1` or `-1` and the remaining Greeks `0`, rather than an error. An out-of-the-money leg whose volatility will not converge returns a delta of `0`.
- **`interest_rate` defaults to 0.** Set it explicitly if you want discounting applied.

## Notes

- Without **strike_count**, returns the **entire option chain** for the expiry
- The **label** field indicates whether the option is ATM, ITM, or OTM
- For CE options: strikes below ATM are ITM, above are OTM
- For PE options: strikes above ATM are ITM, below are OTM
- Use this for **options analysis** and **strategy selection**
- Greeks are skipped, and `greeks_included` comes back `false`, when the expiry instant cannot be derived or the chain has already expired

## Use Cases

- **Option analysis**: View premiums across strikes
- **Strategy selection**: Find suitable strikes for spreads/strangles
- **Volatility analysis**: Compare premiums at different strikes

---

**Back to**: [API Documentation](../README.md)
