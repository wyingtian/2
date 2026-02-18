# Crypto Price Tracker

A lightweight, zero-dependency web page that displays live cryptocurrency prices and exchange spreads.

## Features

- Live BTC, ETH, and LTC prices from **Coinbase** and **Kraken**
- Price spread calculation between exchanges (with % difference)
- Auto-refreshes every 30 seconds
- Dark-mode UI, fully responsive
- No build step — open `index.html` directly in a browser

## Usage

Just open `index.html` in any modern browser. No server or dependencies required.

```
open index.html
```

## How It Works

On load (and every 30 s), the page fetches prices in parallel from two public APIs:

| Exchange | API |
|----------|-----|
| Coinbase | `https://api.coinbase.com/v2/prices/{pair}/spot` |
| Kraken   | `https://api.kraken.com/0/public/Ticker?pair={pair}` |

The spread row shows `Coinbase − Kraken` in USD and as a percentage. Green means Coinbase is higher; red means Kraken is higher.

## Deployment

The site is deployed via GitHub Pages. The `CNAME` file points to the custom domain.
