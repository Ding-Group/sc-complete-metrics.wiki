# `calc_kBET_across_labels`

**Module:** `scib.metrics.kbet`  
**Import:** `from scib.metrics import calc_kBET_across_labels`

## Signature

```python
calc_kBET_across_labels(
    adata: ad.AnnData,
    batch_key: str,
    label_key: str,
    embed: str = 'X_integration',
    k: int = 70,
    alpha: float = 0.05,
    metric: str = 'euclidean',
    n_jobs: int = 1,
    temp_folder: str = None,
    return_means: bool = True,
) -> Tuple[float]
```

## Description

kBET per cell type (KBET)

Calculate the kBET metric using the Pegasus way, except averaged across labels.
This approach mirrors the scib kBET which splits up the data into label-specific
subsets and calculates the kBET per label.

## Metric description: k-nearest neighbor batch effect test

**Abbreviation:** KBET and KBETALL &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignment of cells to ground-truth cell-type labels (KBET).
- Assignment of cells to batch labels.
- `k`: neighborhood size used for k-nearest neighbors. Default: 70.
- $\alpha$: significance level for rejecting the null hypothesis in the $\chi^2$ test. Default: 0.05.

KBET evaluates batch mixing by testing whether the batch distribution within local neighborhoods matches the global batch distribution. It is quantified as the average rejection rate of $\chi^2$ goodness-of-fit tests. Lower rejection rates indicate better mixing.

KBET is computed per cell type and averaged across cell types. Only cell types $t \in T$ with $|C_t| \geq 10$ and containing more than one batch are included. Let $n_{t,b} = |\{c \in C_t : f_B(c) = b\}|$ be the number of cells of type $t$ in batch $b$. Define the mean batch count over the batches present in $C_t$.

$$\bar{n}_{t,\cdot} = \frac{1}{|\{b : n_{t,b} > 0\}|} \sum_{b : n_{t,b} > 0} n_{t,b}.$$

Then, a $k_0$-nearest-neighbor graph is computed directly from the embedding of cells in $C_t$, using Euclidean distance. The neighborhood size $k_0$ is chosen as

$$k_0 = \min\left(70,\; \max\left(10,\; \left\lfloor \frac{\bar{n}_{t,\cdot}}{4} \right\rfloor\right)\right).$$

Within each $C_t$, the $k_0$-nearest neighbor graph is examined for strongly connected components. If there is a single component, KBET is computed directly. If multiple components are present, KBET is computed only for cells in components of size at least $3k_0$. If these cells account for less than 75% of $C_t$, the rejection rate is set to 1.

For each cell $c \in C_t$, consider the neighborhood $S_c^{k_0}$. KBET evaluates whether the batch composition in $S_c^{k_0}$ deviates from the global batch distribution within $C_t$ using a $\chi^2$ test and returns an observed rejection rate for cell type $t$, denoted by $r_t \in [0, 1]$.

The mean rejection rate is

$$T_{valid} = \{\, t \in T : |C_t| \geq 10 \text{ and } |\{b : n_{t,b} > 0\}| > 1 \,\}, \qquad R = \frac{1}{|T_{valid}|} \sum_{t \in T_{valid}} r_t.$$

The final KBET metric is

$$\mathrm{KBET} = 1 - R.$$

The KBETALL is the version of KBET calculated across all cells (i.e., without averaging across cell types). In KBETALL, the nearest neighborhoods are computed over all cells, while the remainder of the computation remains the same.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` | `ad.AnnData` | _required_ | AnnData object |
| `batch_key` | `str` | _required_ | Column in `adata.obs` with batch information |
| `label_key` | `str` | _required_ | Column in `adata.obs` with cell type information |
| `embed` | `str` | `'X_integration'` | Key in `adata.obsm` with the integrated embedding |
| `k` | `int` | `70` | Number of nearest neighbors to consider |
| `alpha` | `float` | `0.05` | Acceptance rate threshold. A cell is accepted if its kBET p-value is greater than or equal to `alpha` |
| `metric` | `str` | `'euclidean'` | Distance metric to use for nearest neighbor computation |
| `n_jobs` | `int` | `1` | Number of threads used |
| `temp_folder` | `str` | `None` | Temporary folder for joblib execution. |
| `return_means` | `bool` | `True` | Whether to return the mean of kBET values across cells or return all values. |

## Returns

kBET across labels score

---
[← Back to Home](Home)
