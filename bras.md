# `bras`

**Module:** `scib.metrics.bras`  
**Import:** `from scib.metrics import bras`

## Signature

```python
bras(
    adata,
    label_key,
    batch_key,
    embed,
    chunk_size: int = 256,
    metric: str = 'cosine',
    between_cluster_distances: str = 'mean_other',
) -> float
```

## Description

BRAS (BRAS)

Wrapper around BRAS from scib-metrics, as defined in
Rautenstrauch & Ohler, 2025 "Shortcomings of silhouette in single-cell 
integration benchmarking"

doi:10.1038/s41587-025-02743-4

## Metric description: Batch removal-adapted silhouette

**Abbreviation:** BRAS &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to ground-truth cell-type labels.
- Assignments of cells to batch labels.

The batch removal-adapted silhouette (BRAS) modifies the silhouette metric to address limitations in BASW, accounting for nested batch effects. For batch $b$ and cell type $t$, let $C_{b,t} = C_b \cap C_t$ be the cells belonging to batch $b$ of type $t$. Then, BRAS redefines $b(c)$, the inter-batch distance, to be the average distance to all cells not in the batch, rather than the closest batch,

$$b(c) = \frac{1}{|C_t \setminus C_{t,b}|} \sum_{c' \in C_t \setminus C_{t,b}} \lVert M_c - M_{c'} \rVert.$$

The formula for $\tilde{s}(c)$ and $S_t$ remains unchanged, except using the new definition of $b(c)$. The final BRAS metric is calculated as

$$\mathrm{BRAS} = \frac{1}{N_T} \sum_{t \in T} S_t.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object. |
| `label_key` |  | _required_ | Key in adata.obs containing cell type information. |
| `batch_key` |  | _required_ | Key in adata.obs containing batch information. |
| `embed` |  | _required_ | Key in adata.obsm containing the embedding. |
| `chunk_size` | `int` | `256` | Chunk size for BRAS computation. |
| `metric` | `str` | `'cosine'` | Distance metric for BRAS computation. |
| `between_cluster_distances` | `str` | `'mean_other'` | Method for computing between-cluster distances. |

## Returns

BRAS score.

---
[← Back to Home](Home)
