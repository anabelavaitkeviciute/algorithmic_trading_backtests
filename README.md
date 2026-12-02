## Research question

Does a trend-following EMA crossover strategy on large US stocks beat random stock picking, and do inverse-volatility or inverse-downside-volatility weights improve it?

Three pre-specified hypotheses:

- **H1:** the crossover signal beats random picking (Sharpe ratio).
- **H2:** inverse-volatility weights reduce risk compared with equal weights (higher or equal Sharpe, lower volatility, shallower drawdown).
- **H3:** inverse-downside-volatility weights beat inverse-volatility weights (higher Sortino, shallower drawdown, Sharpe difference interval above 0).

## Strategy

- **Universe:** the 100 US stocks with the highest dollar volume, price above $5 and market cap above $5 billion.
- **Signal:** keep stocks whose fast EMA (10 days) is above the slow EMA (300 days) of adjusted price.
- **Ranking:** by the normalised gap `(fast − slow) / ((fast + slow) / 2)`; hold the top 20.
- **Weights:** equal (baseline), inverse volatility (1/σ, daily standard deviation), or inverse downside volatility (1/downside semi-deviation). Volatility windows: 21, 61 (benchmark) and 123 days.
- **Rebalancing:** first trading day of each month.
- **Random benchmark:** 20 stocks drawn at random from the same universe, 20 different seeds.

## Backtest setup

- Period: 2018-01-01 to 2025-12-31, starting cash $1,000,000.
- Platform: QuantConnect (LEAN), daily data.
- Costs: Interactive Brokers fee model ($0.005 per share, $1 minimum per order); no slippage modelled.
- Statistical testing: seed-based p-value for H1 (`(1 + k) / (1 + n)`, with `k` of `n = 20` random runs at least as good); paired block bootstrap (5,000 replications, block length 10) for Sharpe differences.

## Main results

**H1: crossover vs 20 random portfolios**

| Metric | Crossover | Random median | Random range |
|---|---|---|---|
| CAGR | 65.0% | 34.8% | 13.8% to 52.8% |
| Sharpe ratio | 1.57 | 1.00 | 0.53 to 1.35 |
| Sortino ratio | 2.24 | 1.38 | 0.73 to 1.94 |
| Annual volatility | 36.2% | 36.4% | 33.6% to 38.4% |
| Max drawdown | −32.0% | −38.6% | −52.2% to −29.0% |

No random portfolio beat the crossover Sharpe ratio (p = 0.048). However, the 95% block-bootstrap interval for the Sharpe difference against the average random portfolio is −0.18 to 1.06, which includes zero. The evidence is suggestive, not conclusive.

**H2 and H3: weighting schemes**

| Weighting | Window | CAGR | Vol | Sharpe | Sortino | Max DD |
|---|---|---|---|---|---|---|
| Equal | – | 65.0% | 36.3% | 1.563 | 2.237 | −32.0% |
| Inverse vol | 61 | 61.9% | 32.5% | 1.646 | 2.366 | −29.4% |
| Inverse downside vol | 61 | 63.4% | 32.6% | 1.672 | 2.413 | −29.9% |

(All windows are in the report.) Risk-based weights lower volatility from about 36% to about 32.5% and make drawdowns slightly shallower. Under the strict pre-specified rules, **H2 and H3 are not supported**: the 90% intervals for the Sharpe differences include zero in every window, and downside-volatility weighting does not give shallower drawdowns than inverse-volatility weighting.

## Limitations

- One historical path (2018 to 2025), including strong trending periods in 2020 and from 2023 onwards.
- Only 20 random seeds, so the p-value has limited resolution (smallest possible value is 1/21).
- Stocks in the portfolio are highly correlated; weights ignore correlations.
- Zero slippage and monthly rebalancing may flatter results. Weekly rebalancing was dropped because of QuantConnect's 10,000-order limit on the free tier.
- The very high CAGR should be treated with caution.

## Repository structure

```
.
├── README.md
├── report/Project2_Backtesting.pdf
├── algorithm/main.py          # QuantConnect algorithm (all backtests)
└── research/research.py       # Research notebook code: H1, H2, H3 tests
```

## How to run

1. Create a QuantConnect account and a new Python project, and paste in `algorithm/main.py`.
2. Run backtests, setting the parameters in the Parameters panel:

| Parameter | Values | Default |
|---|---|---|
| `strategy` | `crossover`, `random` | `crossover` |
| `weighting` | `equal`, `invvol`, `downvol` | `equal` |
| `rebalance` | `week`, `month` | `week` (monthly used in the report) |
| `fast_period`, `slow_period` | integers | 10, 300 |
| `vol_window` | integer | 61 |
| `seed` | integer | 4100 |

3. Name the backtests as the notebook expects: `crossover_equal`, `random_seed_1` to `random_seed_20`, `crossover_invvol`, `crossover_downvol`, and `crossover_invvol_vw21`, `crossover_invvol_vw123`, `crossover_downvol_vw21`, `crossover_downvol_vw123`.
4. In the QuantConnect Research environment, set `project_id` to your own project number and run the two notebook cells in order (`research/research.py`).
