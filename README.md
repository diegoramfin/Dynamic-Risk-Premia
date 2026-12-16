# Dynamic Risk Premia Allocation

Allocate across four US factor ETFs (momentum, value, quality, low volatility) in proportion to each one's trailing Sharpe ratio, and compare with equal weight.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/diegoramfin/Dynamic-Risk-Premia/blob/main/dynamic_risk_premia.ipynb)

## Data

Daily adjusted prices for MTUM, VLUE, QUAL and USMV from Yahoo Finance, 2013 to 2024.

## What is inside

- Rolling one-year Sharpe ratios for each factor
- A local-level state-space model to smooth them (descriptive only)
- Weights proportional to the 63-day average Sharpe, negatives set to zero, lagged a day

## Results from the saved run

From October 2014, when the signal has enough history:

| | Ann. return | Ann. vol | Sharpe | Max drawdown |
| --- | --- | --- | --- | --- |
| Sharpe-weighted | 12.5% | 15.9% | 0.82 | −34.5% |
| Equal weight | 12.1% | 16.9% | 0.76 | −35.0% |

## Running it

Open the notebook in Colab and run all cells; the first cell installs what it needs (yfinance, statsmodels). Locally, install the same packages with pip and run it in Jupyter. Data downloads need an internet connection and no API key.

## Known limitations

- The four ETFs are all long-only US equity, so they share most of their risk; the dynamic tilt changes little.
- No transaction costs, though turnover is low.

## License

MIT
