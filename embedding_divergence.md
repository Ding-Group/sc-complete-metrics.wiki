# `embedding_divergence`

**Module:** `scib.metrics.embedding_divergence`  
**Import:** `from scib.metrics import embedding_divergence`

## Signature

```python
embedding_divergence(
    adata,
    label_key,
    batch_key,
    embed,
    min_cells=30,
) -> float
```

## Description

Embedding Divergence (EMBDIV)

Divergence between embedding distributions from Wang et al., 2019. 
"BERMUDA: a novel deep transfer learning method for single-cell 
RNA sequencing batch correction reveals hidden high-resolution 
cellular subtypes"

doi:10.1186/s13059-019-1764-6

## Metric description: Embedding divergence

**Abbreviation:** EMBDIV &nbsp;·&nbsp; **Range:** [0, ∞)

**Inputs**

- Assignments of cells to batch labels.
- Assignments of cells to ground-truth cell-types.
- `min_cells`: Minimum number of cells in a batch after subsetting for common cell types for the batch to be considered. Default: 30.

The embedding divergence (EMBDIV) measures the average divergence between the embedding distributions of all pairs of batches. For two batches $b_1, b_2 \in B$, $b_1 \neq b_2$, the EMBDIV first computes the common cell types present in both batches,

$$T_\cap = \{f_T(c) : c \in C_{b_1}\} \cap \{f_T(c) : c \in C_{b_2}\}.$$

Then, EMBDIV subsets the batches to include only the cell types in $T_\cap$, $\hat{C}_{b_1} = C_{b_1} \cap \{c : f_T(c) \in T_\cap\}$ and $\hat{C}_{b_2} = C_{b_2} \cap \{c : f_T(c) \in T_\cap\}$. The pair $b_1$ and $b_2$ are only kept if both $|\hat{C}_{b_1}| \geq \text{min\_cells}$ and $|\hat{C}_{b_2}| \geq \text{min\_cells}$.

If this criterion is satisfied, EMBDIV computes the KL divergence between the embeddings distributions of cells in $\hat{C}_{b_1}$ and $\hat{C}_{b_2}$. The KL-divergence is calculated using a divergence estimation method from Wang et al.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object. |
| `label_key` |  | _required_ | Key in adata.obs containing cell type information. |
| `batch_key` |  | _required_ | Key in adata.obs containing batch information. |
| `embed` |  | _required_ | Key in adata.obsm with integrated embedding. |
| `min_cells` |  | `30` | Minimum number of cells for estimation. |

## Returns

The embedding divergence score.

---
[← Back to Home](Home)
