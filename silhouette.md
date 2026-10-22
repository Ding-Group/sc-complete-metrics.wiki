# `silhouette`

**Module:** `scib.metrics.silhouette`  
**Import:** `from scib.metrics import silhouette`

## Signature

```python
silhouette(
    adata,
    label_key,
    embed,
    metric: str = 'euclidean',
    scale: bool = True,
) -> float
```

## Description

Average silhouette width (CASW)

Wrapper for sklearn silhouette function values range from [-1, 1] with

    * 1 indicates distinct, compact clusters
    * 0 indicates overlapping clusters
    * -1 indicates core-periphery (non-cluster) structure

By default, the score is scaled between 0 and 1 (`scale=True`).

## Metric description: Cell type average silhouette width

**Abbreviation:** CASW &nbsp;·&nbsp; **Range:** [0, 1]

**Inputs**

- Assignments of cells to ground-truth cell-type labels.

Cell-type average silhouette width (CASW) measures how well cells of the same biological cell type are grouped together in the integrated embedding space.

For a cell $c \in C$ with cell type $t = f_T(c)$, the intra-cell type distance is defined as:

$$a(c) = \frac{1}{|C_t| - 1} \sum_{\substack{c' \in C_t \\ c' \neq c}} \lVert M_c - M_{c'} \rVert.$$

For any other cell type $t' \neq t$, define the average distance from $c$ to type $t'$ as:

$$d(c, C_{t'}) = \frac{1}{|C_{t'}|} \sum_{c' \in C_{t'}} \lVert M_c - M_{c'} \rVert.$$

Let

$$b(c) = \min_{t' \neq t} d(c, C_{t'})$$

denote the minimum average distance to any other cell type. The silhouette width of cell $c$ is then defined as:

$$s(c) = \frac{b(c) - a(c)}{\max\{a(c), b(c)\}}.$$

The CASW is defined as the average silhouette score across cell types, scaled to $[0, 1]$:

$$\mathrm{CASW}_{raw} = \frac{1}{|T|} \sum_{t \in T} \frac{1}{|C_t|} \sum_{c \in C_t} s(c), \qquad \mathrm{CASW} = \frac{\mathrm{CASW}_{raw} + 1}{2}.$$

_See [Notation](Home#notation) on the Home page for the symbols used above._

## Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `adata` |  | _required_ | AnnData object |
| `label_key` |  | _required_ | key in adata.obs of cell labels |
| `embed` |  | _required_ | embedding key in adata.obsm, default: 'X_pca' |
| `metric` | `str` | `'euclidean'` | type of distance metric to use for the silhouette scores |
| `scale` | `bool` | `True` | default True, scale between 0 (worst) and 1 (best) |

## Returns

Silhouette score

## Notes and examples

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
scib.me.silhouette(adata, label_key="celltype", embed="X_pca")

# embedding output
scib.me.silhouette(adata, label_key="celltype", embed="X_emb")
```

---
[← Back to Home](Home)
