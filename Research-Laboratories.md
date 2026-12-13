

REALINR incorporates quantitative research tools to explore foreign-exchange risk, transaction-cost modelling and financial datasets.

## 1. FX Risk Laboratory

The FX Risk Laboratory uses Geometric Brownian Motion to simulate possible future exchange-rate scenarios.

### Features

- Configurable simulation horizon.
- Annualised drift assumptions.
- Annualised volatility assumptions.
- Configurable simulation paths.
- Reproducible random seed.
- Receipt distribution analysis.
- 5th, 50th and 95th percentile estimates.
- Value at Risk.
- Conditional Value at Risk.
- Downside probability.

### Methodology

The simulation uses a log-normal stochastic process.

The model assumes constant drift and volatility.

### Limitations

The simulation does not account for all real-world market characteristics, including jumps, fat tails, volatility clustering, transaction costs and hedging.

The outputs are scenarios, not forecasts.

## 2. Execution Quality Laboratory

The Execution Quality Laboratory explores hypothetical implementation shortfall.

### Components

- Half-spread assumptions.
- Square-root size-impact assumptions.
- Latency allowance.
- Fixed execution fees.
- Net proceeds estimation.
- Order-size sensitivity analysis.
- CSV export.

The model is deterministic and depends on user-supplied assumptions.

It is not connected to a live order book or execution venue.

## 3. Quantitative Research Studio

The Research Studio supports user-supplied CSV datasets.

### Forecast Evaluation

Compares simple forecasting baselines using chronological training and holdout data.

### Pair Diagnostics

Analyses overlapping historical price series using log-price spreads, rolling z-scores and daily-return correlations.

### Portfolio Allocation

Explores long-only, fully invested minimum-variance portfolio scenarios using sample covariance estimates.

### Order-Book Event Replay

Processes user-supplied ADD, REMOVE and TRADE events to reconstruct price-level quantities and examine spread and depth imbalance.

The module does not connect to a live exchange.

## 4. Walk-Forward Validation

REALINR includes an empirical FX evaluation workflow comparing historical-drift forecasts against a zero-return random-walk benchmark.

The workflow evaluates multiple forecast horizons and reports:

- Mean Absolute Error.
- Root Mean Squared Error.
- Directional accuracy.
- Prediction interval coverage.
- Dataset provenance.
- Reproducibility information.

The initial USD/INR evaluation did not establish a reliable improvement over the random-walk benchmark.

## Research Philosophy

The platform distinguishes between simulated experiments and empirical observations.

Reproducibility, provenance and transparent limitations are essential to interpreting the results.
