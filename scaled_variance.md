# `scaled_variance`

**Module:** `scib.metrics.scaled_variance`  
**Import:** `from scib.metrics import scaled_variance`

## Signature

```python
scaled_variance(
    adata,
    batch_key,
    embed,
    n_comps=None,
) -> float
```

## Description

Scaled variance (SV)

Variance of data from different batches across embedding dimensions,
from Hsu & Culhane, 2023 "Correspondence analysis for dimension reduction, 
batch integration, and visualization of single-cell RNA-seq data"

## Metric description: Scaled variance

**Abbreviation:** SV &nbsp;·&nbsp; **Range:** (−∞, 1]

**Inputs**

- Assignments of cells to batch labels.

The scaled variance (SV) measures whether batches are evenly dispersed across each dimension of the integrated embedding. Given the integrated embedding $M$, let $M_{b,d}$ denote the $|C_b|$-length vector corresponding to the $d$-th dimension of the embedding belonging to cells in $C_b$. Let $M_{\cdot,d}$ denote the $N_C$-length vector corresponding to the $d$-th dimension of the embedding across all cells. For each dimension $d$ and batch $b$, the SV computes the ratio between the empirical variance of the batch in that dimension ($\mathrm{Var}(M_{b,d})$) and the empirical variance of the dimension across all cells ($\mathrm{Var}(M_{\cdot,d})$):

$$SV_{b,d} = \frac{\mathrm{Var}(M_{b,d})}{\mathrm{Var}(M_{\cdot,d})}.$$

A good integration would have similar variances within each batch and across all cells, meaning that a ratio closer to 1 is better. The final SV metric is calculated as:

$$\mathrm{SV} = \frac{1}{N_B \cdot D} \sum_{b \in B} \sum_{d \in [D]} 1 - |1 - SV_{b,d}|.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object. |
| `batch_key` |  | _required_ | Key in adata.obs with batch labels. |
| `embed` |  | _required_ | Key in adata.obsm with integrated embedding. |
| `n_comps` |  | `None` | Number of dimensions to evaluate scaled variance. If not provided, scaled variance is evaluated across all dimensions. |

## Returns

Scaled variance score

---
[← Back to Home](Home)
