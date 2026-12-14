# Managed Money, momentum and a geopolitical shock in energy futures

Code and results for

> Waxweiler, J., Zhang, O. and Wu, A. (2026), *Applications of Machine Learning Techniques to Modelling Traders' Behavior in Commodity Markets: Managed Money, Momentum and a Geopolitical Shock in Energy Futures*, CQL Working Paper No. 4, Carnegie Mellon University (MSCF) and Commodities Quant Lab.

Every Friday, the CFTC and ICE publish the positions of Managed Money (MM) funds in futures markets, as of the previous Tuesday. The paper asks how much of the weekly change in these positions can be explained by trend following alone, using only prices up to that Tuesday. It studies six energy futures: Brent, WTI, gasoil, heating oil, RBOB gasoline and natural gas. It compares three nowcasting models, checks their trend component against the daily returns of trend-following funds (SG Trend Index), and studies what happened to MM positioning during the 2026 conflict.

## Where to find each part of the paper

| Paper | Code |
|---|---|
| Section 2: data and the three models (Linear, NN, NN+) | [`notebooks/1_models/`](notebooks/1_models/), model code in [`lib/paper_replication/`](lib/paper_replication/) |
| Section 3: does daily data on trend-following funds help? | [`notebooks/2_sg_trend/`](notebooks/2_sg_trend/) |
| Section 4: momentum under a geopolitical shock | [`notebooks/3_geopolitical_shock/position_analysis.ipynb`](notebooks/3_geopolitical_shock/position_analysis.ipynb) |
| Appendix C: what else we tried | [`notebooks/4_other_ideas/`](notebooks/4_other_ideas/) |
| Appendix D: data and definitions | [`data/README.md`](data/README.md), [`lib/README.md`](lib/README.md) |

[`notebooks/README.md`](notebooks/README.md) maps each notebook to the sections, figures and tables it produces. Each notebook also says this in its first cell.

## Layout

```text
├── data/                    inputs; README describes every file and its source
│   └── cross_asset/         other futures markets, for the Kestner (2020) replication
├── lib/                     all Python code used by the notebooks
│   ├── paper_replication/   the NN model: data pipeline, network, walk-forward evaluation
│   └── *.py                 analysis modules (positioning, SG indices, Kalman filter, ...)
├── notebooks/
│   ├── 1_models/            Linear, NN and NN+ (nn_plus/)
│   ├── 2_sg_trend/          SG Trend Index and the Kestner replication
│   ├── 3_geopolitical_shock/
│   └── 4_other_ideas/
├── tests/                   unit tests on synthetic data
├── outputs/                 tables and figures written by the notebooks (not tracked)
└── requirements.txt
```

## Main definitions

- **Weeks** are COT report weeks. Position changes and returns run from one Tuesday close to the next (Monday when Tuesday is a holiday).
- **Held contract.** Each market holds one futures contract until the last trading day of the month before its expiry month, then rolls to the next. Returns always compare the same contract on two days.
- **Nowcast.** Every model predicts the change in MM net positions (futures only, in contracts) for the week ending on Tuesday *t*, from prices up to Tuesday *t*. The prediction is available before the Friday release.
- **Walk-forward.** Each model is refitted every week on the previous 104 weeks only.
- **R²** is out of sample and measured against predicting no change: 1 − Σ(ΔMM − prediction)² / Σ ΔMM², pooled over markets and weeks unless stated otherwise. It is negative when a model does worse than predicting no change.
- **Linear** regresses each market's weekly change on the same week's return. **NN** is the shared-signal network of Sun, Bouchouev and Fattouh (2026, OIES Energy Insight 177): three trend factors built from 50 momentum lookbacks and shared by all markets, with market-specific loadings and a slowly moving bias. **NN+** adds curve momentum, recency weights, a loss on the weekly change and an execution delay.

## Getting started

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab            # then open any notebook under notebooks/
pytest tests           # optional: unit tests, no data needed
```

The notebooks are saved with their outputs, so you can read the results on GitHub without running anything.

**Data.** The repository contains no Bloomberg data. Futures prices and contract expiry dates came from a Bloomberg Terminal. MM positions come from the CFTC and ICE Futures Europe, and the SG indices from Société Générale's public feed. [`data/README.md`](data/README.md) explains how we obtained each file and the exact format the code expects, so a reader with the same access can rebuild them. Section 2 and Section 4 need the energy files. Section 3 and Appendix C also need the SG indices, and some notebooks need the cross-asset files.

**Order.** The Section 4 notebook reads the predictions saved by the Linear and NN notebooks, so run those first. See [`notebooks/README.md`](notebooks/README.md) for run times and a known reproducibility issue.

## Authors

Julien Waxweiler, Owen Zhang and Alan Wu, Carnegie Mellon University (MSCF), for the Commodities Quant Lab (CQL), sponsored by Pentathlon Investments.

## License

The code is released under the MIT License (see [`LICENSE`](LICENSE)). The license does not cover the data sources described in `data/README.md`.
