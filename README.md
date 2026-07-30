# Fixed Income Derivatives & Relative Value Strategies

Graduate coursework projects (FM 5422, M.S. Financial Mathematics, University of Minnesota) implementing fixed income pricing, hedging, and relative value analysis in Python and QuantLib.

## Projects

### 1. Swap Curve Bootstrapping — `01_bootstrap_swap.ipynb`
Constructs a USD discount curve from market instruments (cash deposits, futures, swaps), handling day-count conventions (Actual/360, 30/360), business-day calendars, and compounding. Computes and validates discount factors node by node with QuantLib.

### 2. Treasury Futures Cheapest-to-Deliver — `02_treasury_futures.ipynb`
Full CTD analysis for the 10Y Treasury futures contract (TYH3) across a 16-bond deliverable basket: clean/dirty price conversion, accrued interest, carry, implied repo rate vs. actual repo, and conversion factor calculation. Identifies the cheapest-to-deliver bond and the net basis for each candidate.

### 3. Fixed Income Relative Value: Butterfly Trades — `03_butterfly_relative_value.ipynb`
Constructs 2s/5s/10s butterfly portfolios on the Treasury curve under four weighting schemes — cash-and-duration neutral, fifty-fifty, regression-weighted, and maturity-weighted — using bootstrapped zero curves and modified/dollar duration. Evaluates P&L for each scheme under parallel shift, steepening, and curvature scenarios.

### 4. Convertible Bond Pricing — `04_convertible_bond.ipynb`
Prices a convertible bond in QuantLib off a swap-derived yield curve and measures interest rate sensitivity via parallel curve bumps (effective DV01).

### 5. Delta-Hedged Option Position — `05_delta_hedged_position.ipynb`
Black-Scholes pricing and Greeks for an equity option, with a daily-rebalanced delta hedge backtested on historical TSLA data; analyzes hedging error vs. realized volatility.

### 6. Index Dispersion / Correlation Trading — `06_index_dispersion.ipynb`
Implied correlation analysis between SPX and its 11 sector ETFs using implied volatilities, evaluating dispersion trade economics (short index vol vs. long single-name vol).

## Tech

Python, QuantLib, pandas, NumPy, SciPy, statsmodels.

## Notes on data

Original coursework used instructor-provided and Bloomberg-derived datasets, which are not redistributed here. Notebooks document the expected input schema; several can be reproduced with public data (FRED, Treasury.gov).

## Author

Ping Zhong — M.S. Financial Mathematics, University of Minnesota. CFA Level II candidate.
Related: [Treasury curve analytics toolkit](https://github.com/zhong338/treasury-curve-analytics) · [LMP day-ahead price forecaster](https://github.com/zhong338/lmp-forecaster)
