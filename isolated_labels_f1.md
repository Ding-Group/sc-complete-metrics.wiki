# `isolated_labels_f1`

**Module:** `scib.metrics.isolated_labels`  
**Import:** `from scib.metrics import isolated_labels_f1`

## Signature

```python
isolated_labels_f1(
    adata,
    label_key,
    batch_key,
    embed,
    cluster_key='iso_label',
    resolutions=None,
    iso_threshold=None,
    verbose=True,
    **kwargs,
) -> float
```

## Description

Isolated label score F1 (ISOF1)

Score how well isolated labels are distinguished from other labels by data-driven clustering.
The F1 score is used to evaluate clustering with respect to the ground truth labels.

## Metric description: Isolated labels F1

**Abbreviation:** ISOF1 &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to clusters.
- Assignments of cells to ground-truth cell-type labels.
- $\tau$: Isolation threshold controlling which labels are considered isolated. Default: the minimum number of batches in which any label appears.

The isolated label F1 (ISOF1) evaluates whether labels present in only a small number of batches can be recovered as distinct clusters after integration. For each label $t \in T$, let $m(t)$ be the number of batches in which label $t$ appears. The set of isolated labels is defined as

$$T_{iso} = \{\, t \in T : m(t) \leq \tau \,\}.$$

The F1 score between label $t$ and each cluster $k$ is defined as

$$F1(t, k) = \frac{2 \cdot \mathrm{Precision}(t, k) \cdot \mathrm{Recall}(t, k)}{\mathrm{Precision}(t, k) + \mathrm{Recall}(t, k)}.$$

where

$$\mathrm{Precision}(t, k) = \frac{|C_k \cap C_t|}{|C_k|}, \qquad \mathrm{Recall}(t, k) = \frac{|C_k \cap C_t|}{|C_t|}.$$

The score for label $t$ is defined as the maximum F1 score across all clusters:

$$\mathrm{score}(t) = \max_{k \in K} F1(t, k).$$

The final isolated label score is the average over isolated labels:

$$\mathrm{ISOF1} = \frac{1}{|T_{iso}|} \sum_{t \in T_{iso}} \mathrm{score}(t).$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | anndata object |
| `label_key` |  | _required_ | column in `adata.obs` |
| `batch_key` |  | _required_ | column in `adata.obs` |
| `embed` |  | _required_ | key in adata.obsm used for as representation for kNN graph computation. If `embed=None`, use the existing kNN graph in `adata.uns['neighbors']`. |
| `cluster_key` |  | `'iso_label'` | clustering key prefix to look or recompute for each resolution in resolutions. Is passed to `~scib.metrics.cluster_optimal_resolution` |
| `resolutions` |  | `None` | list of resolutions to be passed to `~scib.metrics.cluster_optimal_resolution` |
| `iso_threshold` |  | `None` | max number of batches per label for label to be considered as isolated, if iso_threshold is integer. If `iso_threshold=None`, consider minimum number of batches that labels are present in |
| `verbose` |  | `True` |  |
| `kwargs` |  | _required_ |  |

## Returns

Mean of F1 scores over all isolated labels

## Notes and examples

:params \**kwargs: additional arguments to be passed to `~scib.metrics.cluster_optimal_resolution`

This function performs clustering on a kNN graph and can be applied to all integration output types.
For this metric the `adata` needs a kNN graph and can optionally make use of precomputed clustering (see example below).
The precomputed clusters must be saved under `adata.obs[cluster_key]` as well as `adata.obs[f"{cluster_key}_{resolution}"]` for all resolutions.

See `preprocessing` for more information on preprocessing.

### Examples

```python
# full feature output
scib.pp.reduce_data(
    adata, n_top_genes=2000, batch_key="batch", pca=True, neighbors=True
)
scib.me.isolated_labels_f1(adata, label_key="celltype")

# embedding output
sc.pp.neighbors(adata, use_rep="X_emb")
scib.me.isolated_labels_f1(adata, batch_key="batch", label_key="celltype")

# knn output
scib.me.isolated_labels_f1(adata, batch_key="batch", label_key="celltype")

# use precomputed clustering
scib.cl.cluster_optimal_resolution(adata, cluster_key="iso_label", label_key="celltype")
scib.me.isolated_labels_f1(adata, batch_key="batch", label_key="celltype")

# overwrite existing clustering
scib.me.isolated_labels_f1(adata, batch_key="batch", label_key="celltype", force=True)
```

---
[← Back to Home](Home)
