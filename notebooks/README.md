# Notebooks

The folders follow the paper's sections. Each notebook starts with an **In the paper** line that names the sections, figures or tables it produces. Each one also keeps its saved outputs, so it can be read without the data or a rerun.

To rerun a notebook, open it from its own folder. Its first code cell finds the repository root, adds `lib/` to the import path and creates its folder under `outputs/`, where it writes its tables and figures. Running needs the input files described in [`data/README.md`](../data/README.md), which are not included.

## 1. Models (Section 2)

All three models nowcast the change in Managed Money (MM) net positions in the week ending on Tuesday *t*. They use prices up to that Tuesday's close, before the COT report is published on Friday. Each is refitted every week on the previous 104 weeks.

| Notebook | Model | Notes |
|---|---|---|
| [`linear_regression.ipynb`](1_models/linear_regression.ipynb) | **Linear**: the week's change regressed on the week's return of the held contract, market by market | Matches the benchmark tables of Sun, Bouchouev and Fattouh (2026). Runs in seconds |
| [`nn_replicate_insight_177.ipynb`](1_models/nn_replicate_insight_177.ipynb) | **NN**: the shared-signal network of Sun, Bouchouev and Fattouh (2026) | Two walk-forward runs: the paper's window, 2015–2025, and the expanded history to August 2026. The expanded predictions are read by Section 4. It refits the network every week, so it takes several minutes |
| [`nn_plus/`](1_models/nn_plus/) | **NN+**: the extended network (curve momentum, recency weights, loss on the weekly change, execution delay) | See its [README](1_models/nn_plus/README.md). Cached refits make it run in seconds |

The table and figures that compare the three models in Section 2.5 put together the scores of these three notebooks on the same weeks.

## 2. Daily data on trend-following funds (Section 3)

Can the daily returns of the SG Trend Index, an index of the largest trend-following CTAs, confirm or improve the weekly nowcast? The first three notebooks are meant to be read in order.

| Notebook | Question | In the paper |
|---|---|---|
| [`nn_benchmark.ipynb`](2_sg_trend/nn_benchmark.ipynb) | Does the trend part of NN's positions earn money in the same weeks as the SG Trend Index? | Section 3.1 |
| [`predict_sg_index.ipynb`](2_sg_trend/predict_sg_index.ipynb) | What positions does the same network learn from daily SG Trend returns instead of COT positions? | Section 3.2 |
| [`sg_input_feature.ipynb`](2_sg_trend/sg_input_feature.ipynb) | Do features built from SG returns improve NN's nowcast? | Section 3.3, Appendix A |
| [`Replicating_CTA.ipynb`](2_sg_trend/Replicating_CTA.ipynb) | Replication of Kestner (2020): the SG Trend Index from a momentum portfolio on 16 futures. Runs in about 10 seconds | Section 3, Appendix C |
| [`sg_conditioned_mm.ipynb`](2_sg_trend/sg_conditioned_mm.ipynb) | SG data inside the carry and volatility variants of NN | not reported |

## 3. Momentum under a geopolitical shock (Section 4)

| Notebook | Contents |
|---|---|
| [`position_analysis.ipynb`](3_geopolitical_shock/position_analysis.ipynb) | Co-movement of weekly MM changes across the six energy markets since 2011: rolling correlations with bootstrap bands, clusters and regimes, the 2026 break, why it happened (positions stopped following trend signals outside Brent), the out-of-sample R² of Linear and NN before and during the conflict, and Brent against WTI. It produces most of Section 4 and Appendix B. It needs the saved predictions of `linear_regression.ipynb` and of NN's expanded run, and runs in about 25 seconds |

## 4. What else we tried (Appendix C)

| Notebook | Contents |
|---|---|
| [`nn_carry_volatility.ipynb`](4_other_ideas/nn_carry_volatility.ipynb) | Four simpler extensions of NN on 2017–2025: carry inside the network, carry as an error correction, volatility scaling, and the last two together |
| [`spread_mean_reversion.ipynb`](4_other_ideas/spread_mean_reversion.ipynb) | Prices-only flows of a trader who fades relative moves (Brent − WTI, heating oil − gasoil), added to NN's nowcast |
| [`leadlag_network.ipynb`](4_other_ideas/leadlag_network.ipynb) | Lead-lag network of MM flows across 18 commodity futures (Bennett, Cucuringu and Reinert, 2022) |
| [`kalman_filter.ipynb`](4_other_ideas/kalman_filter.ipynb) | Time-varying slope of Brent and WTI MM changes on the trend flow of the Kestner replication |
| [`brent_crude_analysis.ipynb`](4_other_ideas/brent_crude_analysis.ipynb) | Brent against WTI: MM against returns, NN's trend flow and the Kestner trend flow; Brent's share of the crude trend slope by year |

The agricultural results in Appendix E come from separate runs and are not in this repository.

## Suggested order for a rerun

1. `1_models/linear_regression.ipynb` and `1_models/nn_replicate_insight_177.ipynb`: they write the predictions that later notebooks read.
2. `1_models/nn_plus/Momentum_Network_Extended.ipynb`.
3. `3_geopolitical_shock/position_analysis.ipynb`.
4. Any of the others, in any order.

## Reproducibility

The network fits use fixed seeds, but other CPUs or BLAS libraries can move the last decimals of an R² (see the note in `requirements.txt`). Small floating-point differences can also grow over the roughly 570 warm-started weekly refits.

**Known issue.** `nn_benchmark.ipynb` fits the walk-forward network twice in the same session: once with `run_replication`, and again inside `sg_cta.run_decomposition` to keep its trend and bias parts. After the first chain, the second can drift from it, so the notebook's check that the two agree (`assert gap < 1`) can fail on a rerun, even though the saved output passed it. `run_decomposition` run alone in a fresh session is deterministic. The fix would be to keep the trend and bias parts during the first run and drop the second fit; we have not made that change.
