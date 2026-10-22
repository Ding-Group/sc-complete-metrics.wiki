# `mixing`

**Module:** `scib.metrics.mixing`  
**Import:** `from scib.metrics import mixing`

## Signature

```python
mixing(
    adata,
    batch_key,
    embed,
    k: int = 5,
    max_k: int = 300,
    metric: str = 'euclidean',
) -> float
```

## Description

Mixing (MIX)

Extent of mixing of neighbors from Stuart et al., 2019.
"Comprehensive integration of single-cell data"

doi:10.1016/j.cell.2019.05.031

## Metric description: Mixing score

**Abbreviation:** MIX &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to batch labels.
- `max_k`: Number of nearest neighbors to consider for each cell. Default: 300.
- `k`: Number of nearest neighbors to consider for each batch. Default: 5.

The mixing score assesses the degree to which each cell's nearest neighbors include cells from each batch. For each cell $c$, its `max_k` nearest neighbors are computed using the integrated data. Next, for each batch $b$, we calculate the distance from $c$ to its $k$-th nearest neighbor from batch $b$, using the integrated data. We then calculate the rank of this $k$-th nearest neighbor distance among the `max_k` distances from $c$ to all `max_k` nearest neighbors across batches. For a good integration, this rank is expected to be low across all batches. If the `max_k` nearest neighbors contain fewer than $k$ cells from a given batch, then the rank is set to `max_k`. The mixing score for a cell is the median of these ranks divided by `max_k`. The final mixing score is one minus the mean of the mixing scores across all cells.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object. |
| `batch_key` |  | _required_ | Key in adata.obs with batch information. |
| `embed` |  | _required_ | Key in adata_post.obsm with integrated embeddings. |
| `k` | `int` | `5` | Rank of k-th nearest neighbor to consider. |
| `max_k` | `int` | `300` | Maximum number of neighbors to search over. |
| `metric` | `str` | `'euclidean'` | Distance metric for nearest neighbor computation. |

## Returns

Mixing score.

---
[← Back to Home](Home)
