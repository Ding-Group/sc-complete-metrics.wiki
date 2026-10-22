# `cell_specific_mixing_score`

**Module:** `scib.metrics.cell_specific_mixing_score`  
**Import:** `from scib.metrics import cell_specific_mixing_score`

## Signature

```python
cell_specific_mixing_score(
    adata,
    batch_key,
    embed,
    k: int = 70,
    n_dim=None,
    cell_min=10,
    smooth=True,
    unbalanced=False,
    res_name=None,
    return_per_cell=False,
) -> float
```

## Description

Cell-specific mixing score (CSMS)

Computes the cell-specific mixing score from Lutge et al., 2022 "CellMixS: quantifying
and visualizing batch effects in single-cell RNA-seq data", a wrapper around `CellMixS::cms` via rpy2.
For each cell, the distances to its k nearest neighbors in the embedding are grouped by batch and the
groupwise distance distributions are compared with the K-sample Anderson-Darling test.
The score is the p-value of this test, so higher values indicate better batch mixing.

doi:10.26508/lsa.202001004

## Metric description: Cell-specific mixing score

**Abbreviation:** CSMS &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to batch labels.
- `k`: The number of nearest neighbors to use. Default: 70.
- `cell_min`: The minimum number of cells from a batch required in the nearest neighbors for the batch to be included in the test. Default: 10.

The cell-specific mixing score (CSMS) assesses the difference in each cell's distribution of batches in its nearest neighbors. For a cell $c$, CSMS computes the distribution of distances for each batch in its nearest neighborhood and checks whether they all come from the same distribution via an Anderson-Darling test.

Let $H_{c,b} = S_c^k \cap C_b$ be the cells from batch $b$ in cell $c$'s k-nearest neighborhood, where the nearest neighbors are determined from the integrated embedding $M$ using the Euclidean distance. Then, let $D_{c,b} = \{d(c', c) : c' \in H_{c,b}\}$ denote the distances of those cells to cell $c$ in the integrated embedding $M$, where $d$ is the Euclidean distance function. For cell $c$, the CSMS only uses batches with at least `cell_min` cells. Thus, the Anderson-Darling test is run on the samples

$$\{D_{c,b} : b \in B \text{ and } |H_{c,b}| \geq \text{cell\_min}\}.$$

Let $AD_c$ denote the p-value of the Anderson-Darling test for cell $c$. If there is only one batch such that $|H_{c,b}| \geq \text{cell\_min}$, then cell $c$ is skipped. The final CSMS metric is computed as the average p-value across all cells:

$$\mathrm{CSMS} = \frac{1}{N_C} \sum_{c \in C} AD_c.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object containing the data and annotations. |
| `batch_key` |  | _required_ | Key in adata.obs for batch labels. |
| `embed` |  | _required_ | Key in adata.obsm for the embedding used to compute nearest neighbors. |
| `k` | `int` | `70` | Number of nearest neighbors. |
| `n_dim` |  | `None` | Number of embedding dimensions to use. Default: all dimensions. |
| `cell_min` |  | `10` | Minimum number of cells from a batch in the neighborhood for the batch to be included in the test. |
| `smooth` |  | `True` | Whether to smooth the score within each neighborhood. |
| `unbalanced` |  | `False` | If True, neighborhoods containing a single batch are set to NA. |
| `res_name` |  | `None` | Suffix for the result column in the R object (`cms` or `cms.<res_name>`). |
| `return_per_cell` |  | `False` | If True, return the per-cell scores instead of their mean. |

## Returns

Mean score across cells, ignoring NaN values, or an array of per-cell scores if `return_per_cell` is True.

---
[← Back to Home](Home)
