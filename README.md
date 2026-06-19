# India Water Infrastructure Thematic Index

A capped free-float market-cap weighted equity index tracking 19 listed companies
in India's water infrastructure value chain — treatment, wastewater, pipes, and
allied manufacturing — backtested against the Nifty 50.

## Results

| Metric | India Water Infra Index | Nifty 50 |
|--------|--------------------------|----------|
| Total return (Apr 2020 – Mar 2025) | 986% | 185% |
| Annualized return | 62.6% | 23.8% |

## Methodology

- **Universe:** 19 NSE-listed constituents across water treatment, wastewater,
  and pipe manufacturing sub-sectors
- **Weighting:** Capped free-float market-cap weighted, 5% maximum weight per stock
- **Rebalancing:** Quarterly (March, June, September, December)
- **Base value:** 1000
- **Benchmark:** Nifty 50

## What's Inside

- Constituent selection and liquidity screening (ADTV filter)
- Capped market-cap weight calculation engine
- Full historical index construction with quarterly rebalancing
- Performance analytics — annualized return, volatility, turnover
- Sensitivity analysis: equal-weight vs capped market-cap weighting

## Caveats

This backtest uses **current market capitalization** for weight calculation at
all historical rebalance dates rather than point-in-time market cap, which is
a simplification — a production-grade index would require historical market
cap data at each rebalance date to avoid look-ahead bias.

## Tools

Python · yfinance · pandas · NumPy · Matplotlib

## Run

```bash
pip install yfinance pandas numpy matplotlib
jupyter notebook india_water_infra_index.ipynb
```
