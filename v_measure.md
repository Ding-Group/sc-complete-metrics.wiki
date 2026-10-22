# `v_measure`

**Module:** `scib.metrics.v_measure`  
**Import:** `from scib.metrics import v_measure`

## Signature

```python
v_measure(
    adata,
    label_key,
    cluster_key,
) -> float
```

## Description

V-measure (VM)

Computes the V-measure between clustering assignments and true labels.
The V-measure is the harmonic mean of homogeneity and completeness, and ranges from 0 to 1.

## Metric description: V-measure

**Abbreviation:** VM &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to clusters.
- Assignments of cells to ground-truth cell-type labels.

The V-measure is the harmonic mean of homogeneity and completeness,

$$\mathrm{VM} = \frac{2 \cdot \mathrm{HOMO} \cdot \mathrm{COMP}}{\mathrm{HOMO} + \mathrm{COMP}}.$$

The V-measure is equivalent to our NMI formulation. Other formulations of NMI that change the denominator are not equivalent to the V-measure.

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object containing the data and annotations. |
| `label_key` |  | _required_ | Key in `adata.obs` for groundtruth cell type labels. |
| `cluster_key` |  | _required_ | Key in `adata.obs` for cluster assignments. |

## Returns

V-measure score

---
[← Back to Home](Home)
