# Riskline

**Institutional risk for the first $500 million.**

Riskline is a free, in-browser risk terminal for emerging hedge funds, family offices and independent PMs. No login, no backend: everything runs client-side on a static weekly price snapshot.

## Features

- **Dollar VaR and expected shortfall**: historical, parametric and Monte Carlo
- **Independent bets**: PCA-based count of how many uncorrelated bets the book really holds
- **Pre-trade check**: VaR, beta, concentration and factor tilts before vs. after a ticket
- **Breaking point**: reverse stress test against your loss limit
- **Five-factor model**: market, tech tilt, rates, gold, energy
- **Crisis replay**: ten historical episodes since 2000
- **Optimizer**: max Sharpe, min volatility, risk parity
- **Long/short books** and a **plain-English LP risk letter**

## Run locally

The page loads `data.json` with `fetch`, so serve it over HTTP rather than opening the file directly:

```
python -m http.server 8000
```

Then open http://localhost:8000.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: site, styles and risk engine |
| `data.json` | Weekly adjusted prices, Nov 1999 onward (static snapshot) |

## Data and method

Weekly total-return prices, adjusted for dividends and splits. Books are rebalanced weekly to target weights; cash earns the risk-free rate; no borrow costs on shorts. Factor betas are OLS on weekly returns; scenario and breaking-point figures are linear factor estimates. Historical and simulated results do not predict future returns.

## Disclaimer

Analytical tool, not investment advice.

## License

MIT
