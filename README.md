# Zerodha Live Implied Volatility

Streams live NIFTY option prices from Zerodha's Kite Connect API and calculates the implied volatility of each option as prices change.

## How it works

1. Logs in to Kite Connect and saves the daily access token.
2. Finds the calls and puts for one expiry, and keeps 12 strikes on each side of the index level.
3. Streams prices over a WebSocket connection.
4. Calculates implied volatility with Newton-Raphson, and falls back to Brent's method if it fails.
5. Saves every update to a CSV file and summarises the latest values by strike.

Puts are converted to calls with put-call parity, so one solver handles both. The notebook only reads market data and does not place orders.

## Setup

You need a Zerodha account and a Kite Connect app with access to live market data. Set your credentials as environment variables, and never write them in the notebook:

```powershell
$env:KITE_API_KEY = "your_api_key"
$env:KITE_API_SECRET = "your_api_secret"
pip install -r requirements.txt
jupyter lab
```

Then change `expiry_date` to a current expiry, and follow the login steps in the notebook.

## Limitations

- Implied volatility uses last traded prices, which can be old for options that rarely trade.
- The risk-free rate is fixed at 8%, and dividends are ignored.
- The computer's clock must be set to Indian time.
