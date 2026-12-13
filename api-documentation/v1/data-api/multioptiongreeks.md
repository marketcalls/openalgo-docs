# Multi Option Greeks

Calculate Black-76 Greeks and implied volatility for 1 to 50 option symbols. The service batches option quote retrieval, reuses underlying quotes, and uses a per-expiry synthetic forward when available, with spot as fallback.

## Endpoint

```http
POST /api/v1/multioptiongreeks
```

```bash
curl -X POST 'http://127.0.0.1:5000/api/v1/multioptiongreeks' \
  -H 'Content-Type: application/json' \
  -d '{
    "apikey": "<your_app_apikey>",
    "symbols": [
      {"symbol": "NIFTY30JUL2625000CE", "exchange": "NFO"},
      {"symbol": "NIFTY30JUL2625000PE", "exchange": "NFO"}
    ],
    "interest_rate": 7.0,
    "expiry_time": "15:30"
  }'
```

## Request

| Field | Required | Description |
|---|---:|---|
| `apikey` | Yes | OpenAlgo API key |
| `symbols` | Yes | Array containing 1 to 50 option requests |
| `interest_rate` | No | Common annualized rate from 0 to 100 percent |
| `expiry_time` | No | Common expiry time in `HH:MM` form |

These four fields are the complete top-level `MultiOptionGreeksSchema`. Any other top-level field returns HTTP 400. There is no per-item `interest_rate` and no per-item `expiry_time`: both are set once for the whole batch.

Each `symbols` item requires `symbol` and `exchange`. Valid exchanges are the derivatives list: `NFO`, `BFO`, `MCX`, `CDS`, `NCO`, `BCD`, `NCDEX`, and `CRYPTO`. Optional `underlying_symbol` and `underlying_exchange` override underlying resolution for that item. Those four keys are the whole item schema; anything else returns HTTP 400 for the entire request.

This endpoint uses the shared `API_RATE_LIMIT`, not the `GREEKS_RATE_LIMIT` that the single-symbol [Option Greeks](./optiongreeks.md) endpoint uses.

## Response

```json
{
  "status": "success",
  "data": [
    {
      "status": "success",
      "symbol": "NIFTY30JUL2625000CE",
      "exchange": "NFO",
      "underlying": "NIFTY",
      "strike": 25000.0,
      "option_type": "CE",
      "expiry_date": "30-Jul-2026",
      "days_to_expiry": 28.5071,
      "spot_price": 25966.05,
      "option_price": 435,
      "interest_rate": 7.0,
      "implied_volatility": 15.25,
      "greeks": {
        "delta": 0.52,
        "gamma": 0.0001,
        "theta": -4.97,
        "vega": 30.76,
        "rho": 0.001
      }
    },
    {
      "status": "success",
      "symbol": "NIFTY30JUL2625000PE",
      "exchange": "NFO",
      "underlying": "NIFTY",
      "strike": 25000.0,
      "option_type": "PE",
      "expiry_date": "30-Jul-2026",
      "days_to_expiry": 28.5071,
      "spot_price": 25966.05,
      "option_price": 128.4,
      "interest_rate": 7.0,
      "implied_volatility": 14.9,
      "greeks": {
        "delta": -0.48,
        "gamma": 0.0001,
        "theta": -4.12,
        "vega": 30.41,
        "rho": -0.001
      }
    }
  ],
  "summary": {"total": 2, "success": 2, "failed": 0}
}
```

Each successful item carries the same field set as the single-symbol [Option Greeks](./optiongreeks.md) response. Failed items carry only `status`, `symbol`, `exchange`, and `message`. Items are returned in the order they were requested.

### Top-Level Status Is Three-Valued

| `status` | Meaning |
|---|---|
| `success` | Every symbol succeeded |
| `partial` | At least one succeeded and at least one failed |
| `error` | Every symbol failed |

Do not test for `status == "success"` alone. When any item fails, the response also gains a `message` string summarizing up to three distinct failure reasons. Always read `summary` and inspect the per-item `status`.

All three cases return HTTP 200, including `status: "error"` where every symbol failed. The HTTP status code is not a usable signal for per-symbol outcomes.

Three kinds of leg do not fail the request even though no volatility is solved for them. Each answers as [OptionGreeks](optiongreeks.md) does: a success with its intrinsic value, `implied_volatility` null and a `note` saying which case it is.

| Leg | `time_value` | `delta` | `gamma`, `theta`, `vega`, `rho` |
|---|---|---|---|
| Before its cut-off, with an IV that is not reported: its price needs more than 500 percent volatility with under a day to expiry (most likely a last trade from earlier), or no volatility gives it (a call at or above the forward, a put at or above the strike) | the price less its intrinsic value | 1 (call) or -1 (put) in the money, 0 out of it | 0 |
| Between its expiry cut-off and the close of that day's session | 0 | 1 or -1 only for an in-the-money leg that is settled by delivery, else 0 | 0 |
| Expired: its expiry session has closed | 0 | 0, since the option no longer exists | 0 |

So a deep in-the-money leg in the last minutes keeps its full delta in the basket, a basket's delta between 15:30 and 15:45 on a stock expiry day counts the legs that will be delivered, a settled index leg adds nothing, and an expired leg adds nothing.

**Back to**: [API documentation](../README.md)
