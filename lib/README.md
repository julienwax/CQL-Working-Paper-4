# Library

All the Python code the notebooks call lives in this folder. Nothing is installed: each notebook's first code cell finds the repository root and puts `lib/` on `sys.path`.

```python
REPO_ROOT = next(p for p in [Path.cwd(), *Path.cwd().parents] if (p / 'lib' / 'paper_replication').is_dir())
sys.path.insert(0, str(REPO_ROOT / 'lib'))
```

Data paths are always passed in as arguments (for example `ReplicationConfig(data_dir=REPO_ROOT / 'data')`), so the modules do not depend on where the repository sits.

## `paper_replication/`: the NN model

A PyTorch implementation of the shared-signal network of Sun, Bouchouev and Fattouh (2026), *Momentum Trading and Managed Money Positioning in Energy*, OIES Energy Insight 177. The paper calls this model NN. The package keeps its original name; "the replication" in docstrings and notebooks refers to it.

| Module | Contents |
|---|---|
| `config.py` | `MARKETS` (the six energy keys), `HORIZONS` (momentum lookbacks 5, 10, ..., 250 trading days) and `ReplicationConfig`, which holds every setting of a run: data folder, COT basis, 104-week training window, three hidden factors, epochs (1,024 for the first window, 36 afterwards), Adam settings, penalties (0.04 L1 on the shared weights, 0.01 on weekly bias changes), evaluation dates and seed |
| `data.py` | `load_inputs` reads the three energy files. `build_rolling_contract` builds the held-contract series: each contract is held until the last trading day of the month before its expiry month, and returns always compare the same contract on two days. `build_daily_features` computes the momentum inputs x(n): the gap between cumulative P&L and its n-day moving average, divided by price volatility (exponentially weighted, decay 60/61), then by its own one-year standard deviation. `build_weekly_panel` samples everything on COT as-of dates and builds the scaled MM target |
| `model.py` | `SharedMomentumNetwork`: three trend factors shared by all markets, each passed through the reaction function R(u) = u·exp((1 − u²)/2); market-specific loadings on the factors; and a slowly moving bias per market and week. `PaperAdam` (Adam with TensorFlow's epsilon convention), `fit_window` (one training window: MSE + L1 + bias-smoothness penalty) and `align_bias_state` (carries the fitted biases into the next window, so a new week starts from the last fitted bias) |
| `evaluate.py` | `run_replication(config)`: the walk-forward loop. For each week it refits on the previous 104 complete weeks, warm-starting from the last fit. It then predicts the week's change in MM as σ × (ŷ_t − ŷ_{t−1}), where σ is the lagged scale of the target. Both terms use the same bias, so the bias cancels and the nowcast comes from the trend factors alone. Returns predictions and R² / directional-accuracy tables |

## Analysis modules

| Module | Used by | Contents |
|---|---|---|
| `positioning.py` | `position_analysis` | MM co-movement across the six markets: rolling pairwise correlations with moving-block bootstrap bands, absorption ratio, market clusters and correlation regimes, the network's trend/discretionary split (`nn_discretionary`), slopes of positions on trend signals (`trend_slopes`), the split of the average correlation into a trend-following term and the rest (`correlation_split`), same-delivery-month Brent–WTI spread (`matched_spread`), and the Linear model (`rolling_regression_nowcast`) with its scores (`nowcast_scores`, `rolling_nowcast_r2`, `bootstrap_scores`) |
| `sg_cta.py` | `nn_benchmark`, `predict_sg_index`, `sg_input_feature`, and the Appendix C notebooks | Everything that links the network to the SG indices. `run_decomposition` refits the walk-forward network and keeps its trend and bias parts; `weekly_energy_pnl` and `pnl_correlations` compute the P&L of each part against SG Trend returns; `add_trend_rule` adds the 20/120-day moving-average rule; `SGMomentumNetwork`, `rolling_sg_fit` and `sg_horizon_loadings` fit the network's momentum layer to daily SG Trend returns; `sg_implied_flow`, `residual_features` and `error_correction` turn SG data into nowcast corrections |
| `sg_features.py`, `carry_extensions.py` | `sg_conditioned_mm` | SG-conditioned variants of the network (risk gate, slower horizons, joint MM and SG training) and the carry measure and correction from `nn_carry_volatility` |
| `kestner.py` | `Replicating_CTA` | Kestner (2020): held-contract returns from generics 1 and 2 and the last trade dates, the capped momentum signal, volatility-scaled weights, the 125-combination R² grid, the three-lookback ensemble, sector exposures, and the look-back straddle signal used for comparison |
| `commodity_trend.py` | `brent_crude_analysis`, `kalman_filter`, `leadlag_network`, `spread_mean_reversion` | Trend-follower positions implied by the Kestner replication in 18 commodities (`trend_panel`), MM for the same markets, and correlation tools (Fisher intervals, bootstrap of correlation gaps) |
| `kalman.py` | `kalman_filter` | Linear-Gaussian state-space tools: general filter and smoother, a scalar random-coefficient model fitted by maximum likelihood, a bivariate model for Brent and WTI, constancy tests (Nyblom, likelihood ratio with wild bootstrap) and real-time predictions |
| `leadlag.py` | `leadlag_network` | Lead-lag networks of MM flows (Bennett, Cucuringu and Reinert, 2022): cross-correlation and signature lead-lag matrices, permutation tests that keep serial dependence, Hermitian clustering, Benjamini–Hochberg control, and out-of-sample forecast tests (Clark–West) |
| `spread.py` | `spread_mean_reversion` | Prices-only mean-reversion positions in same-delivery-month spreads (Brent − WTI, heating oil − gasoil) and in a four-market basket |

Some docstrings call the NN model "the Insight 177 network" or "the replication", and call the Linear model "Insight 177's linear benchmark".

## Conventions used throughout

- **Weeks** are COT report weeks, keyed by `report_week_tuesday`. Returns and position changes run from one as-of date to the next (Tuesday close to Tuesday close).
- **R²** is out-of-sample and measured against predicting no change: 1 − Σ(ΔMM − predicted)² / Σ ΔMM². Pooled figures pool all market-weeks.
- **Walk-forward:** every prediction comes from a model fitted only on weeks before the one predicted.

## Tests

The tests in [`../tests/`](../tests/) run on small synthetic inputs and need no data. From the repository root, run `pytest tests`, or without pytest, `PYTHONPATH=lib python -m unittest discover -s tests` (this second form runs only the two `unittest` files).
