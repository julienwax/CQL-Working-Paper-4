# NN+: the extended network

An extension of the shared-signal network (NN), presented in Section 2.4 of the paper. It keeps NN's 50 momentum inputs, three shared factors, reaction function and 104-week warm-started refits, and changes four things:

1. **Curve momentum:** six more inputs to the shared layer, one per market. Each is built like the price-momentum inputs, but on the calendar spread between the held contract and a later one. The later contract is 1 month out for WTI and Brent and 12 months out for the other four markets.
2. **Recency weights:** in each 104-week training window, a week of age *a* weeks gets weight 2^(−a/26).
3. **Loss on the weekly change:** the network is trained on the change in MM, the quantity it is scored on, instead of its level. The bias of NN therefore drops out.
4. **Two-day execution delay:** the trend component is averaged over the last trading days before the report date, with a half-life of two days.

The L1 penalty on the shared weights is also lowered from 0.04 to 0.02.

## Files

| File | Contents |
|---|---|
| `Momentum_Network_Extended.ipynb` | the comparison of NN and NN+: R² and direction by period, year and market, with a paired block bootstrap of the gain |
| `Momentum_Network_Extended.html` | the same notebook exported to HTML. GitHub does not render its plotly charts, so download this file to see them |
| `inputs.py` | weekly input tensors on the weeks in which all six markets report, and the curve-momentum inputs |
| `network.py` | both networks and the rolling refit. With every addition switched off it reproduces `lib/paper_replication` (`run_replication`) week for week |
| `scoring.py` | out-of-sample R² against predicting no change, direction, block bootstrap, and a cached run of `run_replication` |
| `plots.py` | plotly style and two composite figures |
| `runs/` | cached refits: each version is refitted 16 times (refit 0 starts from the deterministic values of the original paper, the others from slightly perturbed shared weights), one `.npz` file per refit, plus `run_replication.csv` |

## Running it

Open the notebook from this folder. `inputs.py` finds the repository root by looking for `lib/paper_replication/` and reads the energy files in `data/` (see `data/README.md`). The other modules load from the working directory, so the notebook must run here.

With `runs/` in place, nothing is refitted and the notebook runs in seconds. If you delete `runs/`, every refit is recomputed, which takes about 12 minutes on two cores. The notebook needs `torch`, `plotly`, `pandas` and `numpy` (all in the root `requirements.txt`).

The paper's main tables use refit 0 for both NN and NN+.
