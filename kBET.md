# `kBET`

**Module:** `scib.metrics.kbet`  
**Import:** `from scib.metrics import kBET`

## Signature

```python
kBET(
    adata,
    batch_key,
    label_key,
    type_,
    embed=None,
    scaled=True,
    return_df=False,
    verbose=False,
)
```

## Description

kBET score

Compute the average of k-nearest neighbour batch effect test (kBET) score per label.
This is a wrapper function of the implementation by `Büttner et al. 2019`_.
kBET measures the bias of a batch variable in the kNN graph.
Specifically, kBET is quantified as the average rejection rate of Chi-squared tests of local vs  global batch label
distributions.
This means that smaller values indicate better batch mixing.
By default the original kBET score is scaled between 0 and 1 so that larger scores are associated with better batch
mixing.

.. _Büttner et al. 2019: https://doi.org/10.1038/s41592-018-0254-1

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
| `adata` |  | _required_ | anndata object to compute kBET on |
| `batch_key` |  | _required_ | name of batch column in adata.obs |
| `label_key` |  | _required_ | name of cell identity labels column in adata.obs |
| `type_` |  | _required_ |  |
| `embed` |  | `None` | embedding key in `adata.obsm` for embedding and feature input |
| `scaled` |  | `True` | whether to scale between 0 and 1 with 0 meaning low batch mixing and 1 meaning optimal batch mixing if scaled=False, 0 means optimal batch mixing and 1 means low batch mixing |
| `return_df` |  | `False` |  |
| `verbose` |  | `False` |  |

## Returns

 kBET score (average of kBET per label) based on observed rejection rate. If `return_df=True`, also return a `pd.DataFrame` with kBET observed rejection rate per cluster

## Notes and examples

This function can be applied to all integration output types and recomputes the kNN graph for feature and embedding
output with specific parameters.
Thus, no preprocessing is required, but the correct output type must be specified in `type_`.

### Examples

```python
# full feature integration output or unintegrated data
scib.me.kBET(
    adata, batch_key="batch", label_key="celltype", type_="full", embed="X_pca"
)

# embedding output
scib.me.kBET(
    adata, batch_key="batch", label_key="celltype", type_="embed", embed="X_emb"
)

# kNN output
scib.me.kBET(adata, batch_key="batch", label_key="celltype", type_="knn")
```

---
[← Back to Home](Home)
