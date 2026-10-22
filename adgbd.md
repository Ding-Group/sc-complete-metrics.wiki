# `adgbd`

**Module:** `scib.metrics.adgbd`  
**Import:** `from scib.metrics import adgbd`

## Signature

```python
adgbd(
    adata,
    batch_key,
    embed,
    n_neighbors: int = 50,
    metric: str = 'euclidean',
) -> float
```

## Description

Average deviation from global batch distribution (ADGBD)

Computes the average deviation from global batch distribution
proposed by Qian et al. 2022 "scINSIGHT for interpreting single-cell 
gene expression from biologically heterogeneous data"

doi:10.1186/s13059-022-02649-3

## Metric description: Average deviation from global batch distribution

**Abbreviation:** ADGBD &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to batch labels.
- `k`: the size of each cell's neighborhood. Default: 50.

The average deviation from global batch distribution (ADGBD) measures the difference between the composition of batch labels in a cell's local neighborhood and the global distribution of batch labels. For a cell $c$, ADGBD calculates the absolute difference between the proportion of cells with the same batch label as $f_B(c)$ in its neighborhood and the global proportion of cells belonging to that batch. If batch effects were not well-corrected, then the difference would be large. The final ADGBD metric value is one minus the average absolute difference across all cells:

$$\mathrm{ADGBD} = \frac{1}{N_C} \sum_{c \in C} \left(1 - \left|\frac{1}{k} \sum_{c' \in S_c^k} \mathbb{1}[f_B(c) = f_B(c')] - \frac{1}{N_C} \sum_{c' \in C} \mathbb{1}[f_B(c) = f_B(c')]\right|\right)$$

We use one minus this average absolute difference so that a larger ADGBD value indicates better batch correction.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object. |
| `batch_key` |  | _required_ | Key in adata.obs containing batch information. |
| `embed` |  | _required_ | Key in adata.obsm to use for nearest neighbors when n_neighbors is provided. |
| `n_neighbors` | `int` | `50` | Number of nearest neighbors to use. |
| `metric` | `str` | `'euclidean'` | Distance metric for nearest neighbor computation |

## Returns

The average deviation from global batch distribution metric.

---
[← Back to Home](Home)
