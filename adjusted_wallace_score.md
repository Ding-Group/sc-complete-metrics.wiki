# `adjusted_wallace_score`

**Module:** `scib.metrics.adjusted_wallace_score`  
**Import:** `from scib.metrics import adjusted_wallace_score`

## Signature

```python
adjusted_wallace_score(
    adata,
    label_key,
    cluster_key,
    direction='mean',
) -> float
```

## Description

Adjusted Wallace Score (AWC)

Computes the Adjusted Wallace score from Severiano et al., 2011
"Adjusted Wallace coefficient as a measure of congruence between typing methods"

doi:10.1128/JCM.00624-11

## Metric description: Adjusted Wallace coefficient

**Abbreviation:** AWC &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to clusters.
- Assignments of cells to ground-truth cell-type labels.

The adjusted Wallace coefficient (AWC) measures the quality of the clustering. Like the ARI, the AWC considers all pairs of cells $(c_1, c_2)$. Then, define the Wallace index from clusters to cell types and cell types to clusters as

$$W_{K \to T} = \frac{TP}{TP + FP}, \qquad W_{T \to K} = \frac{TP}{TP + FN}.$$

The expected Wallace under independence is computed by

$$E[W_{K \to T}] = \frac{1}{N_C (N_C - 1)} \sum_{t \in T} |C_t| \cdot (|C_t| - 1), \qquad E[W_{T \to K}] = \frac{1}{N_C (N_C - 1)} \sum_{k \in K} |C_k| \cdot (|C_k| - 1).$$

The adjusted Wallace indices are

$$AW_{K \to T} = \frac{W_{K \to T} - E[W_{K \to T}]}{1 - E[W_{K \to T}]}, \qquad AW_{T \to K} = \frac{W_{T \to K} - E[W_{T \to K}]}{1 - E[W_{T \to K}]}.$$

We report the final AWC as the mean of both adjusted Wallace indices:

$$\mathrm{AWC} = (AW_{K \to T} + AW_{T \to K}) / 2.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object. |
| `label_key` |  | _required_ | Key in adata.obs containing cell type information. |
| `cluster_key` |  | _required_ | Key in adata.obs containing cluster information. |
| `direction` |  | `'mean'` | Whether to return 1->2, 2->1, or the mean of the two. |

## Returns

The Adjusted Wallace score

---
[← Back to Home](Home)
