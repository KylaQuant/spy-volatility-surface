# SPY implied volatility surface

A 3D implied volatility surface for SPY (the S&P 500 fund), built from real option prices with Python.

**Live demo:** https://huggingface.co/spaces/KylaQuant/spy-vol-surface (drag to rotate, hover for values)

![SPY implied volatility surface](vol_surface.png)

## What it shows

- **Skew:** implied volatility rises sharply for strikes below the forward price. Protection against a market fall costs much more than a bet on a rise of the same size, because investors pay up to insure against crashes.
- **Steeper skew for short-dated options:** the rise on the left is sharpest for the nearest expiries and flattens out further ahead.
- **Sanity check against the VIX:** the 30-day at-the-money implied vol from this surface was **22.1%**, against a VIX of **24.6%** (last available close, 14 Dec 2026). The VIX normally sits a little above at-the-money vol because it also includes the expensive crash-protection options. The two figures come from consecutive trading days, so this is a check, not an exact match.

Snapshot: option prices from 15 Dec 2026, about 1,100 options across 12 expiries from 1 week to about 1 year.

## How it works

1. **Data:** SPY option chains from Yahoo Finance via `yfinance`, 12 expiries spread over the next year.
2. **Prices:** bid–ask midpoint when quotes are live, otherwise recent last-trade prices.
3. **Forward price from put–call parity:** for each expiry, the forward is backed out from call and put prices at the 5 strikes nearest the money (median), using `F = K + (C − P)·e^(rT)`. Prices and forward then come from the same moment, with no dependence on a possibly stale stock price or a dividend assumption.
4. **Implied volatility:** solved option by option with the Black model and Brent's root-finding method (`scipy.optimize.brentq`). Only out-of-the-money options are used, between 80% and 120% of the forward.
5. **Surface:** linear interpolation between the real points (`scipy.interpolate.griddata`), edges filled with the nearest real value, drawn as an interactive 3D chart with Plotly.

## Run it yourself

Open `Vol_surface.ipynb` in Google Colab and run the cells in order. The notebook downloads fresh data each time, so your numbers will differ from the snapshot above.

## Limitations

- A one-day snapshot, not live data.
- Outside market hours, prices are last trades, which can be minutes or hours apart, so some points are noisy.
- The interest rate (4%) is an assumption; it only affects discounting and has a small effect here.
- The surface is interpolated, not fitted with a volatility model such as SVI, so it isn't guaranteed arbitrage-free.

## Files

| File | What it is |
|---|---|
| `Vol_surface.ipynb` | The notebook: data download, implied vol, surface, VIX check |
| `vol_surface.png` | Screenshot of the surface |
| `requirements.txt` | Python packages used |

## Author

Mikaela Sowah · MSc Computer Science, Queen Mary University of London · [GitHub](https://github.com/KylaQuant)

Not investment advice.
