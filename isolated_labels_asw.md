# `isolated_labels_asw`

**Module:** `scib.metrics.isolated_labels`  
**Import:** `from scib.metrics import isolated_labels_asw`

## Signature

```python
isolated_labels_asw(
    adata,
    label_key,
    batch_key,
    embed,
    iso_threshold=None,
    scale=True,
    verbose=True,
)
```

## Description

Isolated label score ASW (ISOASW)

Score how well isolated labels are distinguished from all other labels using the average-width silhouette score
(ASW) `~scib.metrics.silhouette`.

## Metric description: Isolated labels ASW

**Abbreviation:** ISOASW &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to ground-truth cell-type labels.
- $\tau$: Isolation threshold controlling which labels are considered isolated. Default: the minimum number of batches in which any label appears.

Isolated label average silhouette width (ISOASW) evaluates whether isolated biological labels remain well separated from other labels in the integrated embedding.

For each label $t \in T$, let $m(t)$ denote the number of distinct batches in which $t$ appears. The set of isolated labels is then defined as

$$T_{iso} = \{\, t \in T \mid m(t) \leq \tau \,\}.$$

For a given cell $c \in C$, the intra-cell type distance is defined as

$$a(c) = \frac{1}{|C_t| - 1} \sum_{\substack{c' \in C_t \\ c' \neq c}} \lVert M_c - M_{c'} \rVert.$$

For any other label $t' \neq t$, define the average distance from cell $c$ to label $t'$ as

$$d(c, C_{t'}) = \frac{1}{|C_{t'}|} \sum_{c' \in C_{t'}} \lVert M_c - M_{c'} \rVert.$$

Let

$$b(c) = \min_{t' \neq t} d(c, C_{t'})$$

denote the minimum average distance to any other label.

The silhouette width of cell $c$ is defined as

$$s(c) = \frac{b(c) - a(c)}{\max\{a(c), b(c)\}}.$$

The ISOASW is defined as the average silhouette widths across isolated labels, scaled to $[0, 1]$:

$$\mathrm{ISOASW}_{raw} = \frac{1}{|T_{iso}|} \sum_{t \in T_{iso}} \frac{1}{|C_t|} \sum_{c \in C_t} s(c), \qquad \mathrm{ISOASW} = \frac{\mathrm{ISOASW}_{raw} + 1}{2}.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | anndata object |
| `label_key` |  | _required_ | column in `adata.obs` |
| `batch_key` |  | _required_ | column in `adata.obs` |
| `embed` |  | _required_ | key in `adata.obsm` used for `func:~scib.metrics.silhouette` |
| `iso_threshold` |  | `None` | max number of batches per label for label to be considered as isolated, if iso_threshold is integer. If `iso_threshold=None`, consider minimum number of batches that labels are present in |
| `scale` |  | `True` | Whether to scale the score between 0 and 1. Only relevant for ASW scores. |
| `verbose` |  | `True` |  |

## Returns

Mean of ASW over all isolated labels

## Notes and examples

:params \**kwargs: additional arguments to be passed to `~scib.metrics.cluster_optimal_resolution`

The function requires an embedding to be stored in `adata.obsm` and can only be applied to feature and embedding
integration outputs.
Please note, that the metric cannot be used to evaluate kNN graph outputs.
See `preprocessing` for more information on preprocessing.

### Examples

```python
# full feature output
scib.pp.reduce_data(
    adata, n_top_genes=2000, batch_key="batch", pca=True, neighbors=False
)
scib.me.isolated_labels_asw(adata, label_key="celltype", embed="X_pca")

# embedding output
scib.me.isolated_labels_asw(
    adata, batch_key="batch", label_key="celltype", embed="X_emb"
)
```

---
[← Back to Home](Home)
