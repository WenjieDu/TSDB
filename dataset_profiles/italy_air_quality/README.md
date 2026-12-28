# Italy Air Quality

## Avoid same-hour target leakage

> [!WARNING]
> In the original UCI Air Quality data, the [dataset donors](https://github.com/uci-ml-repo/ucimlrepo-feedback/issues/127)
> report that `C6H6(GT)` was derived from `PT08.S2(NMHC)`. Treating one as a target while exposing the
> other at the same hour can make imputation errors look artificially small. When forecasting either
> column, exclude the other column's value at the target hour from the known covariates.

If you do not need the derived benzene column, drop it after loading. This leaves the cached data unchanged.

```python
import tsdb

df = tsdb.load("italy_air_quality")["X"]
X = df.drop(columns=["C6H6(GT)"])
```

If you keep both columns for imputation, mask them together at each selected hour. This example uses the
last 20% of rows for evaluation and excludes the original missing-value marker (`-200`) from the targets.

```python
pair = ["C6H6(GT)", "PT08.S2(NMHC)"]
measurements = df.drop(columns=["Date", "Time"]).replace(-200, float("nan"))
evaluation = measurements.iloc[int(0.8 * len(measurements)) :]
targets = evaluation[pair].dropna().sample(frac=0.1, random_state=42)
masked = evaluation.copy()
masked.loc[targets.index, pair] = float("nan")
```

Use `masked` as input and score only the entries saved in `targets`. Report which columns and masking
strategy you used when comparing results with earlier benchmarks.

## Citing this dataset 🤗

`Vito,Saverio. (2016). Air Quality. UCI Machine Learning Repository. https://doi.org/10.24432/C59K5F`

or

```bibtex
@misc{vito2016air,
author       = {Vito,Saverio},
title        = {{Air Quality}},
year         = {2016},
howpublished = {UCI Machine Learning Repository},
note         = {{DOI}: https://doi.org/10.24432/C59K5F}
}
```
