# `ldf_diff`

**Module:** `scib.metrics.ldf_diff`  
**Import:** `from scib.metrics import ldf_diff`

## Signature

```python
ldf_diff(
    adata_pre,
    adata_post,
    batch_key: str,
    embed_pre: str,
    embed_post: str,
    n_dim=None,
    k: int = 75,
    return_per_cell=False,
) -> float
```

## Description

ldfDiff (LDFDIFF)

Computes the ldfDiff metric from Lutge et al., "CellMixS: quantifying
and visualizing batch effects in single-cell RNA-seq data",
using a wrapper around `CellMixS::ldfDiff` via rpy2.

doi:10.26508/lsa.202001004

## Metric description: ldfDiff

**Abbreviation:** LDFDIFF &nbsp;·&nbsp; **Range:** (−∞, 1]

**Parameters**

- Assignments of cells to ground-truth cell-type labels.
- Assignments of cells to batch labels.
- `k`: Number of nearest neighbors to use. Default: 75.

The difference in the local density factor (LDFDIFF) assesses whether local structures in each batch are retained in the integrated data. LDFDIFF is built on the local density factor (LDF), which measures the degree to which a cell is an outlier based on the densities of its nearest neighbors.

Given cells $c_i$ and $c_j$ from the same batch, define $d(c_i, c_j)$ as the distance between the two cells in a given embedding. Given cell $c_i$, let $d_k(c_i)$ be the distance of $c_i$'s $k$-th nearest neighbor to $c_i$ in the embedding and let $rd_k(c_j, c_i) = \max(d(c_j, c_i), d_k(c_i))$. The local density for cell $c_j$ is given by

$$\mathrm{LDE}(c_j) = \frac{1}{k} \sum_{c_i \in S_j^k} \frac{1}{(2\pi)^{D/2} \cdot d_k(c_i)^D} \exp\left(-\frac{rd_k(c_j, c_i)^2}{2 \cdot d_k(c_i)^2}\right),$$

where $D$ is the dimension of the embedding.

The LDF for cell $c_j$ is given by

$$\mathrm{LDF}(c_j) = \frac{\frac{1}{k} \sum_{c_i \in S_j^k} \mathrm{LDE}(c_i)}{\mathrm{LDE}(c_j) + \frac{1}{k} \sum_{c_i \in S_j^k} \mathrm{LDE}(c_i)}.$$

The LDFDIFF calculates the LDF using an unintegrated embedding $P$, computed per batch, and an integrated embedding $M$, where a good integration would minimize the difference in LDF between the unintegrated and integrated embeddings. Let $\mathrm{LDF}_P(c_j)$ and $\mathrm{LDF}_M(c_j)$ be the LDFs for the unintegrated and integrated embeddings, respectively. Then, the final LDFDIFF metric is computed as the average absolute difference in LDF across all cells,

$$\mathrm{LDFDIFF} = 1 - \frac{1}{N_C} \sum_{c_j \in C} \left|\mathrm{LDF}_P(c_j) - \mathrm{LDF}_M(c_j)\right|.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata_pre` |  | _required_ | AnnData object containing unintegrated data |
| `adata_post` |  | _required_ | AnnData object containing integrated data |
| `batch_key` | `str` | _required_ | Key in `adata_pre.obs` containing batch labels |
| `embed_pre` | `str` | _required_ |  |
| `embed_post` | `str` | _required_ |  |
| `n_dim` |  | `None` |  |
| `k` | `int` | `75` | Number of nearest neighbors to use |
| `return_per_cell` |  | `False` | If True, return the per-cell scores instead of their mean |

## Returns

ldfDiff score

---
[← Back to Home](Home)
