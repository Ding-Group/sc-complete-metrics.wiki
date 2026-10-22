# `variation_of_information`

**Module:** `scib.metrics.variation_of_information`  
**Import:** `from scib.metrics import variation_of_information`

## Signature

```python
variation_of_information(
    adata,
    label_key,
    cluster_key,
    normalize=True,
) -> float
```

## Description

Variation of information (VI)

## Metric description: Variation of information

**Abbreviation:** VI &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to clusters.
- Assignments of cells to ground-truth cell-type labels.

The variation of information (VI) measures the distance between the clustering and the ground truth cell type labels. As before, let $U$ and $V$ denote the cluster assignment and ground truth cell-type label, respectively, of a randomly selected cell, the VI is given by

$$VI(U; V) = H(U) + H(V) - 2 \cdot I(U, V),$$

where $H$ is the entropy and $I$ is the mutual information. The final VI metric normalizes the variation of information by dividing it by its maximum possible value, $\ln N_C$, and flips the sign such that higher metric values indicate better bioconservation,

$$\mathrm{VI} = 1 - \frac{VI(U; V)}{\ln N_C}.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object. |
| `label_key` |  | _required_ | Key in adata.obs containing cell type labels. |
| `cluster_key` |  | _required_ | Key in adata.obs containing cluster labels. |
| `normalize` |  | `True` | Normalize to [0, 1]. |

## Returns

Variation of information score

---
[← Back to Home](Home)
